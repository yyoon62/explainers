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

## 2b. How two devices actually meet

The section above glosses over the hard part. Here is the real mechanism.

### What gets registered

Each device tells the coordination server where it can currently be found:

```
  What the coordination server stores about your Pi
  ┌──────────────────────────────────────────────────┐
  │  device name   home-server                       │
  │  owner         your Tailscale account            │
  │  public key    (the lock; the Pi keeps the key)  │
  │  tailnet IP    100.x.x.x                         │
  │  reachable at  73.21.x.x:41641   ← your home     │
  │                192.168.1.50:41641  (local)       │
  └──────────────────────────────────────────────────┘
          ↑ updated whenever the device moves networks
```

So yes — your home's public address is recorded, and it changes as devices roam. What is never recorded is anything inside the tunnel: the private key never leaves the device.

### An outgoing packet props a door open

Your router keeps a table of conversations in progress. When the Pi sends anything out:

```
 Pi 192.168.1.50:41641  ──▶  router  ──▶  internet

 Router writes a note to itself:
 ┌──────────────────────────────────────────────────────┐
 │ NAT table                                            │
 │  73.21.x.x:41641  ⟷  192.168.1.50:41641   (the Pi)   │
 └──────────────────────────────────────────────────────┘
          ▲
          └─ "if a reply comes back to this address+port,
              forward it to the Pi"
```

That entry **is a hole in your firewall**. It is how every reply to every web request you make finds its way back to you.

```
 Port forwarding:   permanent hole, opened by the admin, anyone may walk in
 NAT table entry:   temporary hole, opened by the device, only for the
                    conversation it just started
```

Tailscale's insight: that temporary hole is enough.

### Meeting in the middle (NAT hole punching)

A phone on mobile data trying to reach the Pi at home. Both sides block incoming connections.

```
 ① Both dial OUT to the coordination server (allowed, like loading a website)

     🥧 Pi ──────▶ ☁️  ◀────── 📱 phone
     "I'm at 73.21.x.x:41641"   "I'm at 24.90.x.x:38200"


 ② The server tells each about the other (matchmaking)

     🥧 Pi ◀────── ☁️  ──────▶ 📱 phone
     "phone is at              "Pi is at
      24.90.x.x:38200"          73.21.x.x:41641"


 ③ Both fire packets AT THE SAME TIME, outbound

     🥧 Pi ──packet──▶ 🔒router          🔒router ◀──packet── 📱 phone
            (opens Pi's hole)              (opens phone's hole)

     Each packet looks "incoming" to the far router…
     …but it arrives at a hole that side just opened.
     Both get through. 🎉


 ④ Direct tunnel; the coordination server steps away

     🥧 Pi ══════════ encrypted, direct ══════════ 📱 phone
```

The timing is why a coordination server has to exist at all: somebody must tell both sides "go now, and here is where to aim". Devices keep a quiet connection to it open so they can be told "someone wants to talk to you" without anything being forwarded on your router.

### Three reasons this is not port forwarding

|  | Port forwarding | Tailscale |
|---|---|---|
| **Who opens the hole** | You, in the router admin page | The device itself, from inside, on demand |
| **How long it lasts** | Forever, until you remove it | Seconds of idleness; reopened as needed |
| **Who may use it** | Anyone on the internet who finds the port | On most routers, only the one peer address it was opened for |
| **What's behind it** | Whatever your app's login happens to be | WireGuard: a packet not signed by a known key is dropped before your app ever sees it |

The last row matters most. Even if a stranger hit the exact address and port at the exact moment, they would be talking to a cryptographic doorman, not to your app.

### When hole punching fails

Some networks (strict corporate Wi-Fi, certain mobile carriers) refuse to cooperate:

```
 🥧 Pi ══▶ ☁️ DERP relay ══▶ 📱 phone
           Tailscale's server passes along
           encrypted bytes it cannot read
```

Slower, still private. Tailscale keeps looking for a direct path and switches over silently when it finds one.

### Roaming, in practice

```
 at home   → both devices are on 192.168.1.x
             they talk over the LAN; nothing leaves the house

 on 5G     → phone re-registers its new address, hole punches
             reconnected in about a second

 on hotel  → direct path blocked, falls back to DERP relay
   Wi-Fi     still works, slightly slower
```

The `https://home-server….ts.net` address never changes through any of it.

### What the coordination server can and cannot see

| It knows | It cannot see |
|---|---|
| Your device names | Anything inside the tunnel |
| Your devices' public keys | Your app, your data, your passwords |
| Their public IPs, so roughly their city | Your private keys |
| Which of your devices talk, and when | |

That is real metadata, and worth knowing about. [Headscale](https://github.com/juanfont/headscale) is an open-source replacement for the coordination server if you would rather run the address book yourself.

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
