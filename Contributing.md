# Contributing

Thank you for your interest in contributing to EdsDcfNet!

---

## Branching Model

This project uses a **`develop` → `main`** integration flow:

```
feat/my-feature ──┐
fix/some-bug    ──┤──► develop ──► main
refactor/xyz    ──┘      │           │
                    beta pre-release  stable release
```

| Branch | Role |
|--------|------|
| `main` | Stable, production-ready. Every merge triggers a stable NuGet release. |
| `develop` | Integration branch. Every merge triggers a beta NuGet pre-release (e.g. `1.5.0-beta.1`). |
| `feat/*`, `fix/*`, `refactor/*` | Short-lived work branches, always branched from `develop`. |

---

## How to Contribute

### 1. Fork and Clone

```bash
git clone https://github.com/dborgards/eds-dcf-net.git
cd eds-dcf-net
```

### 2. Create a Branch from `develop`

```bash
git checkout develop
git pull origin develop
git checkout -b fix/my-fix
```

### 3. Make Your Changes

- Follow the coding conventions of the existing codebase
- All public API methods should be covered by tests
- Use `CultureInfo.InvariantCulture` for all numeric/date parsing and formatting

### 4. Run Tests Locally

```bash
dotnet test --configuration Release -f net10.0
```

All tests must pass before opening a PR. The checker tests target `net10.0`. The library tests also target `net48` to exercise the `netstandard2.0` asset on Windows with .NET Framework 4.8. On Windows, omit `-f net10.0` to run both targets.

### 5. Open a Pull Request

Open a PR targeting **`develop`** (not `main`). Feature/fix/chore PRs use squash (or rebase), as permitted by the ruleset; the squash message must be a Conventional Commit. The release PR `develop` → `main` uses a regular merge commit. Complete the repository's [public API compatibility checklist](https://github.com/dborgards/eds-dcf-net/blob/v1.17.0/CONTRIBUTING.md#public-api-compatibility-checklist) when changing public surface area.

CI runs for PRs into `develop`/`main`, pushes to `develop`, and manual dispatch. A branch without an open PR is not built on push. Documentation-only PRs into `develop` and documentation-only pushes to `develop` skip restore/build/tests/coverage/ApiCompat while reporting successful required build and coverage checks; PRs into `main` and manual runs perform the full checks.

---

## Commit Convention

This project uses [Conventional Commits](https://www.conventionalcommits.org/). The `semantic-release` tool derives the next version number automatically from commit types.

```
<type>(<optional scope>): <description>
```

### Commit Types

| Type | Version Bump | When to Use |
|------|-------------|-------------|
| `feat` | minor | New user-visible feature |
| `fix` | patch | Bug fix |
| `perf` | patch | Performance improvement |
| `revert` | patch | Reverts a previous commit |
| `docs` | — | Documentation only |
| `refactor` | — | Internal restructuring, no behaviour change |
| `test` | — | Adding or fixing tests |
| `build` | — | Build scripts, dependencies |
| `ci` | — | CI/CD configuration |
| `chore` | — | Everything else |

### Breaking Changes (Major Bump)

Add a `BREAKING CHANGE` footer to the commit body:

```
feat: redesign public API

BREAKING CHANGE: CanOpenFile.Eds.ReadFile now returns a Result type instead of throwing
```

### Examples

```
feat(cpj): add support for multiple network topologies
fix(parser): handle missing [DeviceInfo] section gracefully
test: add round-trip test for modular EDS files
docs: document $NODEID formula evaluation
```

---

## Release Process

Releases are **fully automated** via `semantic-release`:

| Trigger | Result |
|---------|--------|
| Merge PR into `develop` | Beta pre-release published to NuGet (e.g. `1.5.0-beta.1`) |
| Merge `develop` into `main` | Stable release published to NuGet + GitHub Release created |

Maintainers decide when to promote `develop` → `main`. After the stable release workflow completes successfully, merge `main` back into `develop` with a regular merge commit to bring generated versions and release history forward. Release commit messages are exactly `chore(release): <version>` without generated notes or skip directives.

From v1.17.0, each release publishes two NuGet packages with the same version, `EdsDcfNet` and `EdsDcfNet.Checker`. The tool bundles the library assembly from that build. The workflow packs both before publishing them through NuGet trusted publishing.

`CHANGELOG.md` and release notes are generated. Put release-visible changes in Conventional Commit subjects, and breaking changes in a `BREAKING CHANGE:` footer; do not hand-edit the changelog.

---

## Coding Guidelines

### Culture Independence

Always use `CultureInfo.InvariantCulture` for numeric and date operations:

```csharp
// Correct
int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result);
value.ToString(CultureInfo.InvariantCulture);

// Wrong — depends on system locale
int.TryParse(value, out var result);
value.ToString();
```

### Zero Dependencies

Do not add external NuGet package dependencies to `EdsDcfNet`. The library must remain dependency-free. Utility code should be implemented directly.

### Round-Trip Fidelity

When adding support for new EDS/DCF sections:
1. Map known fields to typed model properties
2. Keep unknown keys in the section object's `RemainingEntries`, or `SectionRemainingEntries` for known sections without their own model object
3. Keep whole unparsed sections in `AdditionalSections` and preserve their ordering/placement
4. For XDD/XDC, retain unmodeled XML and test schema-shaped output; typed profile views edit this retained content

### Test Coverage

- Every new parser feature needs a positive and a negative test case
- Use `Eds.ReadString` / `Dcf.ReadString` for in-memory test fixtures
- Aim for round-trip tests: read → modify → write → read back → assert

---

## Coverage checks

The repository requires 95% total line coverage through `tools/enforce-coverage-threshold.sh`. For added source lines, generate a fresh Cobertura report and use the shared diff gate:

```bash
git fetch origin develop
mkdir -p TestResults
results="$(mktemp -d "TestResults/changed-lines.XXXXXX")"
dotnet test tests/EdsDcfNet.Tests/EdsDcfNet.Tests.csproj \
  --configuration Release --framework net10.0 \
  --collect:"XPlat Code Coverage" --results-directory "$results"
bash tools/changed-lines-coverage.sh "$results" origin/develop
```

The changed-lines gate defaults to `src` and 95%. It includes committed, staged, and unstaged changes since the merge base and combines line hits across reports. See the [contribution guide](https://github.com/dborgards/eds-dcf-net/blob/v1.17.0/CONTRIBUTING.md#changed-lines-coverage) for details.

---

## Building from Source

```bash
# Restore packages
dotnet restore

# Build
dotnet build --configuration Release

# Run tests
dotnet test --configuration Release -f net10.0

# Run examples
dotnet run --project examples/EdsDcfNet.Examples
```

Build `EdsDcfNet.slnx` with the .NET SDK selected by `global.json` (11.0.100 with latest patch roll-forward). Running the `net10.0` tests also requires the .NET 10 runtime.

---

## Reporting Issues

- Bug reports and feature requests: [GitHub Issues](https://github.com/dborgards/eds-dcf-net/issues)
- Security vulnerabilities: see [SECURITY.md](https://github.com/dborgards/eds-dcf-net/blob/main/SECURITY.md) for the responsible disclosure process

---

## See Also

- [[Architecture|Architecture]]
- [[API Reference|API-Reference]]
- [CONTRIBUTING.md](https://github.com/dborgards/eds-dcf-net/blob/main/CONTRIBUTING.md) in the repository
