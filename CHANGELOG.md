# Changelog

## 0.2.8

- Refresh the MCP SDK, Tokio and transitive Cargo dependencies.
- Enable squash auto-merge for Dependabot Cargo updates after required checks pass.
- Add the optional Buy Me a Coffee link to the repository and its documentation.

## 0.2.7

- Update `serde_json` to 1.0.157 for RUSTSEC-2026-0649, RUSTSEC-2026-0650 and RUSTSEC-2026-0659.
- Replace yanked Serde and `pin-project-lite` versions in the lockfile.
- Update the MCP SDK to 3.12.1.

## 0.2.6

- Set the PostgreSQL search path and statement timeout in one query when a default schema is configured.
- Fetch Oracle results in blocks of up to 32 rows after the first row.
- Check repeated write-table references once per batch on PostgreSQL, MySQL and Oracle.
- Test tenant changes within a batch and concurrent calls under PostgreSQL RLS and Oracle VPD.
- Add README prompts for installation and database setup. Network database examples use password environment variables.

## 0.2.5

- Update `url` to 2.5.9 for RUSTSEC-2026-0592 (stack overflow on nested `blob:` URLs).
- Clarify `execute_sql` input alternatives, access modes, results and retry safety.
- Describe its request fields, batch statements and typed parameter formats in the MCP schema.

## 0.2.4

- Publish MCPB bundles for macOS, Linux and Windows on x64 and ARM64.
- Publish package metadata to the official MCP Registry after each GitHub release.
- Add Glama maintainer metadata.

## 0.2.3

- Use the published `oracledb 26.0.0-beta.6` release instead of a Git revision,
  retaining authentication for Oracle accounts with an `11G` password verifier.
- Preserve Oracle date and timestamp output with nine fractional second digits,
  including zero fractions, when using the new driver.

## 0.2.2

- Bundle patched SQLite through the upstream SQLx fix for RUSTSEC-2026-0459.
- Update the MCP SDK for RUSTSEC-2026-0462 and refresh TOML and UUID dependencies.
- Update the security workflow actions.

## 0.2.1

- Shorten the `execute_sql` tool description and keep database context instructions in the MCP server instructions.

## 0.2.0

- Read Microsoft SQL Server over verified TLS with a SQL login.
- Inspect indexes and constraints with `describe_database`.
- Get estimated query plans with `explain_query` on all five databases.
- Test a configured connection with `--test-connection <database_id>`.
- Include the privacy policy in release packages.

## 0.1.2

- Support Oracle accounts with only an `11G` password verifier, including on Oracle 19c.

## 0.1.1

- Update the direct `base64` dependency from 0.22.1 to 0.23.1.

## 0.1.0

- Oracle, PostgreSQL, MySQL and SQLite over MCP STDIO.
- TOML connection catalog with descriptions, credentials and three access modes.
- Native SQL bindings, bounded results and ordered transactional batches.
- Oracle package calls and PostgreSQL transaction-local context for VPD/RLS.
- Binaries for macOS, Linux and Windows on x64 and ARM64, with a SQLite demo.
