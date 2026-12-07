# Decisions

## SSH hardening file

Decision: Put the SSH hardening in /etc/ssh/sshd_config.d/10-hardening.conf

Alternatives: Edit sshd_config directly, or change the yes in 50-cloud-init.conf

Reason: cloud-init and package updates can overwrite those files. So rather have own created file.
