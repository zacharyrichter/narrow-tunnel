# narrow-tunnel

**Every device I own reaches home through one WireGuard tunnel that gives it the least it needs: the web apps and the internet by default, a few more rules for the admin devices, and no route into anything else. A second tunnel to a VPS is the fallback, and I switch to it by hand.**

The router terminates the home tunnel. Every device has the same two tunnels, a full tunnel to the router and a full tunnel to a VPS, and each tunnel is keyed separately. What a device can reach once it is connected is decided by firewall rules on the router, scoped to the device's single tunnel address.

```
                    ┌──────────────▶ router (home tunnel) ──▶ the web apps, DNS, media, printing
 device ── full ────┤                      │
          tunnel    │                      └─▶ extra rules for the admin devices only
                    └─ manual switch ─▶ VPS (fallback) ───▶ the internet through a filtering DNS,
                                                            nothing at home
```

## The ideas that matter

1. **One default scope, extra rules per device.** Everyone gets DNS, time, printing, the reverse proxy and the media server. The last rule is "anywhere that isn't one of the router's own networks", so a device with no extra rule can't reach any internal network or any other device.
2. **Extra reach is a rule on one address, never a wider default.** The admin devices get a few more rules, each written against the one tunnel address of the one device. Giving a device more means adding it to a rule, not loosening one.
3. **Full tunnel for both IP families.** Every profile routes everything, IPv4 and IPv6, into the tunnel. The home network has no IPv6, so routing it into the tunnel means it can't leak out of the side.
4. **Every peer has a preshared key, on both servers.** A profile without it imports fine and never connects, so a half-built profile can't quietly work without it.
5. **Nothing answers on the internet except one UDP rule.** The router's only WireGuard exposure is one rule on the WAN interface. WireGuard doesn't reply to a packet that isn't signed with a known key, so a scan can't tell it's there.
6. **The fallback is switched by hand, on purpose.** I tried automatic failover and dropped it. It brought the fallback up when nothing was wrong. The fallback is a VPS that can reach the internet and nothing at home, so there is nothing to protect by switching early.
7. **No device config is kept.** A new device's profile is made, scanned and deleted. A lost device is disabled until it is found, and removed for good if it isn't.

## What's here

| Path | What it is |
|---|---|
| [`docs/design.md`](docs/design.md) | The two tunnels, the rule order and why each rule is there, DNS, keys and the fallback decision |
| [`docs/runbook.md`](docs/runbook.md) | Adding a device, losing one, switching to the fallback and back |
| [`docs/verification.md`](docs/verification.md) | The checks that show the scope is what it should be |
| [`files/client-profile.example.conf`](files/client-profile.example.conf) | What a device profile looks like, with placeholders |

## Limits

- **Everyone on the tunnel can reach the web apps.** The apps still need their own logins. See [one-front-door](https://github.com/zacharyrichter/one-front-door).
- **A device holds its own key.** A stolen unlocked device is a connected device until I disable it, which is why disabling is the first step on both servers.
- **The fallback does not reach home.** It is for getting online safely, not for getting to my own services.

## Related

- [assume-it-walks](https://github.com/zacharyrichter/assume-it-walks): how the laptop decides when to bring the home tunnel up.
- [trust-no-cache](https://github.com/zacharyrichter/trust-no-cache): the VPS, its firewall and its DNS.
- [one-front-door](https://github.com/zacharyrichter/one-front-door): the sign-in behind the web apps.
- [same-rules-every-zone](https://github.com/zacharyrichter/same-rules-every-zone): the rest of the router's rules, including how "the router's own networks" is kept up to date.

Everything here is sanitized: the domain is `example.net`, addresses are `10.200.x.x` for the tunnels and `10.0.x.x` elsewhere, devices are named by role, and keys are placeholders.

MIT licensed. See [`LICENSE`](LICENSE).
