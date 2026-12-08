# Decisions

## SSH hardening file

Decision: Put the SSH hardening in /etc/ssh/sshd_config.d/10-hardening.conf

Alternatives: Edit sshd_config directly, or change the yes in 50-cloud-init.conf

Reason: cloud-init and package updates can overwrite those files. So rather have own created file.


## Logs disappear

Logs are lost every time the device reboots or shuts down. Reason is that in the configuration Storage is set to volatile, so logs are kept only in RAM.

```
cat /usr/lib/systemd/journald.conf.d/40-rpi-volatile-storage.conf
[Journal]
Storage=volatile
```

Admin settings go under /etc, so the change is made there instead of the Raspberry Pi OS file in /usr/lib.

New file /etc/systemd/journald.conf.d/50-persistent.conf:

```
[Journal]
Storage=persistent
SystemMaxUse=100M
```

When the 100M limit is reached the oldest logs get deleted.

Alternatives: Could have changed the 40-rpi-volatile-storage.conf file directly, but an update can overwrite it and that is not where own changes are supposed to be made.

The OS keeps logs in RAM so the SD card doesn't wear out from constant writes. Persistent logs wear the card more, but without them there is no way to find out afterwards what happened on the PI.
