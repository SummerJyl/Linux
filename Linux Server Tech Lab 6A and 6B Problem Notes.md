# Linux Server Tech: Lab 6A and 6B Problem Notes

Problems I ran into, with the cause and the fix. Typos left out.

## Lab 6A: Apache and nginx self-signed certificates

**The PDF didn't match the environment**

- The PDF referenced `lst3` and `virtual-lst-host.conf`. Neither existed on lst2.
- Fix: built `lst-lan-ssl.conf` from scratch using the PDF's screenshot.
- Lesson: run `ls /etc/apache2/sites-available/` before copying a file the PDF mentions.

**Apache wouldn't start**

- `apache2ctl configtest` said Syntax OK, but the restart failed. nginx was holding port 80.
- Found it with `sudo ss -tlnp | grep -E ':80|:443'`.
- Fix: `sudo systemctl stop nginx` and `sudo systemctl disable nginx`.

**`curl -k` hid a blank Common Name**

- The certificate was created with an empty CN. `-k` skips verification, so the test passed anyway.
- Fix: regenerated the cert with `www.lst.lan` as the CN. Verify with `openssl x509 -in <cert> -noout -subject`.

**Leftover content on lst2**

- `/var/www/lst.lan/html/index.php` was left over from an earlier nginx setup. Apache can't run PHP without a module.
- Fix: used a plain `index.html`.

**Right command, wrong machine**

- `a2dissite` failed with "command not found" on the client, because Apache isn't installed there.
- `curl https://www.lst.lan` failed on lst2, because the `/etc/hosts` entry only existed on the client.
- Lesson: run `hostname` before running anything.

**Other 6A items**

- UFW isn't installed on lst2, so the PDF's Step 6 was skipped. `curl` worked without it.
- A closing tag typed as `<VirtualHost>` instead of `</VirtualHost>` and a markdown link pasted into `ServerName` would have broken the config. `cat` the file before enabling the site.
- Backslash line continuation in `openssl` only works if `\` is the very last character on the line. Typing the command on one line avoids it.
- nginx: `nginx -t` failed because the key file didn't exist yet. The PHP block in the default site was commented out, so I used a separate site file. Apache and nginx can't both bind 443, so Apache had to be stopped first.
- Task 2 evidence: use a different page text for nginx than for Apache so the screenshot proves which server answered. The access log line shows the visit.

## Lab environment (netlab and KVM)

- **`virsh` hit the wrong libvirt instance.** Plain `virsh` said the `default` network wasn't found. Use `virsh -c qemu:///system`. The DHCP lease table was empty anyway, so I used the VM consoles and `hostname -I`.
- **Placeholders typed literally.** Typing `<192.168.122.202>` with angle brackets made bash treat them as redirection. Placeholders never include the brackets.
- **Lost the main lab page after undocking a console.** The machine list lives on the main lab page in the browser, not on the Mint desktop. The four desktops are just the Mint desktop switcher and are harmless.
- **Snapshot:** `virsh -c qemu:///system snapshot-create-as --domain lst2 --name apache2-ssl-complete --description "..." --disk-only` worked while lst2 was running.

## Lab 6B: MariaDB replication

**"unknown option --log-bin" on every `mariadb` login**

- The replication lines were under `[mysql]` (the client section) instead of `[mysqld]`.
- Fix: put `log-bin`, `binlog-do-db=emp` and `server-id=1` under `[mysqld]`. On lst1 the line is `server_id=2` under `[mysqld]`.

**Commands typed into the wrong shell**

- Linux commands at the `MariaDB [...]>` prompt hang, waiting for a `;`. SQL at a `$` prompt gives "command not found."
- Check the prompt first. `\c` cancels a half-typed SQL statement. An unbalanced quote leaves a `'>` prompt.

**bind-address**

- The active line was `127.0.0.1` and the `0.0.0.0` line was commented out. `grep -rn bind-address /etc/mysql/` finds the file (`50-server.cnf`).
- Fix: change the active line to `0.0.0.0`, restart, then verify with `sudo ss -tlnp | grep 3306`.

**The binlog position moved**

- I reloaded the dump on lst2 by mistake, which advanced the position from 329 to 1565.
- Lesson: run `SHOW MASTER STATUS` right before `CHANGE MASTER TO`, and don't touch lst2's data in between.

**scp direction**

- `scp` runs on the machine that has the file. Or pull it from the other machine: `scp sysadmin@<lst2-ip>:emp.sql ~`.

**Replication error 1236, "could not find first log file"**

- lst1 had the wrong log file or position. Exec position showed 1505, not 1565.
- Fix: `STOP SLAVE; RESET SLAVE;`, re-enter `CHANGE MASTER TO` with the exact file name (`mysqld-bin.000001`) and position, then `START SLAVE;`.
- Success looks like `Slave_IO_Running: Yes`, `Slave_SQL_Running: Yes`, and no text in `Last_IO_Error`.

**PDF versus my setup**

- The PDF used `db_emp` and `tb_emp`. The assignment used `emp`, so I used my own names throughout.
- The PDF showed MariaDB 10.6. Mine was 11.8. The steps worked the same.
- The PDF's "another config for lst1" page (position 804) was an example from its own run and would have broken working replication.

## Habits that would have prevented most of this

1. Run `hostname` before every command, and put it in the frame of submission screenshots.
2. Read the prompt: `$` for Linux commands, `MariaDB [...]>` for SQL.
3. Type commands on one line and without placeholder brackets.
4. `cat` a config file after editing it, before restarting a service.
5. Check what the PDF names (files, databases, hosts) against what exists on the VM.
