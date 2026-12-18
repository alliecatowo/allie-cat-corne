# Contributing to allie-cat-corne

Thanks for your interest in allie-cat-corne! Contributions of all sizes are welcome.

## Before you start

- **Open an issue first** for anything bigger than a small fix, so we can agree on the approach before you put in the work.
- **Keep pull requests small and focused.** One change per PR is much easier to review.
- **Use [Conventional Commits](https://www.conventionalcommits.org/)** for commit messages and PR titles, e.g. `fix: handle empty input` or `feat: add export command`.
- **Be kind.** This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- **Security issues:** please don't open a public issue. See [SECURITY.md](SECURITY.md).

This is a personal [ZMK](https://zmk.dev) user config for one specific Corne build, so changes are mostly made by the owner. Bug reports, questions and small fixes are still welcome.

## Development

There is no local build script: firmware is built by GitHub Actions using ZMK's reusable `build-user-config` workflow (ZMK v0.3).

- `build.yaml` lists the build targets (`corne_left_studio`, `corne_right`, `corne_right_debug`, `settings_reset`).
- `config/` holds the keymap, `config/west.yml` pins ZMK and the Azoteq touchpad driver, and `boards/` holds the shield definitions.
- Every push and pull request runs `.github/workflows/build.yml`, which builds every target; download the UF2s from the run's artifacts to test.
- Pushing a `v*` tag (or running the `Release firmware` workflow) attaches the UF2s to a GitHub release.

To build locally instead, follow ZMK's [local toolchain setup](https://zmk.dev/docs/development/local-toolchain/setup). See the README for flashing (including the DFU-serial path) and remember to power-cycle both halves after flashing. If you bump the touchpad driver pin in `config/west.yml`, re-test the touchpad on real hardware.

## License

By contributing, you agree that your contributions will be licensed under the MIT License, the same licence as the project (see [LICENSE](LICENSE)).
