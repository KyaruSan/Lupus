# Lupus V0.7.0 — инструментарий качества / Quality tooling

Релиз / Release: [v0.7.0](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0)

## Что это

Lupus — экспериментальный Lisp-подобный язык и tree-walk-интерпретатор на Rust, изначально ориентированный на генерацию кода языковыми моделями. V0.7.0 — инфраструктурный релиз тест-системы: ядро интерпретатора не менялось, добавлены инструменты проверки качества и release-гейты.

## Что вошло

- **Grammar-based генератор** (`src/generator.rs`): 10 000/10 000 сгенерированных программ завершаются с exit 0. Заявленная валидность — 43.79% → 100%; базовая цифра взята из CHANGELOG и повторно не измерялась.
- **Property-based тесты** (`src/property.rs`): 9 свойств, 1 000 прогонов.
- **AST shrinking** (`src/shrinker.rs`): подтверждённый пример сокращён с 500 строк до 1.
- **Differential fuzzing** (`src/differential.rs`): 182 случая, 165 сравнено, 159 идентичных, 6 ожидаемых различий, 0 неожиданных, 17 пропущено.
- Добавлены release-гейты; проверка паузы GC выполняется в release-профиле с порогом 20 000 µs.

## Проверки

- `cargo test --locked --no-fail-fast`: 321 passed / 0 failed (debug и release).
- `cargo clippy --all-targets -- -D warnings` и `cargo fmt --check` — чисто.
- `python3 validate_tasks.py` — `PASSED: 100/100`.
- CI run `40913572803` на HEAD `41d5059`: `gate`, `release-gates`, `windows-build` — success.

## Установка

```bash
git clone https://github.com/KUARU-dotcom/Lupus.git
cd Lupus
cargo build --release
./target/release/lupus --version
```

Готовые бинарники и SHA256 опубликованы в [релизе v0.7.0](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0).

## Документация

- [Спецификация V1.0 (русская)](./docs/specification-v1.0.md)
- [Спецификация V1.0 (английская)](./docs/specification-v1.0-english.md)
- [ERRATA (русский текст и английское резюме)](./docs/ERRATA.md)
- [Release Notes (русский и английский)](./RELEASE_NOTES.md)
- [CHANGELOG](./CHANGELOG.md)

---

# Lupus V0.7.0 — Quality tooling

## Overview

Lupus is an experimental Lisp-like language with a Rust tree-walk interpreter, originally designed with LLM code generation in mind. V0.7.0 is an infrastructure release for the test system: the interpreter core is unchanged, while quality-checking tools and release gates have been added.

## What’s included

- **Grammar-based generator** (`src/generator.rs`): all 10,000 generated programs exit successfully. Reported validity is 43.79% → 100%; the baseline comes from CHANGELOG and was not re-measured.
- **Property-based tests** (`src/property.rs`): 9 properties, 1,000 runs.
- **AST shrinking** (`src/shrinker.rs`): a confirmed example shrinks from 500 lines to 1.
- **Differential fuzzing** (`src/differential.rs`): 182 cases, 165 compared, 159 identical, 6 expected differences, 0 unexpected, 17 skipped.
- Release gates added; the GC pause check runs in the release profile with a 20,000 µs threshold.

## Checks

- `cargo test --locked --no-fail-fast`: 321 passed / 0 failed (debug and release).
- `cargo clippy --all-targets -- -D warnings` and `cargo fmt --check` — clean.
- `python3 validate_tasks.py` — `PASSED: 100/100`.
- CI run `40913572803` on HEAD `41d5059`: `gate`, `release-gates`, and `windows-build` — success.

## Installation

```bash
git clone https://github.com/KUARU-dotcom/Lupus.git
cd Lupus
cargo build --release
./target/release/lupus --version
```

Prebuilt binaries and SHA256 checksums are published in the [v0.7.0 release](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0).

## Documentation

- [Specification V1.0 (Russian)](./docs/specification-v1.0.md)
- [Specification V1.0 (English)](./docs/specification-v1.0-english.md)
- [ERRATA (Russian text and English summary)](./docs/ERRATA.md)
- [Release Notes (Russian and English)](./RELEASE_NOTES.md)
- [CHANGELOG](./CHANGELOG.md)
