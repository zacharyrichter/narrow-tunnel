# Design

## Shape

There are two WireGuard servers. The **home tunnel** terminates on the router, which is always on and already enforces every other network boundary. The **fallback tunnel** terminates on a VPS. Every device has a profile for each, and each server has its own key pair, its own tunnel subnet and its own preshared key for every device.

A device is a peer on each server with exactly one address, so every rule can be written against that one address.

## The home tunnel

### Exposure

One firewall rule on the WAN interface allows UDP to the router's WAN address on the WireGuard port, from anywhere. Nothing else about the VPN is reachable from outside. Devices roam across networks I don't control, so a source restriction isn't possible, and WireGuard's behaviour fills the gap: it sends no reply to a packet that doesn't carry a valid signature from a known peer. The port looks closed to a scanner.

### What a connected device can reach

Rules on the tunnel interface, evaluated top to bottom, first match wins:

| Rule | Applies to | Allows |
|---|---|---|
| DNS | every device | The router's tunnel address, where the DNS filter answers |
| Time | every device | The router |
| Printing | every device | The print server |
| Reverse proxy | every device | HTTPS to the reverse proxies that front the apps |
| Media | every device | The media server |
| Admin extras | the admin laptop and phone, by their single addresses | An internal web tool, and HTTPS to the management web front doors |
| Admin extras | the admin laptop only | The file share, the SIEM agent port, SSH to the bastion |
| Admin extras | the admin phone only | One more internal web tool |
| **Internet only** | every device | Anything that is **not** one of the router's own networks |

Three details make this safe:

- **The last rule is a negation.** It allows traffic to everything except an alias that holds every network the router is attached to, the tunnel's own network included. "The internet" here means everything outside those networks. A device with no extra rule therefore can't reach a management address, an app server directly or another tunnel device, even though it is on the same tunnel subnet. Client-to-client traffic is blocked by the same rule. How that alias is kept complete is in [same-rules-every-zone](https://github.com/zacharyrichter/same-rules-every-zone).
- **Extra access is an alias with one member.** Each admin device has its own single-address alias. A new rule names that alias; it never names the tunnel subnet. That makes "who can do this" a list that can be read.
- **Order matters, so the broad rules are narrow and the negation is last.** The default rules are for named destinations only. Nothing before the last rule allows an open-ended destination.

The reverse proxies fronting the apps accept the tunnel's range in their own allow-list, and each app has its own login behind that. The tunnel gets a device to the front door. It doesn't open the door.

### DNS

The device's profile carries the router's tunnel address as its DNS server, and a DNS filter answers there. Because DNS is the one service every rule has to allow, it is also the one rule that points at the router itself rather than at a destination alias.

## Full tunnel, both families

Each profile routes `0.0.0.0/0` and `::/0` into the tunnel. A device on a hostile network sends nothing outside it. The `::/0` is deliberate even though the home network has no IPv6: with IPv6 routed into the tunnel and nothing answering on the far side, a device can't fall back to an IPv6 path that skips the tunnel.

The laptop's profiles add routing details for hostile networks (a host route for its DNS server, so a DHCP-injected route can't steer DNS around the tunnel). Those are in [assume-it-walks](https://github.com/zacharyrichter/assume-it-walks).

## Preshared keys

Every peer has a preshared key on both servers. It adds a second shared secret to the handshake, so a recorded handshake is protected by something besides the public-key exchange alone. Operationally it adds one useful property: a profile that was created without it can import cleanly and still never connect, which means a half-built device fails closed.

## The fallback tunnel

The VPS is a WireGuard server with a very small job. A connected device can reach:

- the VPS's reverse proxy,
- a DNS filter that only answers on the tunnel,
- the internet through the VPS.

Forwarding rules give a tunnel device **no** private ranges and **no** other tunnel device, and nothing opens new connections into the tunnel. Admin access to the host itself is separate. The VPS is described in [trust-no-cache](https://github.com/zacharyrichter/trust-no-cache).

So the fallback does not reach home. It exists so a device can get online through a trusted exit when the home tunnel is unavailable, not so a device can reach the homelab by another route.

### Why the switch is manual

I first built the fallback with a monitor script: check the tunnel every half minute, mark the home tunnel stale after a threshold, bring the other one up, fail back when it recovers. In use it produced false positives, and the fallback came up on its own when nothing was wrong. I removed it. Switching is now one action by the person holding the device, and because the fallback can't reach anything at home, doing it a little late costs nothing and doing it by accident would have been the real risk.

## Device lifecycle

A device's profile is generated by the router's peer generator, scanned into the device and deleted. No profile, private key or preshared key is kept anywhere afterwards, so there is nothing to lose or to revoke except the peer itself. The same applies on the VPS.

- **Lost for now:** the peer is disabled on both servers. It stays in the list, and it is enabled again if the device turns up.
- **Lost for good:** the peer is removed from both servers.
- **Replaced:** a new device is a new peer with a new address and new keys. It never reuses the old device's profile.
