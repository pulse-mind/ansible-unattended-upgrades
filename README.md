Forked from RealSalmon.unattended-upgrades
==========================================
Configure unattended upgrades

The original role, RealSalmon/ansible-unattended-upgrades, is gone from GitHub (and so from Ansible Galaxy):
this fork is maintained instead. Install it with:

    - src: https://github.com/pulse-mind/ansible-unattended-upgrades
      version: main
      name: RealSalmon.unattended-upgrades

Requirements
------------
- Ubuntu (tested on 24.04 and 26.04)
- ansible-core 2.15 or later

Role Variables
--------------
Defaults:

    unattended_upgrades_origins:
      - ${distro_id}:${distro_codename}-security
      - ${distro_id}:${distro_codename}-updates
    unattended_upgrades_blacklist: []
    unattended_upgrades_autofix_interrupted: true
    unattended_upgrades_remove_unused: true
    unattended_upgrades_auto_reboot: false
    unattended_upgrades_reboot_time: "02:00"
    unattended_upgrades_update_package_lists: 1
    unattended_upgrades_download_packages: 1
    unattended_upgrades_autoclean_interval: 7
    unattended_upgrades_upgrade_time: "03:00"
    unattended_upgrades_upgrade_randomized_delay: "30m"

`unattended_upgrades_origins` lists "origin:archive" pairs. The short names of the first versions of the role
(`[security, updates]`) are refused by an assert: unattended-upgrade crashes on them ("not enough values to
unpack") and installs no update. Keep the defaults unless you need another origin.

`unattended_upgrades_blacklist` lists the packages never upgraded (regexps are supported).

`unattended_upgrades_upgrade_time` (UTC) and `unattended_upgrades_upgrade_randomized_delay` set when
apt-daily-upgrade.timer installs the upgrades, through a drop-in
(`/etc/systemd/system/apt-daily-upgrade.timer.d/override.conf`). The upgrades may restart services through
needrestart (PostgreSQL, the application...): keep that time away from backups and busy hours. An empty
time keeps Ubuntu's default (06:00 + up to 60 min).

Check the result on a server with `sudo unattended-upgrade --dry-run --debug`.

Dependencies
------------
None
