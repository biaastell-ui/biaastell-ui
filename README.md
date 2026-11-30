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

Two advisories published so far, both fixed in 0.5.0. The first was mine:
[GHSA-64h8-f3pj-3589](https://github.com/biaastell-ui/torquex/security/advisories/GHSA-64h8-f3pj-3589)
— the compose file published `8787` on all interfaces, the setup form counted no failed
attempts, and a fresh install was reachable before it had a password.
[GHSA-2qc3-xgh9-q2g7](https://github.com/biaastell-ui/torquex/security/advisories/GHSA-2qc3-xgh9-q2g7)
— the JWT signing key sat in `data/` next to the task workspaces, so a backup of that
directory was enough to mint admin tokens.

**Merged upstream**

RuoJi6/ARTEX:

- [#176](https://github.com/RuoJi6/ARTEX/pull/176) docs: logo and licence notice were missing from the README.
- [#122](https://github.com/RuoJi6/ARTEX/pull/122) the frontend build copy nested one directory deeper than the README assumed.
- [#87](https://github.com/RuoJi6/ARTEX/pull/87) the resource-status build only compiled on Linux.

Autumn-27/Norma
[#13](https://github.com/Autumn-27/Norma/pull/13): tool-permission updates were written
per key, so a failure halfway left the schema half-applied. One transaction now.

**Open PRs**

RuoJi6/ARTEX [#219](https://github.com/RuoJi6/ARTEX/pull/219): the web UI build step
assumed its output directory existed. It is the same bug I hit as #122, arrived at from
the other side.

**Proposals**

RuoJi6/ARTEX [#251](https://github.com/RuoJi6/ARTEX/issues/251): keep `skills/` out of the
image and mount it, so a user's own skills stop being overwritten by an image update.

**Elsewhere**

Assorted private tooling for recon and pentest automation, plus a handful of small
microservice fixes on team repos in 2025.
