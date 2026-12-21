# Lupus V0.7.0

Репозиторий экспериментального Lisp-подобного языка и tree-walk-интерпретатора на Rust, изначально созданного для экспериментов с генерацией кода LLM. Текущий релиз — **V0.7.0**. Готовые сборки — в [Releases](https://github.com/KUARU-dotcom/Lupus/releases).

## V0.7.0 — инструменты качества

- Grammar-based генератор: 10 000/10 000 программ прошли с exit 0.
- 9 property-тестов, AST shrinking и differential fuzzing.
- Отдельные release-гейты; регрессионная проверка GC в release-профиле.
- Подробности: [CHANGELOG](./CHANGELOG.md), [Release Notes (RU + EN)](./RELEASE_NOTES.md), [описание для Discussion (RU + EN)](./DISCUSSION_BODY.md).

## Возможности языка

Интерпретатор включает модули и нативную stdlib, `Map`, структуры и шаблоны, JSON-диагностики, CLI-команды `run`/`test`/`check`/`ast`/`eval`, консервативный GC, TCP/UDP (`texas`), async (`amiya`), host API `kennel` и профили/лимиты выполнения. Подробности и осознанные отличия от спецификации — в [ERRATA](./docs/ERRATA.md).

## Быстрый старт

```bash
git clone https://github.com/KUARU-dotcom/Lupus.git
cd Lupus
cargo build --release
./target/release/lupus --version
./target/release/lupus examples/v05_demo.lupus
```

Требуется Rust stable (edition 2021). Готовые архивы Linux/Windows и контрольные суммы — на странице [v0.7.0](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0).

## Документация

- [Спецификация V1.0 — русский](./docs/specification-v1.0.md)
- [Specification V1.0 — English](./docs/specification-v1.0-english.md)
- [ERRATA — русский + английский](./docs/ERRATA.md)
- [Правила ветвления / Branching](./docs/BRANCHING.md)
- [Политика релизов / Release policy](./docs/RELEASE_POLICY.md)
- [Шпаргалка Lupus (English only)](./lupus_cheatsheet.txt)

---

# Lupus V0.7.0

An experimental Lisp-like language and Rust tree-walk interpreter, originally created for experiments in LLM code generation. The current release is **V0.7.0**. Prebuilt binaries are available in [Releases](https://github.com/KUARU-dotcom/Lupus/releases).

## V0.7.0 — quality tooling

- Grammar-based generator: all 10,000 generated programs exited successfully.
- 9 property tests, AST shrinking, and differential fuzzing.
- Dedicated release gates and a GC regression check in the release profile.
- Details: [CHANGELOG](./CHANGELOG.md), [Release Notes (RU + EN)](./RELEASE_NOTES.md), and [Discussion body (RU + EN)](./DISCUSSION_BODY.md).

## Language features

The interpreter includes modules and a native standard library, `Map`, structs and patterns, JSON diagnostics, `run`/`test`/`check`/`ast`/`eval` CLI commands, conservative GC, TCP/UDP (`texas`), async (`amiya`), the `kennel` host API, and runtime profiles/limits. See [ERRATA](./docs/ERRATA.md) for intentional differences from the specification.

## Quick start

```bash
git clone https://github.com/KUARU-dotcom/Lupus.git
cd Lupus
cargo build --release
./target/release/lupus --version
./target/release/lupus examples/v05_demo.lupus
```

Requires stable Rust (edition 2021). Linux/Windows archives and checksums are on the [v0.7.0 release page](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0).

## Documentation

- [Specification V1.0 — Russian](./docs/specification-v1.0.md)
- [Specification V1.0 — English](./docs/specification-v1.0-english.md)
- [ERRATA — Russian + English](./docs/ERRATA.md)
- [Branching](./docs/BRANCHING.md)
- [Release policy](./docs/RELEASE_POLICY.md)
- [Lupus cheatsheet (English only)](./lupus_cheatsheet.txt)
