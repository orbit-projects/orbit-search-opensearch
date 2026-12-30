# Changelog

Notable changes to `orbit-search-opensearch` are recorded here. Entries describe this adapter;
the provider-neutral query contract is maintained by `orbit-search`.

## Unreleased

- Remove workspace-specific sibling checkout instructions from public docs.
- Normalize non-finite provider timing metadata into a safe search error.
- Remove local test and build results from public documentation; hosted CI and live-service checks
  are reported separately.
- Initial release notes for the OpenSearch adapter, including bounded PIT and `search_after`
  pagination, signed cursors, sanitized provider errors, and explicit client lifecycle behavior.
- The adapter translates the supported `orbit-search` query contract to OpenSearch Query DSL.
  Index provisioning, document ingestion, mappings, and automatic retries remain outside its scope.
