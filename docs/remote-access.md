# Remote access with Tailscale (optional)

**Remote Control doesn't need any of this.** Your phone reaches its sessions through Anthropic's relay, from anywhere, with no open ports. This page is for reaching the Mac itself when you're away from home: SSH (to run `rc-doctor` or look at the `rc` window), Screen Sharing, and the FileVault unlock after a reboot or power loss. Without it, those only work on your home network, because names like `<mac>.local` don't resolve anywhere else.

[Tailscale](https://tailscale.com) puts your devices on a private network (a "tailnet") that works from any connection, with no port forwarding. The steps below are what we run (set up 2026-12-02).

| Name | Reaches | Works |
|---|---|---|
| `<mac>` | The Mac's own Tailscale address: SSH and Screen Sharing. | Once the Mac has booted, even before anyone logs in. |
| `<a-b-c-d>-via-<site>` | The Mac's home-network address, through another machine at home (the subnet router). | Any time the subnet router is up, including at the FileVault prompt. |

Placeholders: `<mac>` is the Mac's name on the tailnet, `<a.b.c.d>` its home-network (Ethernet) address (`<a-b-c-d>` is the same address written with dashes, as in DNS names), `<site>` a number you pick for your home (0 to 65535), and `<router>` the machine at home that runs the subnet route.

## 1. The Mac

Install Tailscale from the Homebrew formula, not the app:

```sh
brew install tailscale
sudo brew services start tailscale                     # a root launch daemon: starts at boot
sudo tailscale up --operator="$USER" --hostname=<mac>  # prints a sign-in URL; open it and approve
```

- **Why the formula:** it's the open-source `tailscaled`, the only macOS variant that runs before login ([Tailscale's macOS variants](https://tailscale.com/kb/1065/macos-variants)). The Standalone and App Store apps start at login, so after a reboot you couldn't reach the login window to log in. Don't install two variants on one Mac.
- `--operator` lets you run `tailscale up`, `set` and `down` without `sudo`.
- **Turn off key expiry for the Mac** in the admin console (the Mac's `…` menu → **Disable key expiry**). Otherwise the Mac has to sign in again every few months (180 days by default), and it drops off the tailnet without telling you.

## 2. Your laptop

Install the Standalone app ([download](https://pkgs.tailscale.com/stable/#macos)) and sign in to the same tailnet. macOS and Windows clients use subnet routes (section 3) by default; a Linux laptop needs `sudo tailscale set --accept-routes`.

Point SSH at the tailnet name. `HostKeyAlias` reuses the host key you already trusted under the `.local` name, so there's no new-host prompt:

```
Host <mac>
    HostName <mac>
    HostKeyAlias <mac>.local
    User <you>
```

**Screen Sharing:** connect to `vnc://<mac>`, or make a new saved connection named `<mac>`. Not a Bonjour entry or `<mac>.local`: those only work at home. Editing an existing saved entry to the new name didn't work for us; deleting it and adding it again did (observed 2026-12-02).

The first packets after a while idle can go through one of Tailscale's relays for a few seconds while a direct path is set up. `tailscale ping <mac>` shows which (`via DERP` or a direct address).

## 3. The FileVault gap: a subnet router

At the FileVault prompt, macOS hasn't started, so Tailscale isn't running either. Only the Mac's home-network address answers SSH (see the [operator guide](operator-guide.md#after-a-reboot-or-power-loss)). To reach it from away, another always-on machine at home runs Tailscale and forwards to that one address: a subnet router. Use a machine that comes back by itself after a power cut (check its BIOS power-on setting). We use a Linux box; Linux is Tailscale's best-supported subnet router.

- **Reserve the Mac's Ethernet address** in your router's DHCP settings, so it's the same after a power loss. Reserve the subnet router's address too. Wi-Fi has a different hardware address (often a private one), so the route covers Ethernet only; keep Ethernet first in System Settings → Network.

**Use 4via6.** A plain route to `<a.b.c.d>/32` works, but it uses your home network's numbering, and other networks often use the same ranges (`192.168.0.x`, `192.168.1.x`). If the network you're on gives your laptop that same address, the route breaks. 4via6 gives the address a Tailscale-only IPv6 alias with a site ID ([Tailscale's 4via6 docs](https://tailscale.com/kb/1201/4via6-subnets)), which no other network uses. It doesn't need IPv6 from your internet provider or on either network: the alias only exists inside the tailnet.

Set up the policy (section 4) first: the router's tag has to exist before the router can use it. Then, on the subnet router (Ubuntu here; install Tailscale with the [Linux instructions](https://tailscale.com/download/linux)):

```sh
# IPv6 forwarding, for the 4via6 alias. Check first: if `ip -6 addr show scope global` lists an
# address from your home network, forwarding stops the machine accepting router advertisements
# unless you also set accept_ra=2 for its interface.
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf

tailscale debug via <site> <a.b.c.d>/32     # prints fd7a:115c:a1e0:b1a:…/128
sudo tailscale up --hostname=<router> --operator="$USER" \
  --advertise-tags=tag:subnet-router --advertise-routes=<that prefix>/128
```

- The alias's DNS name is the address with dashes, then `-via-<site>`: for example `192-168-1-20-via-7`.
- To add another machine at home later, append its prefix: `tailscale set --advertise-routes=<prefix1>,<prefix2>`. `tailscale set` replaces the whole list.
- **ufw:** Tailscale's own firewall rules accept tailnet traffic before ufw's, so you don't need ufw rules for it (observed on Ubuntu 24.04); the tailnet policy decides what gets through.
- 4via6 itself needs Tailscale 1.24 or later, but run 1.102.3 or later on the router: Tailscale's security advisory TS-2026-011 asks for it.
- Tailscale's [subnet router guide](https://tailscale.com/kb/1019/subnets) turns on IPv4 forwarding too. A 4via6-only router doesn't need it (ours worked with IPv6 forwarding added), but it does no harm.

Add two more SSH entries next to the `<mac>` one from section 2. `HostKeyAlias` lets them share the host key you already saved for `<mac>.local`, so neither asks you to confirm a new host:

```
# Through the subnet router: anywhere, including at the FileVault prompt.
Host <mac>-unlock
    HostName <a-b-c-d>-via-<site>
    HostKeyAlias <mac>.local
    User <you>

# Home network only, with no Tailscale involved.
Host <mac>-lan
    HostName <mac>.local
    User <you>
```

With Tailscale off on your laptop, even at home, only the `-lan` entry works: `<mac>` and `<mac>-unlock` only resolve through Tailscale.

## 4. The tailnet policy

The default policy lets every device reach every other on any port. Replace it in the admin console (Access controls) with one that names what's allowed. **Tag the subnet router and give tags no rights.** A tagged device doesn't act as you, so if the router machine also runs things you don't fully trust (a CI runner, say), they can't start connections to your devices. The route still works for you through it.

The `tests` run when you save: a change that breaks one is refused, and nothing changes. A policy of this shape (IPv6 aliases in `hosts`, `autogroup:self` in the tests) saved with its tests passing on 2026-12-02.

```jsonc
{
	"hosts": {
		"mac":          "100.x.y.z",                        // the Mac's tailnet address (tailscale status)
		"laptop":       "100.x.y.z",
		"mac-via-site": "fd7a:115c:a1e0:b1a:0:<…>",          // from tailscale debug via, without the /128
	},

	"tagOwners": {
		"tag:subnet-router": ["autogroup:admin"],
	},

	// Approve the router's route without a click in the console. Only this address.
	"autoApprovers": {
		"routes": {
			"fd7a:115c:a1e0:b1a:0:<…>/128": ["tag:subnet-router"],
		},
	},

	"grants": [
		// Your own devices reach each other on any port.
		{"src": ["autogroup:member"], "dst": ["autogroup:self"], "ip": ["*"]},
		// Your devices can SSH to the router.
		{"src": ["autogroup:member"], "dst": ["tag:subnet-router"], "ip": ["tcp:22"]},
		// Through the router: the Mac at home, for the FileVault unlock and Screen Sharing.
		{"src": ["autogroup:member"], "dst": ["mac-via-site"], "ip": ["tcp:22", "tcp:5900"]},
	],

	"tests": [
		{
			"src":    "<your login>",
			"accept": ["mac:22", "mac:5900", "laptop:22", "tag:subnet-router:22", "mac-via-site:22", "mac-via-site:5900"],
			"deny":   ["tag:subnet-router:5900"],
		},
		{
			"src":  "tag:subnet-router",
			"deny": ["mac:22", "mac:5900", "laptop:22", "mac-via-site:22"],
		},
	],
}
```

This drops the default policy's Tailscale SSH section, which only matters if you use Tailscale SSH (`tailscale up --ssh`) instead of the Mac's own SSH.

## Unlocking after a power loss, from away

1. `ssh <mac>-unlock` and enter your **Mac password** at `This system is locked`. Your SSH key doesn't work at this stage.
2. A minute later the Mac is at the login window, and Tailscale on the Mac is running (it starts at boot). Screen Sharing to `<mac>` and log in.
3. Carry on with the [operator guide](operator-guide.md#after-a-reboot-or-power-loss) from step 2.

**Tested end to end (2026-12-02),** from a different home network: the Mac was restarted with `sudo shutdown -r now`, and the FileVault prompt's SSH answered through the 4via6 route a few seconds after it went down, while the Mac's own Tailscale was still offline. `ssh <mac>-unlock` with the Mac password unlocked it. Screen Sharing to `<mac>` then reached the login window. After login the launch agents brought back the server and the tunnel; the server's own session came back, and `rc-doctor` was all `ok`.

## Things to know

- **`<mac>-unlock` depends on the subnet router.** `<mac>` doesn't, and `<mac>-lan` needs neither Tailscale nor the router (but only works at home).
- **Scripts that SSH by name** (a status monitor, say) work away from home only if they use the tailnet or `-via-` names.
- **Signing in with GitHub:** the authorization page lists your organizations with **Grant** buttons. A personal tailnet doesn't need any of them, and an organization you don't grant stays "Restricted": Tailscale can only see what's public there.
