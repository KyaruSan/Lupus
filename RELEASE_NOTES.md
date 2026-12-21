# Release Notes — Lupus V0.7.0

Дата: 2026-10-29  
Тег: `v0.7.0`  
Коммит: см. тег `v0.7.0`

## Что нового

V0.7.0 — инфраструктурная итерация: ядро интерпретатора не менялось, добавлены инструменты качества и release-гейты.

| Направление | Изменение | Результат |
|---|---|---|
| Grammar-based fuzzing | `src/generator.rs` | валидность 43.79% → 100% |
| Property-based tests | `src/property.rs` | 9 свойств, 1000 прогонов |
| AST shrinking | `src/shrinker.rs` | пример 500 строк → 1 |
| Differential fuzzing | `src/differential.rs` | total=182, compared=165, identical=159, expected=6, unexpected=0, skipped=17 |
| Release gates | CI | отдельный `release-gates` job |
| GC regression | `tests/memory.rs` | порог паузы 20 000 µs в release-профиле |

## Проверки

- `cargo test --locked --no-fail-fast`: 321 passed / 0 failed, 25 сюит (debug и release).
- `cargo clippy --all-targets -- -D warnings` — чисто.
- `cargo fmt --check` — чисто.
- `python3 validate_tasks.py` — `PASSED: 100/100`.
- Генератор: 10 000/10 000 программ, 0 паник и таймаутов.
- CI run `40913572803` на HEAD `41d5059`: `gate`, `release-gates`, `windows-build` — success.

## Известные ограничения

- Differential сравнение требует внешний baseline v0.5.2; 17 файлов пропускаются из-за использования возможностей после baseline.
- Release CI запускает memory, GC performance, property, differential и shrinker; fuzz и oracle не входят в release-профиль.
- Измерения wall-time могут зависеть от нагрузки; порог паузы GC настраивается через `LUPUS_GC_PAUSE_LIMIT_US`.
- macOS-артефакт не поставляется (требуется Apple SDK).

## Установка

```bash
wget https://github.com/KUARU-dotcom/Lupus/releases/download/v0.7.0/lupus-v0.7.0-linux-x86_64.tar.gz
tar xzf lupus-v0.7.0-linux-x86_64.tar.gz
./lupus --version
```

Windows-архив и SHA256SUMS доступны в [релизе v0.7.0](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0). Из исходников: `cargo build --release`.

## Документация

- [Спецификация V1.0 (RU)](./docs/specification-v1.0.md)
- [Specification V1.0 (EN)](./docs/specification-v1.0-english.md)
- [ERRATA (RU + English summary)](./docs/ERRATA.md)
- [CHANGELOG](./CHANGELOG.md)

---

# Release Notes — Lupus V0.7.0 (English)

Date: 2026-10-29  
Tag: `v0.7.0`  
Commit: see tag `v0.7.0`

## Highlights

V0.7.0 is an infrastructure iteration: the interpreter core did not change; quality tooling and release gates were added.

| Area | Change | Result |
|---|---|---|
| Grammar-based fuzzing | `src/generator.rs` | validity 43.79% → 100% |
| Property-based tests | `src/property.rs` | 9 properties, 1,000 runs |
| AST shrinking | `src/shrinker.rs` | example reduced from 500 lines to 1 |
| Differential fuzzing | `src/differential.rs` | total=182, compared=165, identical=159, expected=6, unexpected=0, skipped=17 |
| Release gates | CI | dedicated `release-gates` job |
| GC regression | `tests/memory.rs` | 20,000 µs pause threshold in release profile |

## Checks

- `cargo test --locked --no-fail-fast`: 321 passed / 0 failed, 25 suites (debug and release).
- `cargo clippy --all-targets -- -D warnings` — clean.
- `cargo fmt --check` — clean.
- `python3 validate_tasks.py` — `PASSED: 100/100`.
- Generator: 10,000/10,000 programs, 0 panics and timeouts.
- CI run `40913572803` on HEAD `41d5059`: `gate`, `release-gates`, and `windows-build` succeeded.

## Known limitations

- Differential comparison needs an external v0.5.2 baseline; 17 files are skipped because they use features newer than the baseline.
- Release CI runs memory, GC performance, property, differential, and shrinker tests; fuzz and oracle are not part of the release profile.
- Wall-time measurements depend on system load; the GC pause threshold can be tuned with `LUPUS_GC_PAUSE_LIMIT_US`.
- No macOS artifact is provided (an Apple SDK is required).

## Install

```bash
wget https://github.com/KUARU-dotcom/Lupus/releases/download/v0.7.0/lupus-v0.7.0-linux-x86_64.tar.gz
tar xzf lupus-v0.7.0-linux-x86_64.tar.gz
./lupus --version
```

The Windows archive and SHA256SUMS are available in the [v0.7.0 release](https://github.com/KUARU-dotcom/Lupus/releases/tag/v0.7.0). To build from source, run `cargo build --release`.

## Documentation

- [Specification V1.0 (RU)](./docs/specification-v1.0.md)
- [Specification V1.0 (EN)](./docs/specification-v1.0-english.md)
- [ERRATA (Russian + English summary)](./docs/ERRATA.md)
- [CHANGELOG](./CHANGELOG.md)
