# Command-line Checker

Use `edsdcf-check` to check a single EDS or DCF file, or scan a directory recursively before accepting device files in CI. The `EdsDcfNet.Checker` .NET tool bundles the matching library version and runs on .NET 10 or later.

```bash
dotnet tool install --global EdsDcfNet.Checker --version 1.17.0
edsdcf-check device.eds
edsdcf-check --list-rules
```

By default the checker scans the INI source, collects reader diagnostics and validates the loaded model. The text report includes rule IDs and source lines where available. For example, `VAL005` warns that a value such as `010` is read as octal. Use `--no-library` for the raw scan alone.

## Reports and exit codes

```bash
edsdcf-check --format json --output report.json device.dcf
edsdcf-check --format sarif --output edsdcf.sarif devices/
```

Reports go to standard output unless you supply `--output` (or `-o`). For SARIF 2.1.0, run the checker from the repository root so files below it have repository-relative URIs. Moving the report with `--output` does not change those paths.

| Exit code | Meaning |
|-----------|---------|
| `0` | No errors after applying overrides. Warnings are allowed by default. |
| `1` | At least one error, or at least one warning with `--warnings-as-errors`. |
| `2` | Usage or I/O problem, such as an unknown rule ID, an unreadable input or passing only files with unsupported extensions. This takes precedence over findings in files that were checked. |

## Per-rule and per-file settings

To make an octal literal fail CI while allowing other warnings, run `edsdcf-check --severity VAL005=error devices/`. The repeatable `--severity` option accepts `error`, `warning` or `none`. Use `--list-rules --format json` to look up IDs and their default severities.

For shared settings, save a configuration file such as `checker.json` and run `edsdcf-check --config checker.json devices/`.

```json
{
  "severity": { "VAL005": "error" },
  "exclude": ["devices/vendor/**"],
  "overrides": [
    { "files": ["devices/legacy/*.eds"], "severity": { "VAL005": "warning" } }
  ]
}
```

With this config at the repository root, octal literals are errors except in the matching legacy files. Files under `devices/vendor/` are skipped. Globs are case-insensitive and use paths relative to the configuration directory for files beneath it. The checker applies global severities first, then matching overrides in order, then command-line severities.

An invalid `--severity` argument is reported as an `Invalid --severity` usage error even when a configuration file is loaded.

For the C# equivalents, see [[Rule catalog and severity overrides|API-Reference#rule-catalog-and-severity-overrides-v1170]]. The release includes a [rule list and GitHub code scanning example](https://github.com/dborgards/eds-dcf-net/blob/v1.17.0/src/EdsDcfNet.Checker/README.md).
