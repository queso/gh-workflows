# Auto-merge rules: gh-workflows

An automated merge check reads this file from the base branch of a pull request. The check runs in
shadow mode: it reports whether it would merge a pull request or hand it to a maintainer, and it
merges nothing.

**No pull request in this repo can pass. A maintainer reviews and merges every one.**

## Why

- This repo holds reusable workflows. The README tells other repos to call them at `@main`, so a
  merge to main changes the CI of those callers on their next run. There is no release or version
  step in between.
- The workflows run with the caller's token, which can write to pull requests, and `pr-review.yml`
  also receives the caller's LLM API key.
- Nothing tests a change. Both workflows start only on `workflow_call`, so no check runs on a pull
  request here.

## What has to exist before this changes

CI that runs on every pull request and tests the workflows, for example a workflow linter plus a
run of each workflow against a sample project. The check would then be listed in
`required_checks`. The merge check always denies `.github/**`, so workflow edits would still go to
a maintainer.

The values below refuse every pull request three ways: by size, by `allow_paths` and by
`deny_paths`. An empty `required_checks` list alone would refuse nothing.

```yaml
max_changed_lines: 0  # any change is over the limit
max_changed_files: 0  # any file is over the limit
required_checks: []  # no check runs on pull requests here
allow_paths: []  # nothing is allowed
deny_paths:
  - "**"  # everything needs a maintainer
deny_kinds:
  - new_or_bumped_dependency  # any package manifest or lockfile change
  - test_deleted_skipped_or_loosened  # deleted test, added skip or only, or fewer assertion lines
  - expected_value_edited  # a removed or edited assertion line in a test file
  - route_action_added_or_changed  # this repo has no routes, so the default pattern applies
  - missing_issue_reference  # the body must say Refs #n to an issue labelled agent
```
