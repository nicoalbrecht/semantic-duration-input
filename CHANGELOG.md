# Changelog

## [0.3.4](https://github.com/nicoalbrecht/semantic-duration-input/compare/v0.3.3...v0.3.4) (2026-12-25)


### Features

* upgrade tailwind-variants to v4 ([#38](https://github.com/nicoalbrecht/semantic-duration-input/issues/38)) ([81f7e41](https://github.com/nicoalbrecht/semantic-duration-input/commit/81f7e419f9a3af56d1ae993fda01ed567f3c000d))

## [0.3.3](https://github.com/nicoalbrecht/semantic-duration-input/compare/v0.3.2...v0.3.3) (2026-09-29)


### Features

* built-in locales for zh, es, hi, fr, ar and pt ([#21](https://github.com/nicoalbrecht/semantic-duration-input/issues/21)) ([c02de44](https://github.com/nicoalbrecht/semantic-duration-input/commit/c02de4477e2a8efae1da5197819cf362ee934ba8))

## [0.3.2](https://github.com/nicoalbrecht/semantic-duration-input/compare/v0.3.1...v0.3.2) (2026-09-28)


### Features

* docs for AI coding agents (llms.txt, agent skill) ([#19](https://github.com/nicoalbrecht/semantic-duration-input/issues/19)) ([93fd364](https://github.com/nicoalbrecht/semantic-duration-input/commit/93fd364c7562afdc390d05cc36d5e9de679e8052))

## [0.3.1](https://github.com/nicoalbrecht/semantic-duration-input/compare/v0.3.0...v0.3.1) (2026-09-26)


### Features

* custom units ([#17](https://github.com/nicoalbrecht/semantic-duration-input/issues/17)) ([2042a30](https://github.com/nicoalbrecht/semantic-duration-input/commit/2042a303e64dcebe2b93de6cb457ae5f2badc20c))

## [0.3.0](https://github.com/nicoalbrecht/semantic-duration-input/compare/v0.2.2...v0.3.0) (2026-09-25)


### ⚠ BREAKING CHANGES

* formatDuration and toIso throw a RangeError for negative, NaN or infinite input; parseDuration rejects input over 256 characters; negative model values are treated as invalid; durationSchema throws a RangeError when min > max.

### Features

* stricter duration validation ([#15](https://github.com/nicoalbrecht/semantic-duration-input/issues/15)) ([fe7cb4b](https://github.com/nicoalbrecht/semantic-duration-input/commit/fe7cb4b71380ab8b6f6c1481614f1c248c33bec6))

## [0.2.2](https://github.com/nicoalbrecht/semantic-duration-input/compare/v0.2.1...v0.2.2) (2026-09-25)


### Fixes

* Fix formatting by adding newline at end of file ([#6](https://github.com/nicoalbrecht/semantic-duration-input/issues/6)) ([8927915](https://github.com/nicoalbrecht/semantic-duration-input/commit/89279154862e5f3a80ca73127ea08d1109d4f535))

## [0.2.1](https://github.com/nicoalbrecht/semantic-duration-input/compare/v0.2.0...v0.2.1) (2026-09-25)


### Features

* Add formatPreview prop for custom preview text ([#4](https://github.com/nicoalbrecht/semantic-duration-input/issues/4)) ([5e0023d](https://github.com/nicoalbrecht/semantic-duration-input/commit/5e0023dd30df977149301b8ab09cfc935c51625d))


### Fixes

* address code review findings ([#2](https://github.com/nicoalbrecht/semantic-duration-input/issues/2)) ([48e0f1a](https://github.com/nicoalbrecht/semantic-duration-input/commit/48e0f1a1a4caeba827c0ec71ae0d7764fb9dce03))

## 0.2.0 (2026-09-25)

### Breaking changes

See [Migrating to 0.2](https://nicoalbrecht.github.io/semantic-duration-input/migration/0.2) for details.

- The core works in seconds. `parseDuration` returns `seconds` next to `minutes`. `min`/`max` in `ParseOptions`, `formatDuration`'s input and `formatErrorMessage`'s bounds are in seconds.
- Locales are objects: `locales: [en, de]` instead of `['en', 'de']`, and `locale` replaces `displayLocale`. `customAliases` is gone: extend a locale with `defineLocale` instead. `LOCALE_ALIASES`, `ERROR_MESSAGES` and `UNIT_MINUTES` are replaced by the locale objects and `UNIT_SECONDS`.
- Errors are no longer shown while typing by default (`validateOn: 'eager'`). Use `validateOn: 'input'` for the old behaviour.
- `1h 30` is now 90 minutes instead of `missing_unit` (`implicitUnits`).
- `name` goes to a hidden input with the model value instead of the text input.
- Renderless slot: `minutes` is now `value`.

### Features

- `valueFormat`: store `'minutes'`, `'seconds'`, `'ms'`, `'iso'` or a custom conversion in `v-model`.
- `precision: 'second'` accepts and keeps seconds (`30s`, `1:02:03`).
- ISO 8601 input (`PT1H30M`, `P2W`) and `toIso` / `fromIso`.
- `validateOn`, `presets` (ARIA combobox), `preview` with a screen reader announcement, keyboard stepping (`step`, `snapToStep`), `clamp`, `defaultUnit`, and typo suggestions for unknown units.
- Native form support through a hidden input, and `validate()` / `revert()` / `stepBy()` on the component.
- `durationSchema()`, a Standard Schema for Valibot, ArkType, TanStack Form, VeeValidate and others.
- `semantic-duration-input/core` entry without Vue or Tailwind, and a Nuxt module at `semantic-duration-input/nuxt`.
- Theming through `--sdi-*` tokens with shadcn-vue and Nuxt UI fallbacks, `ui` classes per part, `size`, `variant` and `unstyled`.
- `as` with `invalidProps` presets for Vuetify, PrimeVue and Nuxt UI, and app-wide defaults through the plugin.

### Fixes

- `--sdi-*` tokens set on an ancestor (e.g. `:root`) now take effect. Previously only tokens set on the component itself did.
- With `required`, clearing the field now sets `v-model` to `null` (and still reports `empty`) instead of keeping the old value.
- The root element has the `group` class, so `group-data-invalid:` and similar variants work.
- The presets menu no longer reopens after picking an option with Enter.

### Docs

- Documentation site with live examples: https://nicoalbrecht.github.io/semantic-duration-input/
- TSDoc on the public API, shown in editor hovers.

## 0.1.0

- Initial version: a Vue 3 input that parses human-friendly durations into minutes.
