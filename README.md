# Tailscale on EdgeOS

> **This is an independent fork.** It started from
> [jamesog/tailscale-edgeos](https://github.com/jamesog/tailscale-edgeos) by James
> O'Gorman and is now developed and maintained separately, with support for EdgeOS
> 3.0+ and the ER-X that upstream has not merged.
>
> Please report bugs and request features on
> [this repository's issues page](https://github.com/Dude4Linux/tailscale-edgeos/issues),
> not upstream's. Use the install commands below: upstream's URLs get you the older
> scripts, which do not free flash space before installing.

This is a short guide for getting [Tailscale](https://tailscale.com/) running on the Ubiquiti EdgeRouter platform. EdgeOS 2.0+ is required to make use of the systemd unit file shipped by Tailscale. EdgeOS 3.0+ includes WireGuard support, but Tailscale ships its own tailored WireGuard implementation, requiring additional storage space.

This was originally inspired by [lg](https://github.com/lg)'s [gist](https://gist.github.com/lg/6f80593bd55ca9c9cf886da169a972c3) and [joeshaw](https://github.com/joeshaw)'s [suggestion](https://gist.github.com/lg/6f80593bd55ca9c9cf886da169a972c3#gistcomment-3578594) of putting everything under `/config/tailscale` rather than directly in `/config`, however this guide uses Tailscale's Debian package repository instead of downloading the tarball and manually managing the files.

**EdgeOS 3.0+ Note:** The scripts have been updated to handle the limited flash storage on ER-X routers. The `firstboot.d/tailscale.sh` script now automates several steps that were previously done manually, including installing the Tailscale repository, creating directories, configuring systemd units, and fixing certificate issues. The `post-config.d/tailscale.sh` script conserves space by removing old packages, cleaning the apt cache, and deleting the backup system image before installing Tailscale.

## Installing Tailscale

1. Download and run the `firstboot.d/tailscale.sh` script
   
   Scripts in the `firstboot.d` directory are run after firmware upgrades.
    The `firstboot.d/tailscale.sh` script handles all of the following automatically:
   
   - Fixes the DST Root CA X3 certificate issue
   
   - Installs the Tailscale package repository (if not already configured)
   
   - Creates persistent directories under `/config/tailscale/`
   
   - Configures systemd units for the Tailscale state bind mount and service overrides
   
   - Generates a `post-config.d/tailscale.sh` script which ensures Tailscale is installed

The `firstboot.d/tailscale.sh` script replaces the `post-config.d/tailscale.sh` script each time it runs, making it easier to upgrade to a new version of the scripts.

On ER-X routers with limited flash storage (EdgeOS 3.0+), the `post-config.d/tailscale.sh` script conserves space by removing old `.deb` packages, cleaning the apt cache, and deleting the backup system image before installing Tailscale.

```sh
sudo bash
mkdir -p /config/scripts/firstboot.d
curl -fsSL -o /config/scripts/firstboot.d/tailscale.sh https://raw.githubusercontent.com/Dude4Linux/tailscale-edgeos/EdgeOS_3xx/firstboot.d/tailscale.sh
chmod 755 /config/scripts/firstboot.d/tailscale.sh
/config/scripts/firstboot.d/tailscale.sh
/config/scripts/post-config.d/tailscale.sh
```

2. Log in to Tailscale
   
    The example below enables subnet routing for one subnet, enables use as an exit node (Tailscale 1.6+), and uses a one-off pre-auth key, which can be generated at https://login.tailscale.com/admin/authkeys
   
    :warning: Remember to replace `192.0.2.0/24` with the subnet(s) you *actually want to expose* to the tailnet.
   
   ```sh
   tailscale up --advertise-routes 192.0.2.0/24 --advertise-exit-node --authkey tskey-XXX
   ```

3. (Optional) If you want `sshd` to explicitly listen on the Tailscale address instead of all addresses:
   
   1. Fetch the override unit
      
      ```sh
      curl -fsSL -o /config/tailscale/systemd/tailscaled.service.d/before-ssh.conf https://raw.githubusercontent.com/Dude4Linux/tailscale-edgeos/EdgeOS_3xx/systemd/tailscaled.service.d/before-ssh.conf
      systemctl daemon-reload
      ```
   
   2. Exit the shell, enter configure mode and set the listen-address
      
       If you don't currently have any listen-address directives, make sure you add any other addresses you want to access the router by, such as a private network IP.
      
       The Tailscale IP can be found in the admin console, or using `tailscale ip`.
      
      ```sh
      exit
      configure
      set service ssh listen-address <Tailscale IP>
      commit comment "sshd listen on Tailscale IP"
      save && exit
      ```

4. (Optional) If `service dns forwarding` is configured on the router and you want Tailscale peers (or LAN clients reaching the router over Tailscale) to use it as a resolver

    EdgeOS configures dnsmasq with `--local-service` whenever `listen-on` is set, which silently drops any DNS query whose source address isn't on one of the listed interfaces' directly-connected subnets. Queries arriving via `tailscale0` — including from local clients that route to the router over Tailscale rather than the LAN — will time out without this.

   ```sh
   configure
   set service dns forwarding listen-on tailscale0
   commit comment "dns forwarding answer tailnet clients"
   save && exit
   ```

   :warning: Every device in your tailnet — including any `tagged-devices` — can now query this forwarder. Acceptable for most home setups since the forwarder only proxies to public upstreams plus any local `address=` / `server=` overrides, but worth knowing.

## Firmware Upgrades

After an EdgeOS upgrade, third-party packages are no longer installed, but the
`firstboot.d/tailscale.sh` script described above ensures Tailscale gets reinstalled. The `firstboot.d/tailscale.sh` script runs automatically after firmware upgrades and regenerates the `post-config.d/tailscale.sh` script. The `post-config.d/tailscale.sh` script runs later in the boot cycle after configuration is complete and networking is available. If Tailscale is not installed, it installs the latest version from the Debian repository; otherwise the existing version continues running.

## Upgrading Tailscale

Upgrading is straightforward as the package manager will do everything for you.

**Note:** DO NOT USE `apt-get upgrade`. This is not supported on EdgeOS and may
result in a broken system.

```
sudo apt-get update
sudo apt-get install tailscale
```

If you want to install a specific version of Tailscale use:

```sh
sudo apt-get install tailscale=X.Y.Z
```

Where `X.Y.Z` is the version you want. This also works for downgrading.

**Note for MIPS routers (ER-X and others):** Tailscale 1.96.2 crashes at
startup with a segmentation violation on MIPS. Upstream fixed this in 1.96.4
([tailscale/tailscale#19039](https://github.com/tailscale/tailscale/issues/19039)),
so you don't need to pin an older release. Avoid 1.96.2 if you install a
specific version.

**Note for ER-X upgrades:** The cleanup in `post-config.d/tailscale.sh` runs
only when Tailscale is being installed, not when you upgrade by hand. Each new
package needs tens of MB free on `/` while it unpacks. If an upgrade fails with
`No space left on device`, free space first and then retry:

```sh
sudo apt-get clean
sudo rm -f /config/data/firstboot/install-packages/tailscale*.deb
delete system image
df -h /
```

**Note for ER-X (EdgeOS 3.0+):** Due to limited flash storage, the
`post-config.d/tailscale.sh` script automatically cleans up old packages and the backup system image. You do not need to manually copy `.deb` packages to
`/config/data/firstboot/install-packages` — the script installs directly from
the repository each boot.

For routers with more storage, if you consider a version to be "stable" you can
copy the package to flash memory so it survives firmware upgrades:

```sh
sudo bash
rm -f /config/data/firstboot/install-packages/tailscale*.deb
cp /var/cache/apt/archives/tailscale_*.deb /config/data/firstboot/install-packages
```

If you receive an **out of space** error when upgrading, try cleaning the system's images using:

```sh
delete system image
```

If you have a **certificate error** when upgrading, the `firstboot.d` script fixes this automatically (DST Root CA X3 expiration). If you need to correct it manually, it is an [EdgeOS problem](https://community.ui.com/questions/Fix-Solution-Lets-Encrypt-DST-Root-CA-X3-Expiration-Problems-with-IDS-IPS-Signature-Updates-HTTPS-E/0404a626-1a77-4d6c-9b4c-17ea3dea641d) and you can run:

```sh
sudo -i
sed -i 's|^mozilla\/DST_Root_CA_X3\.crt|!mozilla/DST_Root_CA_X3.crt|' /etc/ca-certificates.conf
curl -fsSLk https://letsencrypt.org/certs/isrgrootx1.pem -o /tmp/isrgrootx1.pem
fp=$(openssl x509 -in /tmp/isrgrootx1.pem -noout -fingerprint -sha256 | cut -d= -f2)
if [ "$fp" = "96:BC:EC:06:26:49:76:F3:74:60:77:9A:CF:28:C5:A7:CF:E8:A3:C0:AA:E1:1A:8F:FC:EE:05:C0:BD:DF:08:C6" ]; then
  mv /tmp/isrgrootx1.pem /usr/local/share/ca-certificates/ISRG_Root_X1.crt
  update-ca-certificates --fresh
else
  echo "Fingerprint mismatch, certificate not installed: $fp"
  rm -f /tmp/isrgrootx1.pem
fi
```

The download has to skip TLS verification (`-k`), because the broken certificate store
is the problem being fixed. The script installs the certificate only if its SHA-256
fingerprint matches ISRG Root X1's published fingerprint, so a tampered download is
rejected.

## Uninstalling

```sh
sudo apt-get purge tailscale
sudo rm /config/scripts/firstboot.d/tailscale.sh /config/scripts/post-config.d/tailscale.sh
configure
delete system package repository tailscale
commit comment "Remove Tailscale repository"
save && exit
```

## Troubleshooting

### DNS queries from Tailscale clients to the router time out

**Symptom:** A Tailscale peer (or a LAN client whose route to the router goes via Tailscale) configured to use the router's `service dns forwarding` as its DNS server sees every query time out. Wired clients on the directly-connected LAN subnet work fine. `dig @<router-ip> example.com` from the affected client hangs until timeout; on the router, `show dns forwarding statistics` shows healthy traffic from other clients.

**Cause:** EdgeOS invokes dnsmasq with `--local-service` whenever `listen-on` is set. That flag tells dnsmasq to silently drop any query whose source address is not on one of the listed interfaces' directly-connected subnets. Packets arriving on `tailscale0` come from `100.64.0.0/10` source addresses that aren't on any switch/eth subnet, so they're dropped before dnsmasq generates a response — no ICMP, no REFUSED, just silence.

**Fix:** Add `tailscale0` to the list of interfaces dnsmasq listens on — see step 4 under [Installing Tailscale](#installing-tailscale).

## Issues and contributions

Open an [issue](https://github.com/Dude4Linux/tailscale-edgeos/issues) to report a
problem, including your router model, EdgeOS version and Tailscale version. Pull
requests are welcome against the `EdgeOS_3xx` branch.

## License and credits

Released under the [MIT License](LICENSE). Original work copyright (c) 2021 James
O'Gorman.
