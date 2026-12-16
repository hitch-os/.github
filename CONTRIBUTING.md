# Contributing to Hitch

Thanks for helping make Hitch better. You don't need to write code to help: testing a system on
your hardware, reporting a bug clearly or improving the wording on the website all count.

## Ways to help

- **Test a system.** Make a drive with Hitch, boot it on a PC you have, and tell us how it went
  in an issue (good or bad). Note the PC model and whether Secure Boot was on.
- **Report a bug.** Use the [bug report form](https://github.com/hitch-os/hitch/issues/new/choose).
  The Hitch version, your OS, the system you were installing and the drive type help most.
- **Ask for a system.** Use the "Request a system" form. Systems are only added when their
  project publishes official ISOs we can download and check.
- **Translate or reword.** Typos and clearer wording on the website or in the app are welcome as
  pull requests.

## Want to contribute code? Get in touch first

Before you start on a pull request, reach out with your idea. Tell us what you'd like to build or fix, and include a link to your portfolio or GitHub profile so we can get to know your work.

- Reach the lead, [Rakin Talukder](https://rakin-talukder.com), through his website, or
- Open an [Idea or feature request](https://github.com/hitch-os/hitch/issues/new/choose) and mention that you'd like to work on it.

This saves you from building something that overlaps with work in progress, and lets us point you to the right part of the code. Small fixes like typos don't need this step.

## Working on the code

Hitch is a Rust workspace. See the [README's developer section](https://github.com/hitch-os/hitch#for-developers)
for the layout.

```
cargo run -p hitch-gui -- --demo   # the app with made-up drives; touches nothing
cargo test
```

Before you open a pull request, run the same checks as CI:

```
cargo fmt --all
cargo clippy --all-targets -- -D warnings
cargo test --all
```

Keep pull requests small and focused, and say what you tested (and on which OS). Changes that
touch drive writing or the safety checks get an extra careful review: the system disk must never
become a target, and the helper must re-check every target itself.

## Maintainers

- [Rakin Talukder](https://rakin-talukder.com), lead

## Ground rules

- Hitch never hosts or modifies distribution images. Systems come from their projects' own servers
  or from the user's ISO.
- Don't copy code from projects with incompatible licenses into Hitch (it is Apache-2.0).
- Be kind. See the [Code of Conduct](CODE_OF_CONDUCT.md).

By contributing, you agree that your contribution is licensed under the Apache License 2.0.
