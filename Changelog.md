# Debian 12 CIS

## CIS Benchmark v1.1.0
## December 2026 - QA fixes

- 1.1.1.3: hfs no longer matched by hfsplus
- 1.1.1.6: checks the overlay module name, /bin/true or /bin/false
- 1.1.1.9: NIST800-53R5 meta key
- 1.1.1.10: manual check, modprobe without a module could never pass
- 1.1.2.x: mount option tests skipped when the partition is not mounted
- 1.1.2.x: fstab patterns ignore commented lines
- 1.1.2.1.2 - 1.1.2.1.4: tmp.mount options read from the persistent config
- 1.1.2.5.1: NIST800-53R5 key
- 1.6.2, 1.7.2: banner trimmed
- 2.1.4: masked unit is named.service
- 2.1.18: nginx-plus checked
- 2.1.20: skipped on desktop or xwindow_server
- 2.1.21: skipped on mail servers, ports 25, 465, 587, inet_interfaces from postconf
- 2.4.1.8: cron.allow group root or crontab
- 2.4.2.1: at.allow group root or daemon
- 4.1.1: single firewall test from the benchmark script
- 5.1.x: sshd file tests read deb12cis_sshd_config_file
- 5.1.x: commented defaults no longer pass
- 5.1.4: access test can pass
- 5.1.7: ClientAlive values anchored
- 5.1.16: MaxAuthTries anchored
- 5.1.17: MaxSessions 1 accepted
- 5.2.2: use_pty list form, !use_pty fails
- 5.3.3.1.2: unlock_time 0 or 900 and above
- 5.4.1.5: root checked only with deb12cis_inactivelock_include_root
- 5.4.2.4: locked root accepted
- 5.4.3.1: commented nologin line ignored
- 6.1.2.1.2: pem regexes closed
- 6.1.3.6, 6.1.3.7: skipped on log servers, rsyslog forward forms accepted
- 6.2.2.2: keep_logs anchored
- 6.2.2.4: space_left_action anchored
- 6.2.3.x: rules file checks use grep -h, auid typos removed
- 6.2.3.13: b64 delete rule checked
- 6.2.3.14: apparmor path with or without trailing slash
- 6.2.3.20: immutable check from the benchmark
- 7.1.11: benchmark exclusions, sticky bit checked
- 7.2.3: no temporary files
- 7.2.9: interactive users from the benchmark shell list
- level gates and meta follow the Server profile (1.1.1.10, 2.1.20, 2.2.5, 5.4.1.2, 6.3.3 and others)
- standalone.yml includes 6.1.2.x
- .gitignore secret patterns
- 1.5.x, 3.3.x: persistent sysctl values checked as well as running values
- 1.5.2: ptrace_scope 1, 2 or 3 accepted
- 3.1.2: wireless driver modules checked as in the benchmark: not loadable, not loaded, deny listed
- 3.3.1, 3.3.2: skipped when deb12cis_is_router
- 3.3.x: IPv6 tests skipped when IPv6 is not required, ipv4 forwarding test always present
- 1.6.4: absent /etc/motd passes, 1.6.4 - 1.6.6 accept 644 or stricter
- 5.4.1.1 - 5.4.1.3: login.defs values anchored
- 5.4.1.5: root a separate test, skipped unless deb12cis_inactivelock_include_root
- 5.4.2.6: benchmark weak umask check, absent files pass
- 5.4.3.3: benchmark umask script
- 6.1.3.6: skipped unless deb12cis_remote_log_server
- 6.1.3.7: imtcp checks in rsyslog.conf and rsyslog.d
- 6.1.4.1: benchmark log file classes, owner and group checked
- 6.2.4.1 - 6.2.4.3: whole audit log directory, fail when auditd.conf is missing
- 7.1.12: files and directories, benchmark mount filter
- 1.3.1.2: apparmor=1 and security=apparmor checked on every grub.cfg linux line
- 1.7.10: XDMCP test scoped to the xdmcp section of the gdm3 config
- 6.2.1.3: audit=1 checked on every grub.cfg linux line
- 6.2.1.4: audit_backlog_limit checked on every grub.cfg linux line
- 6.2.3.x: audit rule tests read auid from min_int_uid
- 5.4.2.7, 7.2.9: UID boundary read from min_int_uid
- 6.2.3.6, 6.2.3.9, 6.2.3.10: auid unset, -1 or 4294967295 accepted
- 7.2.2: test reads /etc/shadow as a file
- vars: min_int_uid added, unused telnet server keys removed

# 1.1.0 - Initial

## October 2026 Updates

