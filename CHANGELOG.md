# Changelog

## [1.0.0](https://github.com/tobyrosen/dispatch-agent/compare/v0.1.0...v1.0.0) (2026-12-01)


### ⚠ BREAKING CHANGES

* the template's HTTP_MODELS/CLI_MODELS tables and DISPATCH_BASE_URL/DISPATCH_API_KEY setup are replaced by the config file.

### Features

* **mirror:** sync dispatch-agent from 2026-09-26 ([81e393f](https://github.com/tobyrosen/dispatch-agent/commit/81e393f4ef7e07a30fabf4787373a1eaf1532dda))
* **mirror:** sync dispatch-agent from 2026-10-10 ([991d9cb](https://github.com/tobyrosen/dispatch-agent/commit/991d9cb49bbfdef9e94c8eb62dfad9b620afba0e))
* ship the real dispatch tool in place of the template ([a2191bf](https://github.com/tobyrosen/dispatch-agent/commit/a2191bf9a15aa199fa976d47193d21ca1f7a5a9b))
* worker skills, channel-down behavior, nested auth-link race fix, disable Codex apps ([5089897](https://github.com/tobyrosen/dispatch-agent/commit/508989766da62605737b3365f8102e14b8dc85f6))


### Documentation

* add a strict output check, headless login, and preflight bypass to the quickstart ([e0dad8f](https://github.com/tobyrosen/dispatch-agent/commit/e0dad8f39582b3c6d78dca5de74b9ddffdfcaff7))
* align skill and public guides with current dispatch behavior ([ff92d42](https://github.com/tobyrosen/dispatch-agent/commit/ff92d42ff7dcabdec27cafb0b8de9f50c7023589))
* describe local extensions and compatibility options ([7c02b3b](https://github.com/tobyrosen/dispatch-agent/commit/7c02b3b94c12507c16908eecc449caeff64ade14))
* document isolated HOME, origin-only preflight, and shell risk ([51c70c9](https://github.com/tobyrosen/dispatch-agent/commit/51c70c968a265d3dbb5b8b40c1ae9463b19bc2e3))
* sign in only when not already signed in ([3b685d4](https://github.com/tobyrosen/dispatch-agent/commit/3b685d47dd3abcb1d15ebbf4b6067fbddd996630))

## 0.1.0 (2026-07-02)


### Features

* add Dispatch skill for routing scoped tasks to non-Claude models ([e87a9ba](https://github.com/tobyrosen/dispatch-agent/commit/e87a9ba6bc968f7409b5e72b07278fa5374f076e))

## Changelog

All notable changes to this project will be documented in this file.

This file is managed by release-please after the first Release PR.
