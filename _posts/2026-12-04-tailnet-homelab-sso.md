---
layout: post
title: "A Private Homelab With Real Domains and One Login"
date: 2026-12-04 12:00:00 +0200
subtitle: "Tailscale, Cloudflare, Traefik and Authentik: nice URLs, real HTTPS, zero open ports"
background: "/assets/img/tailnet-sso/background.jpg"
categories: [Homelab]
tags: [homelab, tailscale, traefik, authentik, sso, security]
---

Hello and welcome to another blog by me! My homelab has grown a lot since the [media stack post]({% post_url 2025-06-14-media-stack %}). It is now three machines (a server, my desktop and a Raspberry Pi) running around 30 apps: Jellyfin, Immich, Paperless, the *arrs, Home Assistant and many more. At some point I got tired of three things:

1. Remembering which app lives on which `IP:port` (was Paperless `:8085` or `:8080`?)
2. Clicking through "your connection is not private" warnings
3. Having a different username and password for every single app

The usual answer is "buy a domain, open ports 80 and 443 on your router and put a reverse proxy in front". But I really did not want my Paperless documents or my Immich photos one exploit away from the whole internet. So in this post I'll show how I got **real domain names, real HTTPS certificates and one login with 2FA for everything**, without opening a single port on my router.

**TL;DR:**

- Every device (servers, phone, laptop) joins a **Tailscale** network, a private WireGuard mesh
- Public **Cloudflare** DNS records point `app.example.org` to the server's **private Tailscale IP**. Anyone can look the name up, but only my devices can reach it
- **Traefik** gets real Let's Encrypt certificates with the **DNS-01 challenge**, so Let's Encrypt never needs to reach my house
- **Authentik** gives one login (with 2FA) in three ways: **forward auth** for apps without a login, **OIDC** for apps that support SSO, and **LDAP** for Jellyfin's TV apps
- The router has **zero port forwards**

## The big picture

Before any config, here is what happens when I open an app on my phone:

<img src="{{ site.baseurl }}/assets/img/tailnet-sso/overview.png" alt="Request flow: the device asks Cloudflare DNS for app.example.org and gets back a Tailscale IP; it connects over Tailscale to Traefik on the server, which asks Authentik who the user is and then forwards the request to an app on the same host, on the desktop or on the Raspberry Pi. Devices outside the tailnet cannot reach the Tailscale IP." style="max-width: 100%; display: block; margin: 0 auto;" />

1. My phone asks public DNS: "where is `immich.example.org`?"
2. Cloudflare answers with `100.x.y.z`. That is a Tailscale address, not my home IP
3. Because the Tailscale app is on, my phone can reach that address and opens an HTTPS connection to **Traefik**
4. Traefik checks with **Authentik** who I am (or lets the app do it)
5. Traefik forwards the request to the right app, on the same machine or on another one over Tailscale

Someone who is not on my tailnet can still look up the name. They just get an address that leads nowhere for them. Now let's build it piece by piece.

## Step 1: Tailscale, the private network

