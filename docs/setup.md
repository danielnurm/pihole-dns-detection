# Setup and hardening 

Raspberry Pi 4, controlled over SSH from my Mac.

Goal: SSH login with a key only, no password or root login.

1. Connected the Mac and the Pi to the same network (my phone's hotspot).
   The Pi moves to my home network later.
2. Used an existing ed25519 key pair, the same one I use for GitHub.
   Copied the public key to the Pi with `ssh-copy-id` and added a
   passphrase to the private key with `ssh-keygen -p`. A stolen key can't be used without the passphrase, but the passphrase can be guessed offline without any limit, so it has to be strong.
3. Updated the system Kernel 6.18.50 → 6.18.65.
4. Turned off password and root login over SSH. Logging in locally on the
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
5. Made journald logs persistent, more of this in decisions.md
6. Pi transferred to home router via LAN connection. Reserved an address in the router for the Pi's MAC address. Reason for reserving the address is that the PI is to become DNS server, means that its address can't change.
7. Firewall (ufw). Default: deny (incoming), allow (outgoing), disabled (routed). Allowed ports 22, 53, 80, 443 only from my home network. This protects the Pi's services from other networks: only devices in my home network can even connect to them. The SSH key only protects the login.

## Problems

Clock is wrong when booted, meaning time continues from when last shutdown.
