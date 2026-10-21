# Audit 'n Fix

> [!IMPORTANT]
>
> Remember to use your own judgement, and apply steps as needed in accordance with your scenario.

Modern Bash scripts for auditing and securing, made with a burning passion to challenge red teams.

## Usage

1. Read and execute any manual securing steps in `./manual.md`.

2. Run `sudo ./main.sh`
	- You will be presented with a list of scripts,
		see the section regarding the [sub-scripts](#scripts) to aid your selections.

## Scripts

Located @ `./scripts/`

1. `auth/`: category of scripts relating to authentication.
	- `pam.sh`:
		A script regarding the [PAM](https://answers.securityscientist.net/q/15966/what-is-pluggable-authentication-modules-pam) system.
		This script handles things such as configuring password complexity/length requirements
		and disabling `nullok` (disallowing users with no password to authenticate).
	- `passwd-expiries.sh`:
		A script regarding mandatory password expiration, minimum-before-reset timings,
		along with the timings before a warning is issued to the user regarding their incoming
		mandatory password reset.
		Changes made here apply to only existing users at the moment.
	- `shadows.sh`:
		Moves hashes from

1. `caps/`
	- `limits.conf.sh`
	- `profile.sh`
	- `slices.sh`

1. `kernel/`
	- `active-modules.sh`
	- `inactive-modules.sh`
	- `sysctl.sh`
	- `systemd.sh`

1. `software/`
	- `main-services/`
		- `apache.sh`
		- `nginx.sh`
		- `sql.md`
		- `ssh.sh`
		- `vsftpd.sh`
	- `motd.sh`
	- `repos.sh`
	- `service-audit.sh`

1. `cron.sh`

1. `filesystem.sh`

1. `firewall.sh`

1. `users.sh`
