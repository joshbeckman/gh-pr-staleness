# gh-pr-staleness

A [GitHub CLI extension](https://docs.github.com/en/github-cli/github-cli/creating-github-cli-extensions) that calculates the staleness (how many commits behind TARGET branch) of a pull request. This is very useful for determining which PRs are actionably mergeable, especially in highly active monorepo or merge-queue environments.

## Installation

Install this GitHub CLI extension using:

```bash
gh extension install joshbeckman/gh-pr-staleness
```

Or with the full URL:

```bash
gh extension install https://github.com/joshbeckman/gh-pr-staleness
```

## Prerequisites

- [GitHub CLI (`gh`)](https://cli.github.com/) must be installed and authenticated

## Usage

```bash
gh pr-staleness <github_pr_url_or_number>
# or, if you are on a branch that has a PR already, it will be inferred:
gh pr-staleness
```

By default, the output is the number of commits the PR is behind its base branch:

```bash
gh pr-staleness 123
# 17
```

### Time-based output

Pass `--time` to see how long the PR has been behind, measured from the first base-branch commit it's missing:

```bash
gh pr-staleness 123 --time
# 3d 04:12:09
```

For explicit control, use `--format`:

| Format | Example | Notes |
| --- | --- | --- |
| `count` | `17` | Default. |
| `human` | `3d 04:12:09` | Same as `--time`. |
| `machine` | `76:12:09` | Total hours, minutes, seconds. |
| `iso-8601` | `P3DT4H12M9S` | Standards-based duration. |

```bash
gh pr-staleness 123 --format machine
gh pr-staleness 123 --format iso-8601
```

`--time` and `--format` cannot be combined. If the PR is not behind its base branch, time output is zero in the requested format (e.g. `0d 00:00:00`, `PT0S`).

### Piping and scripting

Output is a single line on stdout, so it composes cleanly with other tools.

Sort open PRs by staleness, most stale first:

```bash
gh pr list --json number -q '.[].number' | while read -r n; do
  printf '%s\t#%s\n' "$(gh pr-staleness "$n")" "$n"
done | sort -rn
```

Gate a script on staleness:

```bash
if [ "$(gh pr-staleness 123)" -gt 10 ]; then
  echo "PR #123 is more than 10 commits behind; rebase before merging."
fi
```

## License

This project follows standard open source practices. Check the repository for specific license information.
