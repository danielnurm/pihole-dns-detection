# Decisions

## SSH hardening file (6.12.2026)

Decision: Put the SSH hardening in /etc/ssh/sshd_config.d/10-hardening.conf

Alternatives: Edit sshd_config directly, or change the yes in 50-cloud-init.conf

Reason: cloud-init and package updates can overwrite those files. So rather have own created file.

## Logs disappear (8.12.2026)

Logs currently disappear every time the device reboots or shuts down. Reason is that in configurations storage is set at volatile.

Can see the volatile setting in this .conf file

```
cat /usr/lib/systemd/journald.conf.d/40-rpi-volatile-storage.conf
[Journal]
Storage=volatile
```

Admin settings are put in /etc so the change is made there.

New file in /etc/systemd/journald.conf.d/50-persistent.conf

```
[Journal]
Storage=persistent
SystemMaxUse=100M
```

This means when the 100mb limit is reached the old ones get deleted.

Alternatives: Could directly have changed the file 40-rpi-volatile-storage.conf but there is risk of losing it and that is not where own changes are supposed to be implemented.

Risk of wearing out the SD card because the logs are written to it all the time, but without them I can't find out afterwards what happened on the Pi.

Result (9.12.2026): A day later rebooting `journalctl --list-boots` shows the earlier boots. Logs are now kept on the SD card.

## Pi-hole (11.12.2026)

Options: eth0, Cloudflare, StevenBlack, query logging on, privacy 0 (show everything)

Choosing upstream (DNSSEC) which is Cloudflare. Cloudflare suits this project best because it doesn't filter responses. This way the answers the PI gets are real and not changed by the upstream. If the upstream filtered responses, the upstream's own blocks would get mixed into the data.

Privacy 0 because the rules need to know which device asked which name, levels 1–3 would hide that.
Price is that I (or anyone who gets into the admin page) can see every device's queries. Nobody else uses the wifi but me so no need for permissions.

## DNS (14.12.2026)

Switched alternate to home router, but decided it was better off alternative set as empty since some querys would be directed around PI (meaning straight through router), even when PI is on, and those querys wouldn't show in the logs.

The cost of this is, that PI has to be on 24/7, if I want to use the wifi, if I dont touch router settings.
