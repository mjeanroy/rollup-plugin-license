# Changelog

## 3.8.0 (2026-12-19)

- Support Rollup 5.
- Dependency upgrades.

## 3.7.2 (2026-11-09)

- Fix the TypeScript typings when `moduleResolution` is `node16` or `nodenext`.
- Dependency upgrades.

## 3.7.1 (2026-04-09)

- Fix a crash (`pkg.licenses.map is not a function`) when a package declares its `licenses` field as a string ([#2108](https://github.com/mjeanroy/rollup-plugin-license/pull/2108)).
- Dependency upgrades.

## 3.7.0 (2026-02-15)

- Fix the TypeScript return type of the `thirdParty.output.template` function: it now returns `string` ([#2069](https://github.com/mjeanroy/rollup-plugin-license/pull/2069)).
- The default third-party output now labels the license text `License Text:` instead of `License Copyright:` ([#1938](https://github.com/mjeanroy/rollup-plugin-license/pull/1938)).
- Runtime dependencies now use caret ranges (`^`) instead of tilde ranges (`~`).
- Dependency upgrades.

## 3.6.0 (2025-02-18)

- Use a semver range for the `fdir` dependency instead of a pinned version ([#1895](https://github.com/mjeanroy/rollup-plugin-license/pull/1895)).
- Dependency upgrades.

## 3.5.3 (2024-09-23)

- Fix the lookup of license and notice files, which could miss a file when several file names were searched in the same directory.

## 3.5.2 (2024-07-04)

- Fix a regression introduced in 3.5.0: license files with a suffix (such as `LICENSE-MIT`) were no longer found.

## 3.5.1 (2024-06-23)

- Fix the lookup of license and notice files in packages installed through symlinks (pnpm, workspaces, linked packages).

## 3.5.0 (2024-06-22)

- The project's own package (`thirdParty.includeSelf`) is now included in the output even when it is private, without having to set `thirdParty.includePrivate`.
- Replace the `glob` dependency with `fdir`, and drop the `mkdirp` dependency ([#1742](https://github.com/mjeanroy/rollup-plugin-license/pull/1742), [#1743](https://github.com/mjeanroy/rollup-plugin-license/pull/1743)).
- Dependency upgrades.

## 3.4.1 (2024-06-21)

- The project's own package (`thirdParty.includeSelf`) is now included in the output even when it is private, without having to set `thirdParty.includePrivate` (see [comment](https://github.com/mjeanroy/rollup-plugin-license/issues/1685#issuecomment-2110103508)).

## 3.4.0 (2024-04-18)

- Add the `thirdParty.includeSelf` option, to include the project's own package in the third-party output ([#1685](https://github.com/mjeanroy/rollup-plugin-license/issues/1685)).
- Dependency upgrades.

## 3.3.1 (2024-03-10)

- Fix the option validation, which rejected the `thirdParty.multipleVersions` option ([#1682](https://github.com/mjeanroy/rollup-plugin-license/issues/1682)).

## 3.3.0 (2024-03-10)

- Read `NOTICE` files and include them in the third-party output (`noticeText`) ([#1683](https://github.com/mjeanroy/rollup-plugin-license/issues/1683)).
- Dependency upgrades.

## 3.2.0 (2023-10-15)

- Support Rollup 4 ([#1594](https://github.com/mjeanroy/rollup-plugin-license/pull/1594)).
- Dependency upgrades.

## 3.1.0 (2023-09-03)

- Add the `thirdParty.multipleVersions` option, to list each version of a dependency bundled more than once ([#1528](https://github.com/mjeanroy/rollup-plugin-license/pull/1528)).
- Dependency upgrades.

## 3.0.1 (2022-10-31)

- Skip virtual modules (ids starting with `virtual:`) when scanning dependencies.
- Fix the dependency scan when a module id is a relative path.

## 3.0.0 (2022-10-26)

- Support Rollup 3.
- **Breaking:** require Node.js >= 14.

## 2.9.1 (2022-10-31)

Same fixes as 3.0.1, for Rollup 1 and 2:

- Skip virtual modules (ids starting with `virtual:`) when scanning dependencies.
- Fix the dependency scan when a module id is a relative path.

## 2.9.0 (2022-10-26)

- Dependency upgrades.

## 2.8.2 (2022-10-16)

- Fix the license lookup when a package contains both a `LICENSE` file and a `license/` directory: only files are read now ([#1231](https://github.com/mjeanroy/rollup-plugin-license/pull/1231)).
- Dependency upgrades.

## 2.8.1 (2022-06-12)

- A `package.json` without a `version` is no longer treated as a package's manifest when walking up the directory tree ([#1146](https://github.com/mjeanroy/rollup-plugin-license/pull/1146)).

## 2.8.0 (2022-05-28)

- Add the `none` value to the `comment.style` typings ([#1124](https://github.com/mjeanroy/rollup-plugin-license/pull/1124)).
- Relax the version ranges of runtime dependencies ([#1128](https://github.com/mjeanroy/rollup-plugin-license/issues/1128)).
- Dependency upgrades.

## 2.7.0 (2022-04-12)

- Dependency upgrades ([#1077](https://github.com/mjeanroy/rollup-plugin-license/issues/1077)).

## 2.6.1 (2021-12-30)

- Fix an infinite loop when scanning a module whose id is a path starting with a slash ([#988](https://github.com/mjeanroy/rollup-plugin-license/pull/988)).
- Dependency upgrades.

## 2.6.0 (2021-10-06)

- Find `LICENCE` files as well as `LICENSE` files, and fix the case-insensitive search on Windows ([#931](https://github.com/mjeanroy/rollup-plugin-license/pull/931)).
- Dependency upgrades.

## 2.5.0 (2021-06-06)

- Look for dependencies' license files case-insensitively ([#824](https://github.com/mjeanroy/rollup-plugin-license/pull/824)).

## 2.4.0 (2021-05-31)

- Ship TypeScript typings ([#741](https://github.com/mjeanroy/rollup-plugin-license/pull/741)).
- Dependency upgrades.

## 2.3.0 (2021-03-05)

- Dependency upgrades.

## 2.2.0 (2020-08-07)

- Dependency upgrades.

## 2.1.0 (2020-05-22)

- Ignore `package.json` files that have an invalid package name when looking for a module's package.

## 2.0.1 (2020-05-15)

- Ignore `package.json` files that only set the module type (such as `{"type": "module"}`) when looking for a module's package.

## 2.0.0 (2020-04-05)

- Support Rollup 2.
- **Breaking:** require Node.js >= 10.
- Dependency upgrades.

## 1.1.0 (2020-05-22)

Same fix as 2.1.0, for Rollup 1:

- Ignore `package.json` files that have an invalid package name when looking for a module's package.

## 1.0.1 (2020-05-15)

Same fix as 2.0.1, for Rollup 1:

- Ignore `package.json` files that only set the module type (such as `{"type": "module"}`) when looking for a module's package.

## 1.0.0 (2020-04-05)

- **Breaking:** drop support for Rollup < 1.0.0.
- **Breaking:** remove deprecated options.
- Require Node.js >= 6.

## 0.14.0 (2020-04-05)

- Update the Rollup peer dependency.
- The package is now published as a single bundled file.
- Dependency upgrades.

## 0.13.0 (2019-12-01)

- Add license checks: the `thirdParty.allow` option warns or fails when a dependency's license does not match an SPDX expression ([#381](https://github.com/mjeanroy/rollup-plugin-license/issues/381)).
- `thirdParty.allow` can be an SPDX expression, a validator function, or an object (`test` + `failOnUnlicensed` / `failOnViolation`).
- `thirdParty.output` can be an array, to write several outputs.
- Dependency upgrades.

## 0.12.1 (2019-08-18)

- Restore compatibility with Node.js 6.

## 0.12.0 (2019-08-12)

- The third-party output can be customized with a template (string or function) ([#379](https://github.com/mjeanroy/rollup-plugin-license/issues/379)).
- `thirdParty` and `thirdParty.output` can be callback functions that receive the list of dependencies.
- Include each dependency's license text (`licenseText`) in the scan result.
- Improve option validation and warnings.
- Deprecate the `thirdParty.encoding` option.
- Fix the creation of the output directory, which is now done synchronously.

## 0.11.0 (2019-08-07)

- **Breaking:** fail if the banner file does not exist.
- Deprecate `banner.file` / `banner.encoding`, use `banner.content.file` / `banner.content.encoding` instead ([#428](https://github.com/mjeanroy/rollup-plugin-license/issues/428)).
- Allow the comment style to be set with an inline string banner ([#308](https://github.com/mjeanroy/rollup-plugin-license/issues/308), [#428](https://github.com/mjeanroy/rollup-plugin-license/issues/428)).

## 0.10.0 (2019-08-01)

- Add the `banner.commentStyle` option ([#308](https://github.com/mjeanroy/rollup-plugin-license/issues/308)).
- Do not include tree-shaken modules in the dependencies ([#380](https://github.com/mjeanroy/rollup-plugin-license/issues/380)).
- Dependency upgrades.

## 0.9.0 (2019-06-04)

- Support module ids starting with a `NULL` character (`\0`), used by other plugins ([#374](https://github.com/mjeanroy/rollup-plugin-license/pull/374)).
- Dependency upgrades.

## 0.8.1 (2019-01-17)

- Declare Rollup as a peer dependency ([#290](https://github.com/mjeanroy/rollup-plugin-license/pull/290)).

## 0.8.0 (2019-01-14)

- Support Rollup 1.
- Deprecate the `sourceMap` option, use `sourcemap` instead (consistent with Rollup).
- Dependency upgrades.

## 0.7.0 (2018-07-04)

- Add the `banner.data` option, to pass custom data to the banner template.
- Add the `cwd` option, to set the working directory.
- Dependency upgrades.

## 0.6.0 (2018-03-06)

- Dependency upgrades.

## 0.5.0 (2017-08-21)

- Sourcemaps are now generated by default, for compatibility with other Rollup plugins.
- Support the `sourcemap` option of Rollup >= 0.48.0.
- Fix: the plugin's own `sourcemap` option takes precedence over Rollup's global option.
- Dependency upgrades.

## 0.4.0 (2017-05-10)

- Dependency upgrades.

## 0.3.0 (2017-03-02)

- The banner can be a simple string.
- Add an `encoding` option for the banner file and the third-party output file.

## 0.2.0 (2016-12-03)

- Do not generate a sourcemap when it is not needed.

## 0.1.2 (2016-11-28)

- Add missing fields to `package.json`.

## 0.1.1 (2016-11-28)

- Create the output directory if it does not exist.

## 0.1.0 (2016-11-25)

- First release: prepend a license banner to the bundle (rendered as a template, defaults to the `LICENSE` file) and write the licenses of third-party dependencies to a file.