- 1.1.2.6.4 and 1.1.2.7.4 gated on their own rule toggles
- 1.3.1.3 AppArmor profile count comparison corrected
- 1.3.1.4 complain mode test made dash-compatible and corrected
- 1.5.1 and 1.5.2 sysctl conf regex fixed, conflicting values detected
- 1.5.3 limits regex anchored to the file path
- 1.7.2 checks the gdm profile and the dconf db banner settings
- 1.7.3 checks the gdm profile and the dconf db disable-user-list setting
- 2.4.1.3 to 2.4.1.7 split into one file per control
- 4.3.3 iptables flushed test uses iptables -S without policy lines
- 5.1.2 private key mode 0600 required when group is root
- 5.1.3 public host key perms test fixed: variable name, mask /133
- 5.1.2 and 5.1.3 find -name globs quoted
- 5.1.5 sshd_config.d Banner grep missing space fixed
- 5.3.3.4.1 and 5.3.3.4.2 brace expansion replaced with explicit file list
- 5.4.1.1 to 5.4.1.3 per-user checks flag each failing account
- 5.4.1.1 to 5.4.1.3 per-user checks skipped unless deb12cis_force_user_* set
- 5.4.1.5 per-user INACTIVE check flags each failing account
- 5.4.1.5 INACTIVE default regex anchored
- 5.4.2.1 detects any non-root UID 0 account
- 5.4.2.2 and 5.4.2.3 GID 0 tests flag any non-root entry
- 5.4.2.5 root PATH test detects empty and relative entries
- 6.1.1.3, 6.1.2.2 to 6.1.2.4 and 6.1.3.3 journald tests read systemd-analyze cat-config
- 6.1.2.1.4 checks not enabled and not active instead of masked
- 6.1.3.5 rsyslog rule regexes anchored and escaped
- 6.2.4.1 to 6.2.4.10 test bodies realigned to their titles
- 6.2.4.x log, config and tool tests report every non-compliant file
- 6.3.2 cron check requires an aide --check or --update job
- 6.3.2 timer check uses dailyaidecheck units, service static or enabled
- 7.1.11 and 7.1.12 df mount point column corrected
- 7.1.12 find limited to unowned and ungrouped files
- 7.1.13 lists SUID/SGID files, fails on unpackaged or modified ones
- 7.2.5 to 7.2.8 duplicate checks sort before uniq -d
- 7.2.9 home directory mode check covers every home directory
- 7.2.9 owner check exit status and /nonexistent home corrected
- run_audit.sh: OS name and version fallback without /etc/os-release
- vars/CIS.yml: force_user defaults added, unowned search path spacing fixed
- LICENSE: company name updated to MindPoint Group - A Quantum Sky Company
- 6.2.3.6 live rule regex accepts the -S all form auditctl prints
- 6.3.3 reads the Debian AIDE config path /etc/aide/aide.conf
- 1.7.2 and 1.7.3 check system-db:gdm and the gdm.d keyfiles
- 1.7.4 to 1.7.9 dconf paths templated, section headers matched literally
- 1.7.5, 1.7.7 and 1.7.9 lock tests read every file in the locks directory
- 1.7.4 checks the user profile

## Sep26

- 6.2.3.6 was a placeholder that echoed "Manual" then asserted the output must not contain
  "Manual", so it could only ever fail and checked nothing. Replaced with conf and running
  checks on the -k privileged rules, matching 6.2.3.5

## Aug26

- 5.4.2.8 used bash process substitution. Goss runs commands under sh, which is dash on Debian,
  so the check failed to parse, produced no output and always reported compliant. Rewritten
  POSIX-safe and verified against a real host
- 5.4.1.6 used a bash [[ ]] test, so the comparison never fired, and asserted on "Failure" while
  the script echoes "failure". Both corrected, plus a guard for accounts with no last-change date
- 2.3.2.1 joined the configured NTP names with no separator, so the pattern only matched when
  exactly one pool or server was set
- Added .yamllint so the repo has a working YAML gate, and cleared the issues it surfaced in
  vars/CIS.yml (sequence indentation, comment spacing, missing trailing newline)
- 1.6.1, 1.6.2 and 1.6.3 carried an unterminated regex '!/[Ll]inux' which goss treats as a
  literal substring, so the OS-leak check never fired
- align_1.1.0 branch
  - 2.1.7: duplicated 2.1.6 ftp content replaced with ldap checks
  - 2.1.15: duplicated 2.1.14 samba content replaced with snmp checks
  - 5.3.3.3.3: duplicated 5.3.3.3.2 content replaced with use_authtok checks
  - 5.4.2.8: missing check added
  - 6.1.2.2: title and CIS_ID corrected
  - 1.4.2: title separator corrected
  - 2.1.6: package name corrected to vsftpd
  - 1.7.2: invalid YAML escaping corrected
  - 6.1.2.x tests moved to own directory, goss.yml include added
  - CISv8 references removed
  - YAML headers added
  - vars/CIS.yml defaults aligned with remediation
  - goss documentation link moved to krameff
  - run_audit.sh replaced with the current version
    - goss version discovery fixed for the krameff two line banner
    - OS discovery replaced by BENCHMARK_OS
    - AUDIT_BIN_MIN_VER raised to 0.4.8, typos corrected
  - goss.yml and vars/CIS.yml given YAML document markers
  - 6.2.4.3: checked owner not group, stat %U corrected to %G
  - 6.2.4.3: accepts root or adm, matching the benchmark
  - README updates and updated contributing and contributors

## March26

- Title updates
- meta data aligned
- renamed several variables inline with remediation role
  - deb12cis_gui to deb12cis_desktop_required
  - deb12_time_pool_name to deb12_time_pool
  - Tidy up of SSHD var naming including ciphers, Macs and Kex
  - sshd variable naming
  - deb12cis_syslog now deb12cis_syslog_type
  - deb12cis_is_syslog_server now deb12cis_system_is_log_server
- CIS_v8 references removed

## Oct25
PR #9 many thanks to @aderumier fixing 7.2.4-10 numbering
max-concurrent option added and run audit script updated

Thanks to @aderumier
- #11
- #12
- #13
- #14
- #15
- #23

## Aug25
fixed time pool naming
updated benchmark

## May 25
Initial release



# 1.0.0 - Initial
# based upon Version 1.0.1 - 15-04-2024

