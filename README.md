# Debian 12 Syver config

## Overview

### Based on CIS Debian Linux 12 Benchmark v2.0.0

[Centre For Internet Security]

This repository is set of configuration files and directories to run the audit of the relevant benchmark of Debian 12 servers

This is configured in a directory structure level.

## variables

file: vars/CIS.yml (standalone runs; a role run writes its own vars file from the role defaults)

Please refer to the file for all options and their meanings

The listed variable for every control/benchmark can be turned on/off or section

- Other controls
  - run_heavy_tests (slow filesystem-wide searches, skipped with a reason when false)

- Bespoke options

  If a site has specific options e.g. password complexity these can also be set.

## Requirements

syver >= 0.20.0 - the continuation of goss. The audit file is syver.yml, using syver discovery and skip-reason so every
not-applicable test is reported as skipped with its reason. Syver replaces goss as it is a signed fork that is regularly updated.
root privileges

## Branches

If running as part of the ansible playbook, this will pull in the relevant branch for the version of benchmark you are remediating.

- e.g. v2.0.0 will pull in branch benchmark_v2.0.0

Devel is normally the latest benchmark version, so maybe different from the version of benchmark you wish to test.
Details will show in the README as part of the remediation as to the benchmark for the version it is written for.

## Usage

For the latest information on audit and how it can be used please visit

`run_audit.sh` runs syver against `syver.yml`; `-w` sets the system type to Workstation (default Server).


[Read the Docs - Audit]

## Extra settings

Ability to add your own requirements is available in several sections

## Support

[Discord Community Discussions]

[Enterprise Support]

[MindPoint Group - A Quantum Sky Company]

## Contributing

Bug reports and feature requests are welcome from everyone, please raise an issue.

Pull requests are accepted from approved contributors only. To be onboarded, join the [Discord Server](https://www.lockdownenterprise.com/discord) and request contributor access. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full process.

## Links and Further information

- [Syver]
  - [Syver documentation]
  - [goss vs Syver]
- [Centre For Internet Security]

<!----
README Links
---->

[Centre For Internet Security]: https://www.cisecurity.org
[Read the Docs - Audit]: https://ansible-lockdown.readthedocs.io/en/latest/audit/getting-started-audit.html

[Syver documentation]: https://github.com/krameff/syver/blob/main/docs/index.md

[goss vs Syver]: https://github.com/krameff/syver/blob/main/docs/goss-vs-syver.md

[Syver]: https://github.com/krameff/syver

[MindPoint Group - A Quantum Sky Company]: https://mindpointgroup.com/cybersecurity-consulting/automate/baseline-modernization#GH_LockdownReadMe
[Discord Community Discussions]: https://www.lockdownenterprise.com/discord
[Enterprise Support]: https://lockdownenterprise.com#GH_LockdownReadMe
