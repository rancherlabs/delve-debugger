# Changelog

## 1.0.0 (2026-12-02)


### 🐛 Bug Fixes

* **e2e:** wait for node readiness before image import and kubectl apply ([96904b7](https://github.com/rancherlabs/delve-debugger/commit/96904b71b44e4f8303561dce9eee710393a981da))
* groupadd fails when useradd already created the group ([03d88fa](https://github.com/rancherlabs/delve-debugger/commit/03d88faa1d2295f0e5a7134b00394ce2b79363ea))
* set ptrace_scope=0 on GHA runners for Delve to attach ([576e320](https://github.com/rancherlabs/delve-debugger/commit/576e320aa03db21305d39263e52372c4d05d6a26))
* wait for cluster node readiness before image import and kubectl apply ([a99ed64](https://github.com/rancherlabs/delve-debugger/commit/a99ed645e6c60ed288bc5545617994fe38978f85))


### 🧰 Maintenance

* add CONTRIBUTING.md and GitHub issue/PR templates ([4f9e4ce](https://github.com/rancherlabs/delve-debugger/commit/4f9e4ce65908997870d7df6fcf73c08fe7d6b2ac))
* add CONTRIBUTING.md and GitHub issue/PR templates ([f32cb2f](https://github.com/rancherlabs/delve-debugger/commit/f32cb2f93fd240270e9f4163576c6018c109bc0d))
* add release-please release notes automation ([#52](https://github.com/rancherlabs/delve-debugger/issues/52)) ([58d7107](https://github.com/rancherlabs/delve-debugger/commit/58d7107052393538a5574aa88e0b30e4ffe43bc5))
* add zizmor workflow scanning GitHub Actions files ([6801e8b](https://github.com/rancherlabs/delve-debugger/commit/6801e8b728849ea42632b6ed567aa70c5d871532))
* add zizmor workflow scanning GitHub Actions files ([d68e07a](https://github.com/rancherlabs/delve-debugger/commit/d68e07a661f680add59e9a74170b2e2bfa938e9d))
* **config:** migrate config .github/renovate.json ([7084927](https://github.com/rancherlabs/delve-debugger/commit/70849279ec4d743ed4b6eca944db38b3a9aa9fb7))
* **config:** migrate config .github/renovate.json ([7d69c7d](https://github.com/rancherlabs/delve-debugger/commit/7d69c7d5fc2aabaeea243ac93978c95a8da4df80))
* **config:** migrate Renovate config ([1d52896](https://github.com/rancherlabs/delve-debugger/commit/1d52896b98b7cca022468113c48333bbc316cc23))
* **config:** migrate Renovate config ([644771a](https://github.com/rancherlabs/delve-debugger/commit/644771aa2a8325f8d0eab8db2cabb45fda3b2014))
* **deps:** pin dependencies ([fb59d48](https://github.com/rancherlabs/delve-debugger/commit/fb59d48c6c7f96119a71e1c68849f80cd16a17fd))
* **deps:** pin dependencies ([2912cba](https://github.com/rancherlabs/delve-debugger/commit/2912cbaddc0527638ef72ecc4123e8fba37476e0))
* **deps:** sync renovate config with rancher/renovate-config template ([a97c5db](https://github.com/rancherlabs/delve-debugger/commit/a97c5db710468570334ceae75663582d2d41cd29))
* **deps:** sync renovate config with rancher/renovate-config template ([68d16d4](https://github.com/rancherlabs/delve-debugger/commit/68d16d4a7c27ebf0126e20593f6b72c0da2ac5cc))
* **deps:** update dependency go-delve/delve to v1.26.1 ([e958b6a](https://github.com/rancherlabs/delve-debugger/commit/e958b6a2324b9fe36eb1eb339f6d0b4ea33cfcdc))
* **deps:** update dependency go-delve/delve to v1.26.1 ([a6e2cac](https://github.com/rancherlabs/delve-debugger/commit/a6e2cac7ba10bd5dd2e04e920885e0645ce2fd80))
* **deps:** update dependency go-delve/delve to v1.27.2 ([#48](https://github.com/rancherlabs/delve-debugger/issues/48)) ([e9b6ef2](https://github.com/rancherlabs/delve-debugger/commit/e9b6ef20f0382673c4bc8ef543840d8515446dc0))
* **deps:** update docker/login-action digest to 4907a6d ([686319b](https://github.com/rancherlabs/delve-debugger/commit/686319b21b69e034c81e81ecf1971fcf5f424658))
* **deps:** update github-actions ([de2fad9](https://github.com/rancherlabs/delve-debugger/commit/de2fad9aa85b76c0f03a0b190882db56693ff41b))
* **deps:** update github-actions (major) ([92be874](https://github.com/rancherlabs/delve-debugger/commit/92be874e8f62a8ea29f439a280695bdb1c5690e3))
* **deps:** update golang-sle docker tag to v1.25 ([a55c079](https://github.com/rancherlabs/delve-debugger/commit/a55c079651a0266ac0a8e9465baaa86f6bb04afe))
* **deps:** update golang-sle docker tag to v1.25 ([23e7088](https://github.com/rancherlabs/delve-debugger/commit/23e7088c3cc0ef0ca6ffefac554f8e359db6bff3))
* **deps:** update rancher/renovate-config action rancher/renovate-config ([#54](https://github.com/rancherlabs/delve-debugger/issues/54)) ([6439e9f](https://github.com/rancherlabs/delve-debugger/commit/6439e9f5423360eebc02458432fad009520cc562))
* downgrade delve to v1.27.1 to rehearse the renovate automerge path ([7cc8d99](https://github.com/rancherlabs/delve-debugger/commit/7cc8d99345c7a0b5dd9a69acb7a31e236a5e5da2))
* downgrade delve to v1.27.1 to rehearse the renovate automerge path ([d58c44f](https://github.com/rancherlabs/delve-debugger/commit/d58c44ff55a1340d3f494fd31011f156a46791df))
* **e2e-k3d:** import images with --mode direct ([8c7fd73](https://github.com/rancherlabs/delve-debugger/commit/8c7fd73bc762b294871b24c1f9822bd73558c560))
* enforce conventional commits with commitlint on pull requests ([1ecfa7e](https://github.com/rancherlabs/delve-debugger/commit/1ecfa7e346702feac90f726523c85294d5653b96))
* enforce conventional commits with commitlint on pull requests ([3b5fa93](https://github.com/rancherlabs/delve-debugger/commit/3b5fa93e64a5cd4eee55ed6dd02c56d04b6694fa))
* remove --rm so crash logs are available on failure ([4b05216](https://github.com/rancherlabs/delve-debugger/commit/4b052165a89e995686b55c1546309d187c07ffa5))
* update GHA pin comments to full semver for minor/patch tracking ([607cafb](https://github.com/rancherlabs/delve-debugger/commit/607cafb9a5479b84f37a8398a33f5840cdd05c17))
* update GHA pin comments to full semver for minor/patch tracking ([5b71632](https://github.com/rancherlabs/delve-debugger/commit/5b71632828434abf644aa55e8ad57b953ca05460))
