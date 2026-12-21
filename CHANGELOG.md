# Changelog / История изменений

## 0.7.0

Релиз V0.7.0 — инфраструктурная итерация: ядро интерпретатора не менялось, добавлены инструменты качества и release-гейты.

### Тесты и CI
- Grammar-based генератор `src/generator.rs`: заявленная валидность 43.79% → 100%; проверено 10 000/10 000 exit 0.
- Property-based тесты `src/property.rs`: 9 свойств, 1000 прогонов.
- AST shrinking `src/shrinker.rs`: пример 500 строк → 1.
- Differential fuzzing: 182 всего, 165 сравнено, 159 identical, 6 expected, 0 unexpected, 17 skipped.
- Добавлен `release-gates`; GC-пауза проверяется в release-профиле с порогом 20 000 µs.
- Подробности: [Release Notes](./RELEASE_NOTES.md), [ERRATA §18](./docs/ERRATA.md#18-v07-проверка-паузы-gc-в-release-профиле).

### Checks
- `cargo test --locked --no-fail-fast`: 321 passed / 0 failed (debug и release).
- clippy и fmt чистые; `validate_tasks.py`: 100/100.
- CI run `40913572803`: `gate`, `release-gates`, `windows-build` — success.

### Checks (English)
- `cargo test --locked --no-fail-fast`: 321 passed / 0 failed (debug and release).
- clippy and fmt clean; `validate_tasks.py`: 100/100.
- CI run `40913572803`: `gate`, `release-gates`, and `windows-build` succeeded.

## 0.6.0

Релиз V0.6 добавил новую семантику логики и типов, консервативный GC, сеть, асинхронность и host API для встраивания.

### Новое
- `and`/`or` возвращают значения; `()` — пустой список; единая политика ошибок типов; `defstruct` проверяет известные типы полей.
- GC mark-and-sweep, `(gc-collect)`, `LUPUS_GC_THRESHOLD`.
- `texas` TCP/UDP и `lappland` для инъекции отказов/задержек.
- `amiya` tasks/channels; `kennel` host API, профили `pure`/`core`/`full`, fuel и `lupus eval --import`.
- Breaking changes и детали: [ERRATA §13–17](./docs/ERRATA.md).

### New (English)
- `and`/`or` return operand values; `()` is an empty list; builtin type errors are consistent; `defstruct` validates known field types.
- Conservative mark-and-sweep GC, `(gc-collect)`, and `LUPUS_GC_THRESHOLD`.
- `texas` TCP/UDP and `lappland` fault/delay injection.
- `amiya` tasks/channels; `kennel` host API, `pure`/`core`/`full` profiles, fuel limits, and `lupus eval --import`.
- See [ERRATA §§13–17](./docs/ERRATA.md) for details and breaking changes.

## 0.5.3

Закрыта утечка памяти в кэше модулей; builtins стали значениями первого класса, добавлены `list-filter`/`list-fold`, runtime-ошибки получили source location, добавлена cargo-fuzz инфраструктура. Подробнее: [Release Notes v0.5.3](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.5.3).

### 0.5.3 (English)
Fixed a module-cache memory leak; builtins became first-class values; added `list-filter`/`list-fold`, source locations for runtime errors, and cargo-fuzz infrastructure. See the [v0.5.3 release](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.5.3).

## 0.5.2

Исправлены combining marks в Unicode-идентификаторах, CLI usage exit codes, однодефисные флаги и буквенный хвост числа. См. [ERRATA §12](./docs/ERRATA.md).

### 0.5.2 (English)
Fixed combining marks in Unicode identifiers, CLI usage exit codes, single-dash flags, and numeric tokens followed by letters. See [ERRATA §12](./docs/ERRATA.md).

## 0.5.1

Исправлены пустые тестовые наборы, обход симлинков, BOM, колонки Unicode, escape-последовательности и CLI ошибки; документирована семантика захвата циклов.

### 0.5.1 (English)
Fixed empty test suites, symlink traversal, BOM handling, Unicode columns, escape sequences, and CLI errors; documented loop closure capture semantics.

## 0.5.0

Добавлены модули, нативные пакеты `senko`/`kaltsit`/`w`, `Map`, generic structs, JSON diagnostics, CLI подкоманды и LiF phase 2.

### 0.5.0 (English)
Added modules, native `senko`/`kaltsit`/`w` packages, `Map`, generic structs, JSON diagnostics, CLI subcommands, and LiF phase 2.
