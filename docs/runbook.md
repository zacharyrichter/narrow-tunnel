# Runbook

## Add a device

1. On the router, open the WireGuard peer generator, pick the home instance and name the device after its role and owner.
2. Give it the next free tunnel address, a `/32`. The list of peers shows which are in use.
3. Have the generator produce the keys and the preshared key, with the router's tunnel address as DNS and `0.0.0.0/0, ::/0` as allowed IPs.
4. Scan the QR code into the device, then delete the generated config.
5. Apply the change on the router and confirm the peer shows a handshake after the device connects.
6. Repeat on the VPS: create a peer with the next free address on that server, again with a preshared key, scan it into the same device, and delete the config.
7. If the device needs more than the default scope, add its address to an existing single-address alias, or create one. Don't change a default rule.

## Lose a device

1. **Disable the peer on both servers.** The home tunnel is the one that reaches the homelab, but the fallback has the same device, so both come off.
2. If the device is found, enable the peers again.
3. If it is gone for good, remove the peers from both servers, and remove its alias from any rule that named it.

Because no profile or key was kept, there is nothing else to rotate.

## Switch to the fallback, and back

On a phone or tablet, switch the active tunnel in the WireGuard app. On the laptop, bring the fallback profile up and the home profile down. The laptop's dispatcher script stands aside while the fallback is up.

Switch back the same way. Nothing else changes: the device keeps one address on each server.

## Change what a device can reach

Edit the alias for that one device, or add a rule that names it. Then run the checks in [`verification.md`](verification.md), including the one that confirms a device with no extra rule still can't reach any internal network.
