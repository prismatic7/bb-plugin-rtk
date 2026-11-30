# Shell output without the noise

A build log, a test run or a wide git diff can spend thousands of tokens saying very little. RTK rewrites a command through the `rtk` CLI proxy first, and returns only the part that matters — typically 60 to 90 per cent fewer tokens on verbose output.

A port of upstream `rtk-hermes`, keeping its rewrite policy at v1.2.3.

## Tool

`rtk_shell(command)` — runs a shell command through RTK. `rtk_shell('git diff')` rewrites the command and returns the filtered output.

Use it for verbose commands: builds, test runs, git diffs, cargo output, package installs. For unfiltered output — reading a file, listing a directory — use the terminal tool instead.

## When a rewrite is refused

The policy is deliberately conservative. `rtk rewrite` exiting 0 or 3 with a printed command different from the original is a rewrite. Exit 1 (no equivalent), exit 2 (denied), an unknown code, a timeout, or a missing binary all run the original command unchanged — the agent gets its output, not an error.

## Requirements

The `rtk` binary, with its absolute path in settings (`rtkPath`, default `/opt/homebrew/bin/rtk`). Check it with `which rtk`.
