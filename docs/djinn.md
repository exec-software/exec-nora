# Package Nora with Djinn

The package contains the CMake entry points, platform definitions and project
generators, without installing them into the host.

Use Git, Python 3.9 or later and an x86-64 Linux host. From the project root,
fetch the [pinned Execute kit](https://github.com/exec-software/exec/tree/9b098a2906b07c1103a6d83a22af14e8c53c7604)
once into the user cache. For offline use, set `DJINN_KIT` to the absolute path
of a clean checkout at that revision and skip setup.

```sh
sh scripts/djinn.sh setup
sh scripts/djinn.sh inspect
sh scripts/djinn.sh check
sh scripts/djinn.sh package
```

The launcher verifies the kit before each action. Inspection and validation
scan the checkout. Packaging compares selected files with the Git index,
so stage intentional changes to those files first. Review the selection in
[`djinn.nora.nildata`](../djinn.nora.nildata). No application code runs during these steps.

Find the local archive at
`.execute/djinn-void/packages/nora-v1-rc.1.tar.gz`.
Its top directory is `nora-v1-rc.1/`. The command does not publish a release.

## Run project checks

Run these actions separately after provisioning the project dependencies.

- `sh scripts/djinn.sh test` runs `python3 -B scripts/test_audit_secrets.py`.

## Before distribution

Verify the generated build from a consuming workspace before installing a new
toolchain.

See the [packaging decision](adr/0001-djinn-source-package.md).
