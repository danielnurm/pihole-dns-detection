# Setup and hardening

Raspberry Pi 4, controlled over SSH from my Mac.

Goal: SSH login with a key only, no password or root login.

1. (5.12.2026) Connected the Mac and the Pi to the same network (my phones hotspot).
   The Pi moves to my home network later.
2. (5.12.2026) Used an existing ed25519 key pair, the same one I use for GitHub.
   Copied the public key to the Pi with `ssh-copy-id` and added a
   passphrase to the private key with `ssh-keygen -p`. A stolen key cant be used without the passphrase, but the passphrase can be guessed offline without any limit, so it has to be strong.
3. (5.12.2026) Updated the system Kernel 6.18.50 → 6.18.65.
4. (6.12.2026) Turned off password and root login over SSH. Logging in locally on the
   Pi with a keyboard still uses the password, but over SSH the only way
   in is the key: the Mac keeps the passphrase in its keychain, unlocks the key with it,
   and uses the key to sign a challenge from the Pi.

   Password login was still on because Raspberry Pi Imager (cloud-init)
   had written `PasswordAuthentication yes` to
   `/etc/ssh/sshd_config.d/50-cloud-init.conf`. sshd reads the files in
   that folder first, in alphabetical order, and uses the first value it
   finds. So I created `10-hardening.conf`, which is read before the
   cloud-init file:

   `PasswordAuthentication no`

   `PermitRootLogin no`

   Checked with `sudo sshd -T` (both now `no`) and tested from a new
   terminal with the old session still open: key login works, and
   `ssh -o PubkeyAuthentication=no ...` gives `Permission denied (publickey)`.

   Now the only ways in are SSH with my key from the Mac, or logging in
   locally on the Pi.
5. (8.12.2026) Made journald logs persistent, more of this in decisions.md
6. (9.12.2026) Pi transferred to home router via LAN connection. Reserved an address in the router for the Pi's MAC address. Reason for reserving the address is that the PI is to become DNS server, means that its address cant change.
7. (9.12.2026) Firewall (ufw). Default: deny (incoming), allow (outgoing), disabled (routed). Allowed ports 22, 53, 80, 443 only from my home network. This protects the Pi's services from other networks: only devices in my home network can even connect to them. The SSH key only protects the login.
8. (11.12.2026) Installing Pi-hole, recording the hash of the script. Command`sha256sum ~/pihole-install.sh`hash:
   `4627fc5209064039a3b2ee615119db93b2c9ca8f9d69dea7967b7fdf67df71c8`. This hash proves the file I run is exactly the one I hashed and read (assuming nobody changed it on the Pi since 6.12.). Does not prove it was safe or actually made by Pi-hole.
9. (11.12.2026) Installing Pi-hole. Changed admin password.
10. (11.12.2026) PI-hole admin page works now. Tested with command:`dig @<pi-ip-here> example.com` from Pi, which worked but the query never left the Pi, so it didn't test the network or ufw. Same command from Mac: NOERROR and SERVER <, so the query went over the network and through ufw.Query logs shows own Pi-hole PTR localhost queries.
    TTL counts down while the answer is in the cache. When it runs out, Pi-hole gives the old answer with TTL 0 (stale answer) and gets a new one from upstream.

    Admin page works both http and https. Both are open for this project. But will be using https for admin usage, for more safety.
11. (13.12.2026) Set PI-hole preferred DNS-server for my router. Done by router DHCP settings.Alternate DNS empty. Leasetime 120->10 min. Because when I shut down the Pi and clear the field, devices get the change within minutes.
12. (14.12.2026) Switched alternate to home router, but decided it was better off alternative set as empty since some querys would be directed around PI, (meaning straight through router)

## What the logs can't see

(14.12.2026) Devices using VPN. DNS-querys go to VPN's DNS-server, so PI doesn't see them.

(14.12.2026) When PI is off, nothing gets logged. 

(14.12.2026) By using brave browser, setting (select DNS provider). Changed provider from OS -> Cloudflare(1.1.1.1). The brave DNS-querys did not show anymore in the PI-hole query. Changing the provider shows in the pihole only as one lookup of the DNS over https, server's name (chrome.cloudflare-dns.com / dns.google), after that nothing from the browser.

(14.12.2026) Tested google's hardcoded dns address `@8.8.8.8` from terminal with `dig @8.8.8.8 juustoportti.fi` and also ` ebay.com`. These would not show up in pi-hole query. Reason is because we are giving a straight up IP-adress where to direct the DNS-query.

(14.12.2026) Checked IPv6 DNS from mac and phone. Both only use PI (.59) as DNS, so no IPv6 bypass right now.

(15.12.2026) Tested rebooting, to see all the settings stayed. By using `dig @<piIPaddress></piipaddress> juustoportti.fi, sudo ufw status verbose, ip a, journalctl --list-boots`. Ufw settings stayed, ip address stayed .59, logs were fine and Pi-hole answered (NOERROR).

## Problems

Clock is wrong when booted, meaning time continues from when last shutdown.

Router DNS change didnt apply right away, devices kept old DHCP info until lease ran out (10 min). Wifi off/on fixed it

Wifi is unusable without PI on.

Had a problem not seeing certain DNS-querys made from iOS phone. There still was some querys done from mobile. Had VPN accidentaly on, which directs DNS-querys to VPN's DNS-server. When turned VPN off, querys started to flood in. Noticed how certain querys went through even with VPN on. For example `gateway.icloud.com`, `19-courier2.push.apple.com`. This is probably because iOS routes certain Apple services outside the VPN.
