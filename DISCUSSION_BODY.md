# Lupus V0.7.0 — инструментарий качества / Quality tooling

Релиз / Release: [v0.7.0](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0)

## Что это

Lupus — экспериментальный Lisp-подобный язык и tree-walk-интерпретатор на Rust, изначально ориентированный на генерацию кода языковыми моделями. V0.7.0 — инфраструктурный релиз тест-системы: ядро интерпретатора не менялось, добавлены инструменты проверки качества и release-гейты.

## Что вошло

- **Grammar-based генератор** (`src/generator.rs`): 10 000/10 000 сгенерированных программ проходят с exit 0; заявленный рост валидности — 43.79% → 100%.
- **Property-тесты** (`src/property.rs`): 9 свойств, 1000 прогонов.
- **AST shrinking** (`src/shrinker.rs`): подтверждённый пример сокращён с 500 строк до 1.
- **Differential fuzzing** (`src/differential.rs`): 182 случая, 165 сравнено, 159 идентичных, 6 ожидаемых различий, 0 неожиданных, 17 пропущено.
- Добавлены release-гейты; порог GC pause regression — 20 000 µs в release-тесте.

## Проверки

- `cargo test --locked --no-fail-fast`: 321 passed / 0 failed, 25 сюит (debug и release).
- `cargo clippy --all-targets -- -D warnings` и `cargo fmt --check` — чисто.
- `validate_tasks.py` — `PASSED: 100/100`.
- Fuzz: 10 000/10 000 валидных программ, 0 паник, 0 таймаутов.
- CI run `40913572803` на HEAD `41d5059`: `gate`, `release-gates`, `windows-build` — success.

## Установка

```bash
git clone https://github.com/KUARU-dotcom/Lupus.git
cd Lupus
cargo build --release
./target/release/lupus --version
Готовые бинарники и SHA256 опубликованы в релизе v0.7.0 (https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0).
Документация
Спецификация V1.0 (русская)
Спецификация V1.0 (английская)
ERRATA (русский текст и английское резюме)
Release Notes (русский и английский)
CHANGELOG
Lupus V0.7.0 — Quality tooling
Overview
Lupus is an experimental Lisp-like language with a Rust tree-walk interpreter, originally designed with LLM code generation in mind. V0.7.0 is an infrastructure release for the test system: the interpreter core is unchanged, while quality-checking tools and release gates have been added.
What’s included
Grammar-based generator (src/generator.rs): all 10,000 generated programs exit successfully; the reported validity rate rises from 43.79% to 100%.
Property tests (src/property.rs): 9 properties, 1,000 runs.
AST shrinking (src/shrinker.rs): a confirmed example shrinks from 500 lines to 1.
Differential fuzzing (src/differential.rs): 182 cases, 165 compared, 159 identical, 6 expected differences, 0 unexpected, 17 skipped.
Release gates added; the GC pause regression threshold is 20,000 µs in the release test.
Checks
cargo test --locked --no-fail-fast: 321 passed / 0 failed, 25 suites (debug and release).
cargo clippy --all-targets -- -D warnings and cargo fmt --check — clean.
validate_tasks.py — PASSED: 100/100.
Fuzz: 10,000/10,000 valid programs, 0 panics, 0 timeouts.
CI run 40913572803 on HEAD 41d5059: gate, release-gates, and windows-build — success.
Installation
git clone https://github.com/KUARU-dotcom/Lupus.git
cd Lupus
cargo build --release
./target/release/lupus --version
Prebuilt binaries and SHA256 checksums are published in the v0.7.0 release (https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0).
Documentation
Specification V1.0 (Russian)
Specification V1.0 (English)
ERRATA (Russian text and English summary)
Release Notes (Russian and English)
CHANGELOG
