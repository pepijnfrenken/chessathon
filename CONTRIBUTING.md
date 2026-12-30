# Contributing

This repository is the record of a from-scratch chess engine built for the AI
Chessathon 2026. It contains the submission code, the experiment logs, gate
results, and the research notes that produced it.

## What will not be merged

This is a finished competition entry and an archival record. Pull requests
that replace the engine with third-party engine code, pretrained models, or
opening books are out of scope. Changes that rewrite historical logs, results,
or audit evidence are also out of scope unless they correct a factual error
with evidence.

## Reporting a bug

Open an issue with the smallest reproducible case available. Include:

- the exact command or `get_move(fen, time_left_ms)` call
- the FEN and clock value, or the command line and input
- the full traceback or incorrect output
- the repository revision you tested

Reports without a reproducible case may be closed.

## Pull requests

Run the relevant checks before opening a pull request. At minimum, the tests
and gates covering the changed files must pass, and the submission interface
must still return a legal UCI move. Include the commands you ran and their
results in the pull request description.

Keep changes focused and explain the reason for each change. Do not include
generated binaries, cache files, or data without provenance.

## License

By contributing, you agree that your contribution is licensed under the
MIT + No Capture License (MITNC-1.1), inbound = outbound. See
[LICENSE](./LICENSE) for the full terms.
