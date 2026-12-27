# Changelog

All notable changes to this project are documented here. This project follows [Semantic Versioning](https://semver.org/).

## [0.1.1] - 2026-12-27

### Fixed

- Objects that reach each other through `toJSON()`, such as ORM models, are reported as circular. Before, two or more of them made `safeStringify` run practically forever.
- Boxed values (`new Number(5)`, `new String("x")`, `new Boolean(false)`) and a `__proto__` key come out as in `JSON.stringify`. They used to become `{}` or `{"0":"x"}`, and the key was dropped.

## [0.1.0] - 2026-10-18

### Added

- `safeStringify()`: `JSON.stringify` that never throws. Handles circular references (with their path), BigInt, Map, Set, Error (`cause`, own properties, `AggregateError`), typed arrays, RegExp, invalid dates, throwing getters, throwing `toJSON()` and hostile Proxies.
- `toSafeJSON()` returns the plain JSON data instead of a string.
- Options: `space`, `sortKeys`, `maxDepth`, `maxStringLength`, `maxArrayLength`, `circular`, `bigint`, `errorStack`, `functions` and `replacer`.

[0.1.1]: https://github.com/acus9345/json-safe/releases/tag/v0.1.1
[0.1.0]: https://github.com/acus9345/json-safe/releases/tag/v0.1.0
