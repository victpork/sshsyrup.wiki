### systemd (thanks @lstep)
```
[Unit]
After=network.target auditd.service multi-user.target
Description=SshSyrup

[Service]
WorkingDirectory=/path/to/sshsyrup
ExecStart=/path/to/sshsyrup/sshsyrup
KillMode=process
Restart=always
RestartSec=2s

[Install]
WantedBy=multi-user.target
```
### upstart
```
description "sshsyrup"
author "mk"

stop on runlevel [06]
# Running with account sshsyrup
setuid sshsyrup

chdir /path/to/sshsyrup
exec /path/to/sshsyrup/sshsyrup
```
