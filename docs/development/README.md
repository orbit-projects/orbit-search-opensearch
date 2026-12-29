# Orbit OpenSearch: development

The manifest declares support for Python `>=3.11,<3.15`. Check workflow results before describing
which versions have actually been exercised in CI.

## Local checks

From this repository, in an environment where the declared `orbit-search` dependency is available:

```bash
python -m pip install -e '.[dev,opensearch]'
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
```

The default tests use a fake client and need no OpenSearch service. The live integration test skips
when `ORBIT_OPENSEARCH_URL` is absent. When enabled, it creates and deletes a randomly named index;
use a disposable cluster and narrowly scoped credentials. Remote targets require the explicit
`ORBIT_OPENSEARCH_ALLOW_REMOTE_TESTS=1` opt-in.

The fake-client suite covers request translation, pagination, response validation, errors, and
client lifecycle. It does not establish OpenSearch server behavior. The opt-in live test exercises
the configured service when enabled. Use hosted workflow results for CI status and record the
server and client versions when reporting a live integration run.

## Contribution guidance

Add focused tests when changing query translation, request timeout propagation, PIT cleanup,
cursor authentication, response validation, error normalization, or client shutdown. Keep provider
tests deterministic with fakes and use the live test for SDK/server behavior. Update the README and
relevant architecture, operations, or security guide when observable behavior changes. Record the
exact OpenSearch and client versions for live checks; a local check is not evidence of hosted CI or
production validation.

## Release readiness

Before publication, align the alpha version and supported CPython 3.11–3.14 range in
`pyproject.toml`, `CHANGELOG.md`, and release notes. Inspect the wheel and source distribution for
the adapter, optional OpenSearch extra, license, typing marker, and dependency metadata. Verify the
async client and OpenSearch server support range against the vendor's current compatibility policy
and list the combinations actually exercised.

Review query translation and cursor behavior. Confirm portable full-text and exact filters map to
parameterized Query DSL; pages remain at most 100 hits; PIT plus `search_after` produces the
documented bounded cursor; and cursor signatures require a shared high-entropy secret across all
workers. Keep PIT expiry at one minute visible to operators. Verify partial or timed-out responses
are rejected, request timeouts and cancellation are propagated, provider errors are sanitized, and
shutdown drains active searches before closing the owned client. Do not imply index provisioning,
ingestion, mapping management, or automatic retries.

Review TLS and credential setup: certificate verification stays enabled by default, no default
credentials exist, and credentials, CA roots, and cursor secrets come from protected configuration.
Treat cursors as sensitive because they carry snapshot identifiers; never log them. Keep local
HTTP/TLS overrides explicit.

Separate fake-client and hosted CI results from disposable OpenSearch integration evidence. A live
check should identify server/client versions, TLS/auth setup, index mapping, query/filter cases,
partial/timeout behavior, PIT/cursor sharing, and client shutdown exercised. Remote tests require
the explicit opt-in and must not use shared or production indexes. A single local server/client
combination does not establish the full support matrix or production topology; document gaps.
