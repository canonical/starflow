# `setup-python-runner`

This action sets up runners for Python repositories. It checks out the repository, optionally sets up
[`pkgproxy`](https://gitlab.com/zygoon/pkgproxy) on Linux runners for `apt` and `snap` caching,
updates apt (or homebrew), installs LXD and `uv`, and otherwise prepares the runner.

The `pkgproxy` cache (when `use-caching: true`, the default) is saved automatically at the end of
the job by `setup-pkgproxy`. Only runs on the repository's default branch save a cache, so pull
requests and other refs restore the default branch's cache without consuming cache budget.

## Example usage

This is used within the `test-python` workflow. To use it on its own:

```yaml
name: "Install latest LXD"
on: push
jobs:
  job1:
    runs-on: ubuntu-latest
    steps:
      - name: Set up runner
        uses: canonical/starflow/setup-python-runner@main
        with:
          lxd-channel: latest/edge

      # ... job steps ...
```

## Inputs

### `use-lxd`

Whether to set up LXD on Linux runners. Defaults to `true`.

### `lxd-channel`

The snap channel from which to install LXD. Defaults to the current LTS channel.

### `python-version`

The version of Python to use with UV. If set, sets the `UV_PYTHON` environment variable
for the rest of the job.

### `use-caching`

Whether to set up `pkgproxy` caching on Linux runners. Defaults to `true`. The cache is saved at
the end of the job on the default branch only; pull requests and other refs only restore it.
