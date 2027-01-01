# Contributing

Thanks for your interest. This is a small project — issues and PRs are welcome.

## One-time setup

```bash
uv sync                              # install dependencies
uv run pre-commit install            # enable the gitleaks and ruff hooks
```

## Running tests and hooks

```bash
uv run pytest                        # run the test suite (coverage gate: 100%)
uv run pre-commit run --all-files    # run the gitleaks and ruff hooks manually
uv run ruff check src/ tests/        # lint
uv run ruff format --check src/ tests/  # check formatting
uv run mypy src/mt5_pnl_exporter     # type-check
uv build                             # build sdist + wheel
uv run twine check --strict dist/*   # validate package metadata and README rendering
```

Before opening a PR, follow [`verify-mt5-pnl-exporter`](.claude/skills/verify-mt5-pnl-exporter/SKILL.md). It shows how to look at an export without an MT5 terminal, and what evidence each kind of change needs.

## Regenerating the schema

After editing the `Snapshot` model or any of its nested models in `snapshot.py`, regenerate `schema/snapshot.schema.json`:

```bash
uv run mt5-pnl-exporter schema
```

`tests/test_schema_file.py` fails CI if the committed schema drifts from the model. Commit the regenerated file alongside the model change.

## Smoke-test a real export

Before publishing a new version, exercise a real MT5 export from your working tree. `MetaTrader5` is Windows-only, so this runs on the Windows host where MT5 lives — the cross-platform checks (`pytest`, `ruff`, `mypy`) run anywhere.

1. Prepare the host once — see the README's [Prepare the MT5 host](README.md#prepare-the-mt5-host) section (dedicated terminal + first-run login).
2. `uv sync --extra mt5` — install dependencies including `MetaTrader5` from the clone.
3. Store credentials if you haven't already: `uv run mt5-pnl-exporter set-investor-password <login>` and `uv run mt5-pnl-exporter set-encryption-passphrase`.
4. `cp config.example.yaml config.yaml` and fill in `terminal_path` and `accounts`.
5. `uv run mt5-pnl-exporter export` — confirm it logs `OK` per account and writes the snapshot.
6. Verify the snapshot decrypts and validates — this exercises the same `age → gzip → JSON` read path a consumer uses. The on-disk file is ciphertext, so opening it directly won't work; read it back via the API:

   ```bash
   uv run python -c "from pathlib import Path; import mt5_pnl_exporter.snapshot as s, mt5_pnl_exporter.secrets as sec; snap = s.read(Path(r'<snapshot_path>'), sec.get_encryption_passphrase()); print(snap.generated_at, '|', len(snap.closed_deals), 'deals,', len(snap.entry_deals), 'entries,', len(snap.orders), 'orders,', len(snap.open_positions), 'open,', len(snap.cash_flows), 'cash flows,', len(snap.symbols), 'symbols'); [print(a.login, a.label, a.balance, a.equity) for a in snap.accounts]"
   ```

   Replace `<snapshot_path>` with the value of `snapshot_path` from your `config.yaml`. The `r'...'` raw-string prefix keeps a Windows backslash path (e.g. `Z:\mt5-pnl-exporter\mt5.json.gz.age`) from being mangled by Python escape sequences. If it prints without raising, the file is structurally sound — `read()` reverses the pipeline and validates the full pydantic model.

Steps 2–6 test the code in your working tree. To also test the **packaged artifact** a consumer installs (entry point and the `[mt5]` extra), build and install the wheel before publishing:

```bash
uv build                                   # produces dist/*.whl
uv tool install "./dist/mt5_pnl_exporter-<ver>-py3-none-any.whl[mt5]"
mt5-pnl-exporter export                    # runs the installed tool, not the clone
```

## Dependency updates

Dependencies are kept current by [Renovate](https://docs.renovatebot.com/) (config: [`renovate.json`](renovate.json), which extends the shared [renovate-config](https://github.com/tanem/renovate-config)), which manages both GitHub Actions and Python dependencies (`pyproject.toml` / `uv.lock`):

- GitHub Actions are pinned to commit SHAs (not mutable tags) for supply-chain integrity; Renovate keeps the SHA and its version comment current.
- Digest, minor, and patch updates **auto-merge** once the release is three days old and the `tests` workflow passes. Security fixes skip the wait.
- Major updates, and any `MetaTrader5` bump (Windows-only optional extra that CI cannot exercise), open a PR for manual review.
- `lockFileMaintenance` periodically refreshes `uv.lock` to pick up transitive security patches. Its PRs wait for manual review.
- Renovate checks direct dependencies against the [OSV](https://osv.dev/) vulnerability database and opens a fix PR when one has a known vulnerability. The Dependency Dashboard issue lists those advisories.

Don't hand-bump these versions — let Renovate's PRs flow through.

## Testing changes before a release

For code or behaviour changes, test the **built artifact** directly on the Windows host, as described at the end of [Smoke-test a real export](#smoke-test-a-real-export) — no publish needed, and it exercises the exact bytes a user installs.

**TestPyPI is not the place to test code changes.** Two limits make it awkward:

- **Versions are immutable.** Each upload needs a unique version, and the workflow's `skip-existing: true` means a repeat `workflow_dispatch` at the same version is silently skipped — a new build would not replace the old one. You'd have to bump to a pre-release version (`1.1.0.dev1`, `1.1.0rc1`, …) on every iteration.
- **It doesn't mirror dependencies.** Installing from TestPyPI needs `--extra-index-url https://pypi.org/simple/` so `typer`, `pydantic`, `MetaTrader5`, etc. resolve from real PyPI.

Use TestPyPI only to rehearse the **publish mechanics** (the OIDC handshake, the rendered page, metadata) when you change packaging or `release.yml` itself — via the `workflow_dispatch` run described under [Releasing](#releasing).

## Releasing

Releases publish to PyPI via [Trusted Publishing](https://docs.pypi.org/trusted-publishers/) — there is no stored API token. The publish workflow is [`.github/workflows/release.yml`](.github/workflows/release.yml).

**How it's wired:**

- The repo has two GitHub Environments, `pypi` and `testpypi`. The `pypi` Environment requires a reviewer (`tanem`), so a real publish pauses for manual approval before the immutable upload. "Prevent self-review" is off, so the solo maintainer approves their own release.
- Both indices have a pending publisher registered — owner `tanem`, repository `mt5-pnl-exporter`, workflow `release.yml`, environment `pypi` (PyPI) / `testpypi` (TestPyPI). Each index needs this registered once before its first publish.

**Rehearse to TestPyPI** — validates the OIDC handshake and the rendered page without burning a real version:

1. Actions tab → `release` workflow → Run workflow (`workflow_dispatch`). Builds and uploads to TestPyPI.

**Publish a real release:**

1. Tag the commit, e.g. `git tag v1.0.0`.
2. Draft a GitHub Release against that tag with release notes (the notes are the changelog).
3. Publish the Release. The `release: published` event runs `release.yml` and the publish job pauses on the `pypi` Environment. Approve it in the Actions tab; the job then builds and uploads to PyPI.

A PyPI version is immutable once uploaded — the version number cannot be reused. The TestPyPI rehearsal de-risks the first upload.

## Conventions

See [`AGENTS.md`](AGENTS.md) — the canonical reference for coding style, architectural rules, and gotchas (British/Commonwealth English, no module-level `MetaTrader5` import, doc-sync rule, etc.). Coding agents load it automatically (Claude Code via the one-line `CLAUDE.md` import), but it reads as a normal project doc.
