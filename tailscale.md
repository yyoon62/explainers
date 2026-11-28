# How Tailscale works

Why you can reach a home server from anywhere **without** a public IP, port forwarding, or any router changes.

Written while putting a small self-hosted web app on a Raspberry Pi. No prior networking knowledge needed.

## 1. The normal problem

Your Pi sits behind your router. The router blocks incoming connections from the internet, which is exactly what you want.

```
  📱 phone (on mobile data)              🏠 Home
  ┌──────────┐                     ┌──────────────────────────┐
  │          │ ──── internet ──X──▶│  🔒 Router (NAT/firewall)│
  └──────────┘      blocked        │                          │
                                   │   ┌──────────────────┐   │
                                   │   │ 🥧 Pi  :8765     │   │
                                   │   └──────────────────┘   │
                                   └──────────────────────────┘
```

**The old-fashioned fix** is port forwarding: punch a hole in the router and give the Pi a public address. Then anyone on the internet can knock on that door, forever, and you are relying on your little server never having a bug. That is what we want to avoid.

## 2. Tailscale's trick: only outgoing connections

Routers happily allow connections that go *out* — that is how loading a web page works. So every Tailscale device dials out to a coordination server and says "here I am".

```
                ┌───────────────────────────────┐
                │  ☁️  Tailscale coordination   │
                │     server                    │
                │  swaps public keys + where    │
                │  each device can be reached   │
                │  (never sees your data)       │
                └───────────────────────────────┘
                   ▲                       ▲
      "I'm here" ──┘                       └── "I'm here"
      (outgoing, allowed)                      (outgoing, allowed)
                   │                       │
            ┌──────┴──────┐        ┌───────┴──────┐
            │  🥧 Pi      │        │  📱 phone    │
            │  at home    │        │  on 5G       │
            └─────────────┘        └──────────────┘
```

Now both sides know how to find each other, so they open a direct encrypted tunnel between themselves:

```
   📱 phone  ══════════════════════════════════════  🥧 Pi
              encrypted tunnel (WireGuard)
              direct, device-to-device
```

- Nothing was opened on your router.
- Traffic is encrypted end to end. If the two devices cannot reach each other directly (strict networks, some hotel Wi-Fi), Tailscale relays the encrypted bytes through its own servers — **it still cannot read them**.

The coordination server is a matchmaker, not a middleman: it hands out public keys and addresses, then gets out of the way.

## 3. The tailnet

Every device you sign in becomes a member of one private network ("your tailnet"), each with a stable address that works from anywhere:

```
┌─ Your tailnet (private, invite-only) ───────────────────┐
│                                                         │
│   💻 laptop              100.x.x.x                      │
│   📱 your phone          100.x.x.x                      │
│   📱 a friend you invite 100.x.x.x                      │
│   🥧 home-server         100.x.x.x   ← always on        │
│                                                         │
│   MagicDNS gives each a name:                           │
│   home-server.<your-tailnet>.ts.net                     │
└─────────────────────────────────────────────────────────┘

      Everyone else on the internet:  ──X──  cannot see or reach any of it
```

That `100.x` address only means something to devices inside your tailnet. From outside it goes nowhere.

SSH works the same way: once both ends are signed in, `ssh user@home-server` works from a café without port 22 ever being open.

## 4. What happens when you open the site

`tailscale serve` is the piece that turns a plain local HTTP app into a proper HTTPS site inside your tailnet:

```
  📱 you type  https://home-server.<tailnet>.ts.net
        │
        │ ① MagicDNS turns the name into the Pi's tailnet address
        │    (only works on a signed-in device)
        ▼
  ╔═════════════════════════════════════════════╗
  ║   encrypted tunnel                          ║
  ╚═════════════════════════════════════════════╝
        │
        ▼
  🥧 Pi ── tailscale serve, listening on :443
        │   ② real HTTPS certificate, so no browser warnings
        │      (Tailscale gets it from Let's Encrypt for you)
        ▼
     127.0.0.1:8765  ← your app
        │   listens on loopback only: even on your home Wi-Fi,
        │   no other machine can connect to it directly
        ▼
     ③ your app's own sign-in (optional but recommended)
        ▼
     🎉 the app
```

Two commands do most of this:

```sh
sudo tailscale up                 # one-time: sign the device in
sudo tailscale serve --bg 8765    # expose local :8765 as HTTPS inside the tailnet
```

## 5. Defence in depth

```
   Lock 1: Tailscale   →  is this device in my private network?
   Lock 2: the app     →  is this a user I approved?

   Both must pass. A stolen laptop that is still signed in to Tailscale
   still has to get past the app's own sign-in.
```

Network access and user identity are different things. Tailscale answers "which machines", your app answers "which person".

## 6. What stays shut

```
   internet ──X──▶ router            no forwarded ports, nothing changed
   internet ──X──▶ Pi :8765          loopback only
   Wi-Fi guest ──X──▶ Pi :8765       same reason
   someone who learns the ts.net name ──X──▶  useless outside the tailnet

   ⚠️  Tailscale Funnel = the one switch that WOULD make it public.
       Leave it off unless you really mean it.
```

## Gotchas worth knowing

| Thing | Why it matters |
|---|---|
| **Key expiry** | Devices must re-authenticate every ~180 days by default. For an always-on server, disable key expiry in the admin console, or it will quietly drop off the tailnet. |
| **Certificate transparency** | A real HTTPS certificate puts the hostname in public CT logs. The *name* is visible, the *site* is not — so pick a boring hostname. |
| **`tailscale up` is one-time** | It prints a login link and exits once you sign in. The background daemon (`tailscaled`) keeps the connection alive, including across reboots. Closing your terminal is fine. |
| **Access controls** | By default every device in a tailnet can reach every other one. With more than a couple of devices, tighten the ACL policy. |
| **Funnel ≠ Serve** | `serve` = private, inside the tailnet. `funnel` = published to the whole internet. Easy to confuse, very different. |

## In one line

> Tailscale builds a small private network out of devices that all dial *out*, so your home server is reachable from your phone anywhere in the world without your router ever accepting a connection from the internet.

## Further reading

- [Tailscale: how it works](https://tailscale.com/blog/how-tailscale-works)
- [How NAT traversal works](https://tailscale.com/blog/how-nat-traversal-works)
- [Tailscale Serve docs](https://tailscale.com/kb/1312/serve)
