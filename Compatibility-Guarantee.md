**This page is about Caddy v1. Caddy 2's compatibility guarantee will be published soon.**

---

Caddy 1 must remain backwards-compatible. This document defines and describes what breaking changes are, and the expectation users can have regarding compatibility on the v1 tree.

- It is expected that a v1 Caddy instance may be upgraded to any newer v1 Caddy instance without requiring changes to its configuration, system, or environment to maintain the current, desired behavior.
- A breaking change is one which violates this expectation.

This compatibility contract applies to:

- Caddy environment variables and CLI flags
- Caddyfile configurations
- Caddy's plugin API

We will try to avoid breaking changes, but in practice, compatibility cannot be guaranteed in all cases. The following scenarios are exempt from the compatibility contract, and we reserve the right to make breaking changes without remediation for:

- **Security.** Confirmed vulnerabilities in which the most practical fix is a breaking change.
- **Undocumented behavior.** That which is not documented or which is documented incorrectly is not subject to compatibility promises.
- **Documentation errors.** If documentation is found to be incomplete, ambiguous, or straying from intended behavior, changes to the documentation may be warranted to ensure its consistency with the software. Such changes could affect the legality of related configuration, etc.
- **Bugs.** Instances which rely on buggy behavior may break when bugs are fixed.
- **3rd-party plugins.** We cannot guarantee the compatibility of any plugins which are not part of the core repository, because third-party plugins are independently owned and maintained.
- **Prereleases.** Features or functionality added in prerelease versions may be removed before the final release of that version.
- **Experimental features.** Features which are documented as experimental or otherwise noted in documentation to be exempt from compatibility guarantees.
- **External systems.** Compatibility is not guaranteed for interop with external deployment, execution, and process supervision software (such as containers and init systems).
- **Protocols.** Protocol-specific options and default settings such as those related to TCP, HTTP, TLS, etc. (For example, Caddy may change its defaults or phase out support for old or weak TLS versions or cipher suites at any time.)

We recommend users always check the release notes before upgrading, and deploy servers to staging or test environments before production.

Subject to the availability of stable ports of Go, Caddy binaries will continue to be supported for at least the following platforms:

- **Linux:** 386, amd64, arm, arm64
- **macOS:** amd64
- **Windows:** amd64
- **FreeBSD:** amd64

We chose these because they are popular and, based on historical trends, we suspect Go will continue to have good support for them in the foreseeable future.

_DISCLAIMER: This guarantee is not a legally-binding contract. The Caddy developers, maintainers, authors, and contributors will not be held liable based on this document. Users accept and acknowledge that compatibility guarantees are based on good faith efforts by the developers, but ultimately the responsibility of stability in your production infrastructure is your own._