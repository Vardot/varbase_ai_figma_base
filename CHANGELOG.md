# Changelog

All notable changes to the Varbase AI Figma Base recipe are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.10] - 2026-12-09
### Fixed
- Support Drupal Canvas 1.14: require `drupal/canvas` `^1.14` and install the Canvas AI Legacy submodule (`canvas_ai_legacy`) with its optional config, where the Canvas AI orchestrator agents the Figma agent modes are built on moved ([#3638926](https://git.drupalcode.org/project/varbase_ai_figma_base/-/work_items/3638926)).
### Changed
- Update the version badge to `1.0.10` in `README.md`.

## [1.0.9] - 2026-11-25
### Changed
- Use caret constraints and allow Drupal 11.4 and later and Drupal 12 in Varbase AI Figma Base recipe ([#3638922](https://git.drupalcode.org/project/varbase_ai_figma_base/-/work_items/3638922)).
- Update the version badge to `1.0.9` in `README.md`.

## [1.0.8] - 2026-11-23
### Fixed
- Run the functional tests with `@vardot/varbase-e2e` 2.0.8: require `@cucumber/pretty-formatter` `^1.0.1`, the line Cucumber 12 loads, instead of forcing `^3.3` through `resolutions`, add `@cucumber/cucumber` `^12.9.0`, and update `@vardot/varbase-e2e` to `^2.0.8`. The suite stopped with "@cucumber/pretty-formatter does not export a function/class" ([#3638920](https://git.drupalcode.org/project/varbase_ai_figma_base/-/work_items/3638920)).
### Changed
- Change the default PHP version to PHP 8.5 in the GitLab CI ([#3638919](https://www.drupal.org/i/3638919)).
- Update the version badge to `1.0.8` in `README.md`.

## [1.0.7] - 2026-11-14
### Changed
- Update Node.js to `>= 24.0` and Yarn to `4.18.1` in `package.json` and the GitLab CI ([#3635714](https://www.drupal.org/i/3635714)).
- Update the version badge to `1.0.7` in `README.md`.

## [1.0.6] - 2026-10-29
### Added
- A Claude Code agent and skill for applying and verifying the recipe ([#3633944](https://www.drupal.org/i/3633944)).

### Changed
- Move the documentation to docs.varbase.vardot.com ([#3633022](https://www.drupal.org/i/3633022)).
- Disable Drupal CMS telemetry in CI ([#3633852](https://www.drupal.org/i/3633852)).
- Update the version badge to `1.0.6` in `README.md`.

## [1.0.5] - 2026-10-24
### Added
- Add the Varbase logo as logo.png ([#3632508](https://www.drupal.org/i/3632508)).

## [1.0.4] - 2026-10-11
### Changed
- Remove the temporary CI-only `twig/twig:<3.30` pin. Drupal core 11.4.8, 11.3.18 and 10.6.18 fixed the Twig 3.30 render error, so CI builds on the current Twig again. See [#3629804](https://www.drupal.org/i/3629804).
- Set the recipe version to `1.0.4` and update the version badge in `README.md`.

## [1.0.3] - 2026-10-04
### Changed
- Use the machine name `drupal_varbase_figma_token`, with underscores, as the id of the Figma token key the recipe creates, instead of `drupal-varbase-figma-token`. The id is used for the key, the `key.key` config action and `ai_figma.settings` `figma_token_key`. See [#3628387](https://www.drupal.org/i/3628387).
- Set the recipe version to `1.0.3` and update the version badge in `README.md`.

### Known limitations
- This release only renames the key id. It does not remove the duplicate key described in [#3628387](https://www.drupal.org/i/3628387). Checked on a throwaway site: after a fresh apply the site still has two Figma token keys, an empty `figma` key that the `ai_figma` module creates when it is installed, and the recipe's `drupal_varbase_figma_token` key, which holds the token and is the key `ai_figma.settings` points at. Applying the recipe again does not add more keys.
- A key created by an earlier version is not reused or migrated. A site that applied 1.0.2 and applies 1.0.3 also keeps the old `drupal-varbase-figma-token` key, so it ends with three Figma token keys.
- The key still uses the plain-config key provider.
- Reusing the `figma` key instead of creating a second key is a separate follow-up change.

## [1.0.2] - 2026-09-26
### Changed
- Update `@vardot/varbase-e2e` to 2.0.7, and keep the functional testing suite green by building CI on Twig 3.29 until a Twig release compatible with Drupal core is out. See [#3625751](https://www.drupal.org/i/3625751).
- Set the recipe version to `1.0.2` and update the version badge in `README.md`.

## [1.0.1] - 2026-09-08
### Changed
- Take the access-denied step from the Varbase functional testing suite: drop the redundant local step definition now that the shared suite provides it. See [#3621381](https://www.drupal.org/i/3621381).
- Set the recipe version to `1.0.1` and update the version badge in `README.md`.

## [1.0.0] - 2026-09-06
### Fixed
- Functional testing: require `drupal/easy_breadcrumb:^2.0.10` in the CI site build. `drupal/trash` 3.0.33 added `TrashMenuLinkManager`, decorating `plugin.manager.menu.link`; easy_breadcrumb 2.0.9 type-hinted the concrete `MenuLinkManager` and `drush site:install` died with a `TypeError`. easy_breadcrumb 2.0.10 is the upstream fix, see [#3508330](https://www.drupal.org/i/3508330).

### Changed
- First stable release of the Varbase AI Figma Base recipe.
- Pin the `drupal/varbase_ai_context` dependency to the stable `~1.0.0` release.
- Pin the `drupal/ai_agent_modes` to `~1.0.0`, `drupal/ai_figma` to `~1.0.0`, `drupal/varbase_ai_figma` to `~1.0.0` dependencies for the release.
- Update the version badge to `1.0.0` in `README.md`.

## [1.0.0-rc2] - 2026-08-16
### Fixed
- Do not ship the `tests` directory in the packaged release. The packaged test fixture recipe under `tests/recipes` installs `ai_simple_provider_installer`, a `require-dev` only module, so the Drupal CMS installer reported a recipe validation error for it before any recipe was applied. See [#3617234](https://www.drupal.org/i/3617234).

### Changed
- Pin the `drupal/ai_agent_modes` to `~1.0.0`, `drupal/ai_figma` to `~1.0.0`, `drupal/varbase_ai_context` to `~1.0.0`, `drupal/varbase_ai_figma` to `~1.0.0` dependencies for the release.
- Update the version badge to `1.0.0-rc2` in `README.md`.

## [1.0.0-rc1] - 2026-08-15
### Changed
- Pin the `drupal/ai_agent_modes` to `~1.0.0`, `drupal/ai_figma` to `~1.0.0`, `drupal/varbase_ai_context` to `~1.0.0`, `drupal/varbase_ai_figma` to `~1.0.0` dependencies for the release.
- Update the version badge to `1.0.0-rc1` in `README.md`.

## [1.0.0-alpha2] - 2026-07-26
### Added
- Ask for the Figma access token and the default Figma file key at install (recipe input prompts), and apply the Drupal CMS AI and Varbase AI Context recipes first.

## [1.0.0-alpha1] - 2026-07-23
### Added
- Initial release of the Varbase AI Figma Base recipe: applies Varbase AI Base, installs `ai_figma` + `varbase_ai_figma` + Context Control Center (`ai_context`) + `ai_agent_modes`, wires the Canvas AI Orchestrator's tool list, and grants Figma/Canvas AI permissions to the Site Admin, Content Admin, and Content Editor roles instead of leaving them admin-only.

[Unreleased]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.10...1.0.x
[1.0.10]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.9...1.0.10
[1.0.9]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.8...1.0.9
[1.0.8]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.7...1.0.8
[1.0.7]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.6...1.0.7
[1.0.6]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.5...1.0.6
[1.0.5]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.4...1.0.5
[1.0.4]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.3...1.0.4
[1.0.3]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.2...1.0.3
[1.0.2]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.1...1.0.2
[1.0.1]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.0...1.0.1
[1.0.0]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.0-rc2...1.0.0
[1.0.0-rc2]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.0-rc1...1.0.0-rc2
[1.0.0-rc1]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.0-alpha2...1.0.0-rc1
[1.0.0-alpha2]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/compare/1.0.0-alpha1...1.0.0-alpha2
[1.0.0-alpha1]: https://git.drupalcode.org/project/varbase_ai_figma_base/-/tags/1.0.0-alpha1
