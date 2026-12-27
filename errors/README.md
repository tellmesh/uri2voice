# Error Catalog — tellmesh/uri2voice

Consumer error catalog required by `wellmanifest/logs` for the `uri2voice` Python library.

## Runtime Notes

| Scope | Behavior |
| --- | --- |
| `uri2voice/*` | Modules do not define custom exception classes or a structured error-code taxonomy. |
| `pyproject.toml` (`PYTHON-DIST-002`) | Entry point `uri2voice = uri2voice.cli:main` references a module that is not yet implemented. |
