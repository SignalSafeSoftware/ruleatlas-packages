# Dependency verification

Every pull request and branch push audits every registry package version in
`uv.lock`, including workspace development extras and platform-specific records.
The audit uses exact locked hashes and all advisory severities, with binary-only
tool installation. It complements the separate Sonar dependency-risk inventory;
a zero advisory result does not establish license or malicious-package clearance.
No prohibited-license policy is configured in this repository.

The existing required `import-linter` context now collects the package matrix,
DAG/tooling checks, complete dependency audit, and trusted-ref Sonar quality gate.
It fails when any prerequisite fails or is skipped. Fork pull requests preserve
the no-secrets Sonar boundary. Package-specific required contexts keep their names.
The actual DAG check runs in the `tooling` job. Publication triggers and conditions
are unchanged; the separate release workflow can publish from tags or a manual
release retry and must not be used as a check-only workflow.

## SQLAlchemy security minimum

The four direct declarations and generated workspace lock require SQLAlchemy
2.1.10. The maintainer advisory
[GHSA-r8f3-r58r-x62g](https://github.com/sqlalchemy/sqlalchemy/security/advisories/GHSA-r8f3-r58r-x62g)
identifies the previous locked 2.1.6 as affected. The supported fix is documented
in the [2.1.10 release](https://www.sqlalchemy.org/blog/2026/12/04/sqlalchemy-2.1.10-released/).
The package graph and published SQL Philosophy 0.3 contract remain unchanged.
Review current maintainer advisories independently because advisory services can
lag upstream publication, including for unchanged dependencies.

## Documentation and unused transport dependencies

The root development group requires Docutils 0.23.1 to patch
[CVE-2026-144963](https://github.com/advisories/GHSA-c3cf-rq9c-2hg9),
[CVE-2026-144965](https://github.com/advisories/GHSA-7284-627f-6q4p), and
[CVE-2026-144966](https://github.com/advisories/GHSA-v94f-35v7-v735).
This is a development-tool minimum; the runtime packages do not need Docutils.

RuleAtlas AI's unused HTTPX requirement has been removed. No owned package source
imports HTTPX or implements the host's networking adapters. The removal also
removes its exclusive dependencies from the generated lock and addresses the
currently affected HTTPX versions for
[CVE-2026-142228](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/142xxx/CVE-2026-142228.json)
and
[CVE-2026-142229](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/142xxx/CVE-2026-142229.json).
The host adapter version string remains unchanged. This is dependency removal,
not an assertion that affected HTTPX versions have been patched or accepted.

## Pydantic validation fixes

The direct AI and extraction declarations require Pydantic 2.14.2, the
maintainer's patched release for
[CVE-2026-133424](https://github.com/pydantic/pydantic/security/advisories/GHSA-3r8g-cqwr-jr29)
and
[CVE-2026-133429](https://github.com/pydantic/pydantic/security/advisories/GHSA-qpmf-fgh3-ff25).
The generated lock includes its matching pydantic-core release. Existing strict
model validation and package contracts remain in force.
