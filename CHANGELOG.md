# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add a brand guide and branding files in `.github/branding/` (logo, icons,
  favicon, and social preview), and show the logo at the top of `README.md`
- Add the `badges.yml` workflow and `.github/scripts/generate_badges.py` to render the
  README badges, including Super Linter and CodeQL, as SVG files on the `badges`
  branch
- feat(scripts): add non-interactive mode to certificate scripts [a8bda7f](https://github.com/homelab-alpha/openssl/commit/a8bda7f76b3271dbf4ebf163b787bb7b1b76cb58) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(scripts): add certificate status and renewal [95fb175](https://github.com/homelab-alpha/openssl/commit/95fb175e5e7b0f53ee90e8ca7547fb0822f23394) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(scripts): add certificate revoke script [db99377](https://github.com/homelab-alpha/openssl/commit/db99377a0c64a5beb640bcebae9d14e605906abb) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(scripts): rename ssl to tls, keep old names [7fb49bc](https://github.com/homelab-alpha/openssl/commit/7fb49bc07f27b2eb19e372aa153492962430461d) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(scripts): allow multiple IPs in server certs [0c2d90b](https://github.com/homelab-alpha/openssl/commit/0c2d90b17595148459f0eadbaeca71d515b59844) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(scripts): allow spaces after commas in --ip [715eabb](https://github.com/homelab-alpha/openssl/commit/715eabbea427af9bd2f435e160ff6b5726e0c372) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(scripts)!: harden the scripts after a code audit [f21e417](https://github.com/homelab-alpha/openssl/commit/f21e417386bd75035a3c28faf90550a55ecc8060) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(github): add accessibility checks [c2a3016](https://github.com/homelab-alpha/openssl/commit/c2a301621cc0e2ba17c26769579f7bfb97571bb6) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(scripts): support NO_COLOR [69cf6d1](https://github.com/homelab-alpha/openssl/commit/69cf6d11f6114362f46d2af74d6182340dd9116a) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(ci): add yearly copyright year update [05cf561](https://github.com/homelab-alpha/openssl/commit/05cf5617b0bec6a0be3213ac8085604ad9179b42) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(release): add hotfix, coldfix and breaking [3b72f03](https://github.com/homelab-alpha/openssl/commit/3b72f039094863094eb684338650f6796ccda3fe) by [@homelab-alpha](https://github.com/homelab-alpha)
- feat(release): post the announcement as a form [5264980](https://github.com/homelab-alpha/openssl/commit/526498008c0b365e8e3ff3009f71a015157254f5) by [@homelab-alpha](https://github.com/homelab-alpha)

### Changed

- Move the repository tooling (`lint.sh`, `generate_badges.py`, `setup_gpg.sh`,
  and `verify_signatures.sh`) from `scripts/` to `.github/scripts/`, the
  branding from `assets/branding/` to `.github/branding/`, and the code style
  guide from `docs/` to `.github/docs/`. `scripts/` keeps the certificate
  scripts
- Add a 20 px protective border to the logo SVGs and show the logo in
  `README.md` at a fixed height of 100 px
- Update the badges only after Lint Repository and CodeQL ran and passed for the
  same commit: remove the `push` trigger from `badges.yml` and add the
  `check-workflows` job
- Remove the `docs`, `assets`, and `scripts/generate_badges.py` entries from the
  removal list of `ssl_dotfiles_installer.sh` (version 2.7.0): those files now
  live in `.github`, which the installer removes as a whole
- Replace the `img.shields.io` badges in `README.md` with the self-hosted
  badges
- Explain in `.github/super_linter.env` when to enable PowerShell validation
- Explain in `codeql.yml` when to add a language
- Ignore `notes.md`, `super_linter.log`, and Python cache files in `.gitignore`
- Replace the deprecated `deny-licenses` option in `dependency_review.yml` with
  an `allow-licenses` list of permissive licenses and CC BY-NC-SA 4.0, so GPL
  and LGPL stay blocked
- Check development dependencies too in `dependency_review.yml`, by setting
  `fail-on-scopes` to `runtime, development`
- chore: adopt the shared template as the repository standard [3dbe881](https://github.com/homelab-alpha/openssl/commit/3dbe88126f82c7bec49b73010e9085164db4236d) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(deps): comment on the pull request only when the dependency review fails [884f2dd](https://github.com/homelab-alpha/openssl/commit/884f2dd12427f9082d19b20c2f1a13dba7d7031d) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: add CLAUDE.md with the project rules for Claude Code [e09b4de](https://github.com/homelab-alpha/openssl/commit/e09b4de6a8a7ca7bc09732913f91f397d9f98040) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(repo): adopt the current repository standard [3e36ac3](https://github.com/homelab-alpha/openssl/commit/3e36ac33176b0b6ef1d620ee05f23893da91914a) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(scripts): remove assets in the installer [eb3ee72](https://github.com/homelab-alpha/openssl/commit/eb3ee72960901931a41b02065301533e06301cf5) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(repo): sync the latest shared updates [210da04](https://github.com/homelab-alpha/openssl/commit/210da04f6d93539fdeb542b3870d4cd8a3bd69c0) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(scripts): trim the installer removal list [7eddbce](https://github.com/homelab-alpha/openssl/commit/7eddbce86344decbeeed0be953c93473b602b10d) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(workflows): replace deny-licenses with allow-licenses [4a252ba](https://github.com/homelab-alpha/openssl/commit/4a252babc50653697818e6042e783cd828506fa5) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(repo): sync with the shared standard [03c26da](https://github.com/homelab-alpha/openssl/commit/03c26da61df31d67b1f8a37a2da5e10eed271268) by [@homelab-alpha](https://github.com/homelab-alpha)
- ci(workflows): request a reviewer on bot PRs [571d21b](https://github.com/homelab-alpha/openssl/commit/571d21b5fc7cdcec4821dfabcc452ad42ddfe06c) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(github): sync Hugo and Dart Sass rules [f94ef14](https://github.com/homelab-alpha/openssl/commit/f94ef14e86b537542c7b65e49fab8e43603a5a27) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(github): sync runners, Renovate, and linters [8f598b2](https://github.com/homelab-alpha/openssl/commit/8f598b2952f5ae86a1910f39439adcc50d7ca319) by [@homelab-alpha](https://github.com/homelab-alpha)
- ci(workflows): run workflows for bots [038ae2d](https://github.com/homelab-alpha/openssl/commit/038ae2d0db2312a79920081f98fa44b56354234e) by [@homelab-alpha](https://github.com/homelab-alpha)
- ci(workflows): allow BlueOak-1.0.0 license [6a3a989](https://github.com/homelab-alpha/openssl/commit/6a3a989186f3b96567f8e29bf7db0a6778803446) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(labels): add dependency update labels [0f01004](https://github.com/homelab-alpha/openssl/commit/0f010040f2a4ee1e021323759d545843d61bfccf) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs(readme): reword the maintenance warning [3d65895](https://github.com/homelab-alpha/openssl/commit/3d658957f1bffd04c4dd101f4b1e7887f84cd4ff) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs(readme): remove the OpenSSL 4.x warning [84c0191](https://github.com/homelab-alpha/openssl/commit/84c01919f9ce0f91c9a7fc72a54b2945222023dd) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs(readme): use example.test in the examples [586c6fd](https://github.com/homelab-alpha/openssl/commit/586c6fddc03df17733423daea2784a4c2757f908) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs(readme): describe wildcard certificates [ceea135](https://github.com/homelab-alpha/openssl/commit/ceea1355b1c6657bd69098729bc2df10ad89bc89) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(renovate): remove default assignees [8d8f2d3](https://github.com/homelab-alpha/openssl/commit/8d8f2d32623daa6749ad1f26b7edaadb790d06ef) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(renovate): group and automerge updates [a5832a1](https://github.com/homelab-alpha/openssl/commit/a5832a1a77bf248cb6710d35416ca884cdafc720) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(sync): sync shared files [1bff12a](https://github.com/homelab-alpha/openssl/commit/1bff12ad22906db983c4cfd552e7187ec2e302c1) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: move and update AI contribution policy [8eb1077](https://github.com/homelab-alpha/openssl/commit/8eb1077af5bbfa4adaa164fec6f017251a3b1a77) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore: sync files with the shared standard [0aecbf0](https://github.com/homelab-alpha/openssl/commit/0aecbf0519b5e682b439bc7edc3601a06144b605) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(workflows): allow the PSF-2.0 license [5a8f7a5](https://github.com/homelab-alpha/openssl/commit/5a8f7a573ebf6c8c80977ffb147c7319ddcb0855) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(workflows): allow more MIT-like licenses [466079a](https://github.com/homelab-alpha/openssl/commit/466079a7503a0a8188a01b7b626b2a5b5580857b) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(renovate): group npm updates in one pr [89ec812](https://github.com/homelab-alpha/openssl/commit/89ec812088dedaf8689ae9e414bd2a5015318208) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(renovate): group docker compose images [7c5f577](https://github.com/homelab-alpha/openssl/commit/7c5f577509ef5dfc7bdac59692f70371a71785e5) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(labels): add renovate dependency labels [357f704](https://github.com/homelab-alpha/openssl/commit/357f704cc4f0bbea40a8b7199c9ae575b41f7d04) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: add conventional commits cheatsheet [acd1056](https://github.com/homelab-alpha/openssl/commit/acd1056ec173bc5a92ca75982f5dc1f1b2ccad05) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs(readme): add values to badge alt text [af8ab1b](https://github.com/homelab-alpha/openssl/commit/af8ab1b98d5856bfb0180095837131f9130bc1e5) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: add accessibility statement [3dc45a4](https://github.com/homelab-alpha/openssl/commit/3dc45a479793c8405d4b90f8769308d3b2133f07) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: link the accessibility statement [77f6f97](https://github.com/homelab-alpha/openssl/commit/77f6f9705f79577ada690d9f80d74e199fa1b2da) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: document NO_COLOR support [b045756](https://github.com/homelab-alpha/openssl/commit/b04575693ed0b35ca3fd8cfdbb4df884065106ac) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: update the accessibility statement [5cd80f7](https://github.com/homelab-alpha/openssl/commit/5cd80f7f46a17c1534b0c498cb2a35d5f7d92112) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(renovate): ignore bot and owner commits [15622a3](https://github.com/homelab-alpha/openssl/commit/15622a381f70288d1aa77721f3469fae11056883) by [@homelab-alpha](https://github.com/homelab-alpha)
- ci(release): tag version commit, fix mentions [f8840f7](https://github.com/homelab-alpha/openssl/commit/f8840f7474bdb91f015beca242bfc95f815bc3c5) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs(policy): fix timeout-minutes indentation [47d50e4](https://github.com/homelab-alpha/openssl/commit/47d50e41d1e1868235343cad3814ef5a35d3f11c) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: record the Kairos card checks [dd47392](https://github.com/homelab-alpha/openssl/commit/dd47392140af37c166d22967854b3d84c5659736) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: fix spelling and grammar [8445beb](https://github.com/homelab-alpha/openssl/commit/8445bebf26a78844394823f57ba9a50ac6690e3b) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: improve code comments [869259f](https://github.com/homelab-alpha/openssl/commit/869259f392aac247abef362e84b59504de73a12e) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore: sync code comments [a799ab5](https://github.com/homelab-alpha/openssl/commit/a799ab5080cdeeba87db9af9d91a198623d4fca7) by [@homelab-alpha](https://github.com/homelab-alpha)
- chore(workflow): sync release and changelog [57bdf76](https://github.com/homelab-alpha/openssl/commit/57bdf7616db428d28814cdabed53e2067524f1ac) by [@homelab-alpha](https://github.com/homelab-alpha)
- ci(workflows): run checks on dev branches [4b8d51e](https://github.com/homelab-alpha/openssl/commit/4b8d51eb1e4b1981f95d282c7e60a8edd3aad6ee) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: announce the ML-DSA version in the README [25d426f](https://github.com/homelab-alpha/openssl/commit/25d426fa1c04cbdc1b882b904bf90ee1ef732b52) by [@homelab-alpha](https://github.com/homelab-alpha)
- build(node): move dev tooling to Node.js 26 LTS [01307c5](https://github.com/homelab-alpha/openssl/commit/01307c5b98249fbfe409a62c47ba6daae6689e79) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: sync documentation with the code [f6fc15c](https://github.com/homelab-alpha/openssl/commit/f6fc15cfc96542c7dfff5f810cef01f263d77fc5) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs(policies): correct the workflow policy [462e1b9](https://github.com/homelab-alpha/openssl/commit/462e1b9fe39601bfe1e6925de3648bb7af51ccc1) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: correct outdated documentation [41e0cec](https://github.com/homelab-alpha/openssl/commit/41e0cecaeb7cf794975af85ab23da38c4bfa1d14) by [@homelab-alpha](https://github.com/homelab-alpha)
- docs: correct the remaining references [100ae6a](https://github.com/homelab-alpha/openssl/commit/100ae6af366151ce144cf7eeb0044b07864bc87a) by [@homelab-alpha](https://github.com/homelab-alpha)

### Deprecated

### Removed

### Fixed

- Fix the link to the documentation site in `README.md`, which pointed to
  `homelab-alpha.nl/docs/openssl/` instead of `homelab-alpha.nl/openssl/`
- Fix the GitHub link in `NOTICE`, which pointed to `github.com/openssl`
  instead of `github.com/homelab-alpha`
- Fix the table of contents link of `CONTRIBUTING.md` to its first heading
- fix(renovate): fix invalid automergeType and vulnerability rule [f041929](https://github.com/homelab-alpha/openssl/commit/f041929d7e6522c050f1a2b4f9faea787596ad40) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(labels): skip unchanged labels and retry failed writes [f86d8d3](https://github.com/homelab-alpha/openssl/commit/f86d8d348d59598e2983f485e73a20eda8064ee4) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(docs): fix the TOC link to the first heading [206df6c](https://github.com/homelab-alpha/openssl/commit/206df6cb0d53c9b3138aef02537e13b7abaf1be7) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(docs): fix the documentation site link [697c67b](https://github.com/homelab-alpha/openssl/commit/697c67b3f77396649ed80947fa003ff431a17a59) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(changelog): remove the date from Unreleased [6c75240](https://github.com/homelab-alpha/openssl/commit/6c7524002fd4bc24c0767ee0ceeef6f4dbbb13ad) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(scripts): restore pull_request_body.py logic [1c5d608](https://github.com/homelab-alpha/openssl/commit/1c5d6083e24bb87def267a93c3ba6ad0e0bcf357) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(changelog): remove the Unreleased link [98976b1](https://github.com/homelab-alpha/openssl/commit/98976b1c2c43a3b319c52edb67875fb40330fea3) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(openssl): align configs with OpenSSL 4.x [6bd5392](https://github.com/homelab-alpha/openssl/commit/6bd53925b28edd5019311a3cf3a89efee2e72a8c) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(examples): make the example hook executable [20b0f46](https://github.com/homelab-alpha/openssl/commit/20b0f46974bed9d80d38273aa8cbd2d2abd8bcd0) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(scripts): correct SAN for wildcard certs [b3bfbdf](https://github.com/homelab-alpha/openssl/commit/b3bfbdf852ce77cc8df87d4c45249f782057ceb5) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(workflow): do not draft Renovate PRs [b8fbe70](https://github.com/homelab-alpha/openssl/commit/b8fbe70de1674ddf9733461bcf1d75c90e6b8563) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(renovate): remove invalid security rule that disabled grouping [1c04e39](https://github.com/homelab-alpha/openssl/commit/1c04e398661779d0c1d10594da5c52afc46f3278) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(renovate): label all updates in a group [1e5639d](https://github.com/homelab-alpha/openssl/commit/1e5639d2f33082a5784ee6a20e19d1be7c2c1ac2) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(renovate): prevent broken npm lockfiles [abea865](https://github.com/homelab-alpha/openssl/commit/abea865786c42e96246358544aaffb34b6b98284) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(workflows): keep open pull requests open [f70b86f](https://github.com/homelab-alpha/openssl/commit/f70b86fa20a16c980c9e173b88a0149a93e09e02) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(workflows): repair workflows and docs [02a0937](https://github.com/homelab-alpha/openssl/commit/02a0937f722bfec712cb0925edd1163aa1349e4a) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(workflows): support pull requests from forks [f3ce3de](https://github.com/homelab-alpha/openssl/commit/f3ce3de67713db653a3161c0637885c6543402e0) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(scripts): show only the header with --help [aa529b9](https://github.com/homelab-alpha/openssl/commit/aa529b9a076d0cf16bb3273c0c0f9cc785a7ec12) by [@homelab-alpha](https://github.com/homelab-alpha)
- fix(deps): update js-yaml and Renovate config [7d1001b](https://github.com/homelab-alpha/openssl/commit/7d1001b99e382a10067da0c49c18f5879fb701a7) by [@homelab-alpha](https://github.com/homelab-alpha)

### Security

- Override the transitive dev dependencies `glob` (14.0.3) and `minimatch`
  (11.0.3) to fix Dependabot alerts, which textlint pulls in
