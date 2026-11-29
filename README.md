### LET ME COOK

Security engineering, mostly on the tooling side. I self-host what I audit, and I read the
Dockerfile before the README.

Most of my public repos are forks. That is intentional: each carries a branch on its way
upstream, or a hardening pass upstream will not take. I fork to ship, not to collect.

**Building**

TORQUEX — a data-free distribution of ARTEX, an AI autonomous pentesting console (Go,
Next.js, PostgreSQL, AGPL-3.0). Same scanning engine, different packaging: pinned
toolchains, a Node install that is checksum-verified instead of piped from a shell, a
compose file that binds loopback, named volumes and nothing from your home directory, and
no in-app updater replacing the binary under you. I maintain the release, the build
pipeline, and the disclosure.

**Security**

Every reported flaw gets an advisory and a fix in the same release. Three so far. The
first was mine: the shipped compose file published `8787` on all interfaces, the first-run
setup had no rate limit, and a fresh install was reachable before it had a password. Fixed
in 0.5.0. The rest came from people running it on public hosts, credited on each advisory.

**Merged upstream**

RuoJi6/ARTEX:

- `#208` the runtime image kept `gcc` and `python3-dev` from the build stage. Multi-stage now.
- `#221` settings page had Chinese strings hardcoded in the component instead of the message table.
- `#236` Node came from `curl … | bash`. Pinned tarball, SHA-256 checked in the Dockerfile.

Autumn-27/Norma `#7`: the SSE reader dropped its deadline whenever a provider stalled
mid-stream, so a hung upstream looked like a long completion.

**Open PRs**

RuoJi6/ARTEX `#244`: bind published ports to `127.0.0.1` by default. The current default
puts a console with no login rate limit on the internet, which is how the 800-instance
census happened.

**Other repos**

modernc-org/sqlite `#312`: a `mode=ro` DSN on Windows resolved relative paths against the
process CWD instead of the database's directory.

projectdiscovery/dnsx `#744`: retry budget was spent on NXDOMAIN, so a slow resolver gave
up on names that did exist.

**Proposals**

RuoJi6/ARTEX `#251`: keep `skills/` out of the image and mount it, so a user's custom
skills stop being overwritten by an image update.

**Elsewhere**

Assorted private tooling for recon and pentest automation, plus a handful of small
microservice fixes on team repos in 2025.