[Tailscale](https://tailscale.com/) creates a private network (a "tailnet") between your devices using WireGuard. Every device gets a stable `100.x.y.z` address that works whether you are at home, at work or on mobile data. There is no port forwarding involved: devices find each other through Tailscale's coordination servers and connect directly when they can, or through a relay when they can't.

I installed it natively (not in Docker) on all three machines, plus my phone and laptop:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

That's it. From my phone on 4G I can now `ping` the server's `100.x.y.z` address. This is the foundation: **if you are not on the tailnet, you can't reach anything.**

## Step 2: Public DNS pointing at a private IP

This is the trick that I found a bit weird at first. I own a domain on Cloudflare. For every app I create an **A record** that points at the **Tailscale IP of the server running Traefik**:

| Type | Name | Content | Proxy status |
|---|---|---|---|
| A | `immich` | `100.x.y.z` | DNS only (grey cloud) |
| A | `paperless` | `100.x.y.z` | DNS only (grey cloud) |
| A | `jellyfin` | `100.x.y.z` | DNS only (grey cloud) |

Two important details:

- **Proxy status must be "DNS only".** The orange cloud would make Cloudflare's servers connect to `100.x.y.z`, which they can't reach.
- `100.x.y.z` addresses are from the CGNAT range (`100.64.0.0/10`). They are **not routable on the internet**, so publishing them in public DNS doesn't let anyone in.

Why public DNS and not just Tailscale's MagicDNS names? Because I want normal names like `immich.example.org` that work in every app and browser, and because the next step (certificates) needs a real domain.

I add one record per app instead of a wildcard `*.example.org`. That way a typo'd subdomain doesn't resolve at all, and the list of records doubles as a list of what I run.

> **Gotcha:** if your LAN uses Pi-hole (or any caching resolver) and you try a new subdomain *before* creating the record, the resolver remembers "this name doesn't exist" for a while. If a fresh record doesn't resolve at home but works on mobile data, that's why. Flush or restart the resolver.

> **Trade-off:** the names are public. Anyone can see that `paperless.example.org` exists (certificate transparency logs make that true for any HTTPS site anyway). They can't connect to it, but don't put secrets in subdomain names.

## Step 3: Real HTTPS without exposing anything

Normally Let's Encrypt proves you own a domain with the **HTTP-01 challenge**: it connects to your server on port 80 and checks a file. That's impossible here, because nobody outside the tailnet can reach my server. That's exactly the point of this setup.

The solution is the **DNS-01 challenge**. Instead of connecting to you, Let's Encrypt checks a TXT record in your DNS. Traefik creates that record itself through Cloudflare's API:

<img src="{{ site.baseurl }}/assets/img/tailnet-sso/certs.png" alt="DNS-01 challenge: Traefik asks Let's Encrypt for a certificate, gets a token, writes it to a Cloudflare TXT record through the API, Let's Encrypt looks up the TXT record and issues the certificate. Let's Encrypt never connects to the house." style="max-width: 85%; display: block; margin: 0 auto;" />

In Cloudflare, create an API token with only the **Zone → DNS → Edit** permission for your domain, and give it to Traefik. The relevant part of Traefik's config:

```yaml
services:
  traefik:
    image: traefik:v3.7
    ports:
      - "80:80"
      - "443:443"
    environment:
      - CF_DNS_API_TOKEN=${CF_DNS_API_TOKEN}
    volumes:
      - ./letsencrypt:/letsencrypt
      - ./dynamic:/etc/traefik/dynamic:ro
    command:
      - "--entrypoints.web.address=:80"
      - "--entrypoints.web.http.redirections.entrypoint.to=websecure"
      - "--entrypoints.websecure.address=:443"
      - "--entrypoints.websecure.http.tls.certresolver=cloudflare"

      # Let's Encrypt via Cloudflare DNS-01
      - "--certificatesresolvers.cloudflare.acme.email=${ACME_EMAIL}"
      - "--certificatesresolvers.cloudflare.acme.storage=/letsencrypt/acme.json"
      - "--certificatesresolvers.cloudflare.acme.dnschallenge.provider=cloudflare"
      - "--certificatesresolvers.cloudflare.acme.dnschallenge.resolvers=1.1.1.1:53,1.0.0.1:53"

      # Apps on this host: Docker labels (through a socket proxy!)
      - "--providers.docker.endpoint=tcp://socket-proxy:2375"
      - "--providers.docker.exposedbydefault=false"
      # Apps on other hosts: one YAML file per app
      - "--providers.file.directory=/etc/traefik/dynamic"
      - "--providers.file.watch=true"
```

Ports 80 and 443 are published on the server, but only devices on my LAN and tailnet can reach the server, and the router forwards nothing.

> Notice `tcp://socket-proxy:2375` instead of mounting `/var/run/docker.sock`. If you've read my [Docker socket escape post]({% post_url 2026-05-25-docker-socket-escape %}) you know why: the reverse proxy is the most exposed container you have, so it shouldn't hold the keys to the host.

> **Tip:** while testing, point the resolver to Let's Encrypt's **staging** server (`acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory`). Production has rate limits, and a broken config can burn through them quickly.

## Step 4: Routing apps on three machines

Traefik needs to know which name goes to which app. I use two methods:

**Apps on the same server** get Docker labels in their compose file. Traefik sees the container and reaches it by name over a shared Docker network:

```yaml
  sonarr:
    image: lscr.io/linuxserver/sonarr
    networks: [proxy]
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.sonarr.rule=Host(`sonarr.example.org`)"
      - "traefik.http.routers.sonarr.entrypoints=websecure"
      - "traefik.http.routers.sonarr.middlewares=authentik-forwardauth@file"
      - "traefik.http.services.sonarr.loadbalancer.server.port=8989"
```

**Apps on the other machines** (desktop and Pi) can't be seen through labels, so each one gets a small file in Traefik's `dynamic/` folder that points at the machine's **Tailscale IP**. Traefik watches the folder, so no restart is needed:

```yaml
# dynamic/ghostfolio.yml
http:
  routers:
    ghostfolio:
      rule: "Host(`ghostfolio.example.org`)"
      entryPoints: [websecure]
      middlewares: [authentik-forwardauth@file]
      service: ghostfolio
      tls:
        certResolver: cloudflare
  services:
    ghostfolio:
      loadBalancer:
        servers:
          - url: "http://100.a.b.c:3333"   # the desktop's Tailscale IP
```

So adding a new app is always the same two steps: **one DNS record + one router** (labels or a file).

## Step 5: One login for everything with Authentik

Now every app has a nice URL and a padlock. But I still had 30 different logins, and some apps (the *arrs, qBittorrent) have weak or no authentication at all. [Authentik](https://goauthentik.io/) is a self-hosted identity provider: one user database, one login page, 2FA, and groups that decide who sees what (my friends can use Jellyfin, but not Sonarr).

The tricky part is that apps are not all the same. Some have no login, some support SSO, and some have TV apps that can only type a username and password. So Authentik plugs in **three different ways**. This is how I decide which one an app gets:

<img src="{{ site.baseurl }}/assets/img/tailnet-sso/which-auth.png" alt="Decision tree: if the app has no or weak login, use forward auth. If it has a login and its TV or mobile apps only send a username and password, use LDAP. Otherwise, if it supports OIDC use OIDC, and if not keep its own login with its own 2FA." style="max-width: 60%; display: block; margin: 0 auto;" />

### Forward auth: a bouncer in front of the app

For apps with no (or weak) login, Traefik asks Authentik **before every request**: "is this person logged in?" If not, the user gets sent to the Authentik login page. The app never sees an unauthenticated request.

<img src="{{ site.baseurl }}/assets/img/tailnet-sso/forward-auth.png" alt="Forward auth sequence: the browser requests sonarr.example.org, Traefik asks Authentik, there is no session so the browser is redirected to Authentik, the user logs in with password and 2FA, Authentik sets a session cookie for the whole domain, the browser retries, Authentik approves with username and group headers, and Traefik passes the request to Sonarr. The next app uses the same cookie with no login screen." style="max-width: 85%; display: block; margin: 0 auto;" />

On the Traefik side it's one middleware, defined once in `dynamic/middlewares.yml`:

```yaml
http:
  middlewares:
    authentik-forwardauth:
      forwardAuth:
        address: "http://authentik_server:9000/outpost.goauthentik.io/auth/traefik"
        trustForwardHeader: true
        authResponseHeaders:
          - X-authentik-username
          - X-authentik-groups
          - X-authentik-email
          - X-authentik-name
```

Every protected app just adds `authentik-forwardauth@file` to its middlewares (you saw it in the Sonarr labels and the Ghostfolio file above).

On the Authentik side I created **one Proxy provider** in **"Forward auth (domain level)"** mode with the cookie domain set to `example.org`. Domain level means one session cookie covers every subdomain: I log in once at Sonarr, and Radarr, qBittorrent and Pi-hole just open. I didn't need a separate provider per app. The Application entries in Authentik are just tiles on the dashboard plus the group rules.

This protects the *arrs, qBittorrent, slskd, Pi-hole, OpenMediaVault, Syncthing, Ghostfolio, Homarr, the file browsers and the backup UIs.

### OIDC: "Log in with Authentik"

Apps that support SSO natively (Immich, Paperless, Komodo, Karakeep, the file browsers...) get an **OAuth2/OpenID provider** in Authentik and a "Log in with Authentik" button on their own login page. I don't put forward auth in front of them: their mobile apps need to talk to the API directly, and a redirect to a login page would break them.

Two things I learned:

- **Many apps link SSO users to existing accounts by email.** Set the email on your existing account *before* the first SSO login, or you end up with a second, empty account.
- **Keep a local admin as a fallback** until you're sure SSO works. If Authentik goes down, you still want a way in.

### LDAP: for apps that only know username + password

Jellyfin was the hard one. The web UI could use SSO, but the Jellyfin apps on my TV and phone can only send a **username and password**. They can't open a browser login page.

The answer is Authentik's **LDAP outpost**: a small container that makes Authentik's user database look like an LDAP server. Jellyfin's LDAP plugin checks usernames and passwords against it. Now when I add a friend to the `Friends` group in Authentik, they automatically get a Jellyfin account the first time they log in. Jellyseerr logs in through Jellyfin, so it works for free.

Two gotchas cost me some time here:

- The outpost has to talk to Authentik **by its public URL** (`https://authentik.example.org`), not the internal `http://authentik_server:9000`. Authentik routes requests by the `Host` header, so the internal name returns a 404.
- **LDAP and 2FA don't mix.** Once 2FA was required for every login, Jellyfin logins started failing, because a TV can't type a 2FA code. I made a separate "password only" login flow just for LDAP. This is a conscious trade-off: Jellyfin is the one place where my password alone is enough, and only for users in the groups allowed to use Jellyfin.

### What stays on its own login

Home Assistant keeps its own login with its own 2FA. Its companion app can't follow a forward-auth redirect, and having it depend on Authentik would mean losing my smart home every time I update Authentik. Not every app has to be part of SSO.

## Things that bit me

- **Forward auth breaks API calls between apps.** If Homarr (or Sonarr talking to Prowlarr) calls an app through its public URL, it gets the HTML of Authentik's login page instead of JSON. Apps should talk to each other on **internal addresses** (container names), never through Traefik.
- **Native mobile apps and forward auth don't get along.** Anything that can't show a browser login page will fail behind forward auth. Use OIDC, LDAP or the app's own login for those instead.
- **Published ports can skip Traefik.** Traefik reaches apps on my desktop through their published ports (`100.a.b.c:3333`). Those same ports are also reachable from my LAN and tailnet *directly*, which skips Authentik. The fix I'm working on is a firewall rule in Docker's `DOCKER-USER` chain that only lets the Traefik server connect to them. Note that `ufw` rules **don't** apply to Docker's published ports.
- **Your identity provider is now the most important container you have.** If Authentik is down, almost nothing opens. Back up its database (and test the restore!), keep a recovery code for 2FA, and keep break-glass local admin accounts where possible.

## Wrapping up

Before this, my homelab was a list of `IP:port` bookmarks with browser warnings and 30 passwords. Now:

- Every app has a name like `immich.example.org` with a valid certificate
- Nothing is reachable unless the device is on my tailnet, and the router forwards **zero** ports
- One login with 2FA covers almost everything, and groups decide who can see what
- Adding a new app takes one DNS record, one router and (at most) one Authentik application

If you want to try it, I'd go in the same order as this post: Tailscale first, then DNS + Traefik with certificates, and Authentik last. Each step works on its own, so you can stop at any point and still be better off than before. In a next post I'll write about how I deploy all of these stacks from Git with Komodo. See you then! 👋

<small>Header photo by Cong Long Vu on <a href="https://unsplash.com/photos/0lMetL4QQ0c">Unsplash</a>.</small>
