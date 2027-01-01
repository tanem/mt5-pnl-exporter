---
name: verify-mt5-pnl-exporter
description: Checks mt5-pnl-exporter with its existing tests, then runs the command and reads a snapshot it wrote. Use before opening a PR that touches src/, schema/, dependencies or packaging, and to see what an export logs and writes.
---

# Verify mt5-pnl-exporter

Run `uv sync`, then the commands in CONTRIBUTING.md under "Running tests and hooks". CI runs the same ones. The tests need no MT5 terminal, keychain or Windows. Run them with nothing else heavy running: on a busy machine a decrypt can be refused, and the test fails with "work factor is too high for this machine's current speed".

Never run `export` with your own config or keychain to check a change. On a Windows host it logs in to a real account.

## Look at an export

```bash
uv run pytest tests/test_cli.py -k "all_record_types or entry_deals_orders" --no-cov --basetemp=build --log-level=INFO -rP
uv run python -c "import gzip, pathlib, pyrage, sys; print(gzip.decompress(pyrage.passphrase.decrypt(pathlib.Path(sys.argv[1]).read_bytes(), 'test-passphrase')).decode())" build/test_export_includes_entry_dea0/snapshot.json.gz.age
```

The first command runs the real `export` code on invented data and keeps what it wrote in `build/`, which it empties first. Check that the log has an `OK` line with the right counts for each account, then `wrote`. pytest captures these messages itself, so they do not show the program's own log format or its redaction of secrets. The second decodes one snapshot without the project's own reader. Check that the records your change affects have the values the test gave them. For another test, change the `-k` filter and the folder name. Do not turn on `log_cli`, which breaks these tests.

## Look at the command

```bash
uv run mt5-pnl-exporter --help
PYTHON_KEYRING_BACKEND=keyring.backends.null.Keyring uv run mt5-pnl-exporter export --config config.example.yaml
```

The second uses an empty keychain, so it must exit 1 with a short message about the missing passphrase and no traceback. On macOS and Linux, a warning about the example file's permissions comes first and is expected. Keep that variable: without it, the command reads your real keychain. In PowerShell, set `$env:PYTHON_KEYRING_BACKEND` first.

## What needs Windows and an MT5 terminal

The tests use a fake source for `export` and a fake `MetaTrader5` module for `MT5Source`. They cannot show that the real package accepts the calls, how login and history sync behave, what a broker sends, or that the keychain works. A person checks that with "Smoke-test a real export" in CONTRIBUTING.md. Until they have, say in the PR that it has not been checked. Ask them only for the record counts and whether each account logged `OK`, never logins, labels, servers, balances, paths or the snapshot.

## Evidence for the PR

- **Any change to `src/`**: the `pytest` result. For a bug fix, also a test that fails without the fix, and the failure it gave.
- **`cli.py`, `config.py` or `secrets.py`**: also the log lines or the message a user would see, from a run above. No run here shows log set-up or redaction working end to end, so for those give the `tests/test_secrets.py` result and say so.
- **`snapshot.py`**: also the part of the decoded JSON that changed. If a model changed, follow "Regenerating the schema" in CONTRIBUTING.md, include the schema diff, and say whether older snapshots still read.
- **`sources/`, or the `MetaTrader5` version**: also the Windows check, or a plain statement that it has not been done.
- **Other dependencies or packaging**: the result of every command under "Running tests and hooks", and both runs above.
- **Docs or tests only**: the commands under "Running tests and hooks", and nothing else from here.
