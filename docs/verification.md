# Verification

Run from a device that is connected to the home tunnel unless noted.

## The tunnel is up

```bash
sudo wg show
# latest handshake: under a few minutes ago; transfer counters moving
```

## DNS comes from the router

```bash
resolvectl status | grep -A3 -i wg
# the DNS server is the router's tunnel address
dig +short example.net
# answers; a query for a known-blocked name returns the filter's blocked answer
```

## Everything leaves through the tunnel, both families

```bash
curl -4 -s https://ifconfig.me ; echo
# the home connection's public address, not the network you are on
curl -6 --max-time 5 -s https://ifconfig.me ; echo
# fails (no IPv6 at home, and nothing routes around the tunnel)
```

## The default scope holds

From a device with **no** extra rule:

```bash
curl --max-time 5 -s -o /dev/null -w '%{http_code}\n' https://<an app behind the reverse proxy>/
# answers (the app's sign-in or a redirect)
curl --max-time 5 -s -o /dev/null -w '%{http_code}\n' https://<a management web front door>/
# times out
nc -zv -w 3 <an internal address that is not on the default list> 22
# times out
ping -c 2 -W 2 <another tunnel device's address>
# no reply
```

## An admin device has exactly its extras

From the admin laptop: SSH to the bastion works, and the file share answers. A destination that is not in its rules times out.

## Fallback

Switch to the fallback and repeat the first three checks.

```bash
curl -4 -s https://ifconfig.me ; echo
# the VPS's public address
curl --max-time 5 -s -o /dev/null -w '%{http_code}\n' https://<a home service>/
# times out: the fallback reaches nothing at home
```

On the VPS:

```bash
sudo wg show wg0 allowed-ips
# one /32 per device, matching the devices that should be there
sudo wg show wg0 | grep -c 'preshared key'
# equals the number of peers
```

## A disabled peer is gone from the tunnel

Disable a test peer on the router and on the VPS. `wg show` stops listing it and its device can no longer complete a handshake. Enable it again afterwards.
