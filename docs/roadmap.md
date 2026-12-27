# Nora package qualification

The first source candidate is `v1-rc.1`.

- Reproduce the [Djinn package](djinn.md) in two clean checkouts at the same revision and compare SHA-256 digests.
- Verify that the archive contains the CMake entry points, platform definitions and project generators, without installing them into the host.
- Verify the generated build from a consuming workspace before installing a new toolchain.

Advance the package version only after recording the results in the release review.
