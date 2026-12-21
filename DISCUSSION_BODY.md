# Lupus V0.7.0 — инструментарий качества

Релиз: [v0.7.0](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0)

## Что это

Lupus — экспериментальный Lisp-подобный язык и tree-walk интерпретатор на Rust, изначально ориентированный на генерацию кода языковыми моделями. V0.7.0 — инфраструктурный релиз: ядро интерпретатора не менялось, добавлены инструменты проверки качества и release-гейты.

## Изменения

- Grammar-based генератор (`src/generator.rs`): 10 000/10 000 сгенерированных программ проходят с exit 0; заявленный рост валидности 43.79% → 100%.
- Property-тесты (`src/property.rs`): 9 свойств, 1000 прогонов.
- AST shrinking (`src/shrinker.rs`): подтверждённый пример 500 строк → 1.
- Differential fuzzing (`src/differential.rs`): 182 случая, 165 сравнено, 159 идентичных, 6 ожидаемых различий, 0 неожиданных, 17 пропущено.
- Добавлены release-гейты; GC pause regression threshold — 20 000 µs в release-тесте.

## Проверки

В релизном описании зафиксировано: 321 тест, clippy и fmt чистые, `validate_tasks.py` 100/100; CI run `40913572803` — success. См. [Release Notes](./RELEASE_NOTES.md) и [CHANGELOG](./CHANGELOG.md).

## Установка

```bash
git clone https://github.com/KUARU-dotcom/Lupus.git
cd Lupus
cargo build --release
./target/release/lupus --version
```

Готовые архивы и SHA256 опубликованы в [релизе v0.7.0](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0).

## Документация

- [Спецификация V1.0 (RU)](./docs/specification-v1.0.md)
- [Specification V1.0 (EN)](./docs/specification-v1.0-english.md)
- [ERRATA (RU + English summary)](./docs/ERRATA.md)
- [Release Notes (RU + EN)](./RELEASE_NOTES.md)

---

# Lupus V0.7.0 — Quality tooling

Release: [v0.7.0](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0)

## Overview

Lupus is an experimental Lisp-like language with a Rust tree-walk interpreter, originally designed with LLM code generation in mind. V0.7.0 is an infrastructure release: the interpreter core did not change; quality-checking tools and release gates were added.

## Changes

- Grammar-based generator (`src/generator.rs`): all 10,000 generated programs exit successfully; the reported validity rate rises from 43.79% to 100%.
- Property tests (`src/property.rs`): 9 semantic properties, 1,000 runs.
- AST shrinking (`src/shrinker.rs`): a confirmed example shrinks from 500 lines to 1.
- Differential fuzzing (`src/differential.rs`): 182 cases, 165 compared, 159 identical, 6 expected differences, 0 unexpected, 17 skipped.
- Release gates added; the GC pause regression threshold is 20,000 µs in the release test.

## Checks

The release notes record 321 tests, clean clippy/fmt, `validate_tasks.py` 100/100, and successful CI run `40913572803`. See [Release Notes](./RELEASE_NOTES.md) and [CHANGELOG](./CHANGELOG.md).

## Install

```bash
git clone https://github.com/KUARU-dotcom/Lupus.git
cd Lupus
cargo build --release
./target/release/lupus --version
```

Prebuilt archives and SHA256 checksums are published in the [v0.7.0 release](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0).

## Documentation

- [Specification V1.0 (Russian)](./docs/specification-v1.0.md)
- [Specification V1.0 (English)](./docs/specification-v1.0-english.md)
- [ERRATA (Russian + English summary)](./docs/ERRATA.md)
- [Release Notes (Russian + English)](./RELEASE_NOTES.md)
