# ERRATA к спецификации Lupus V1.0 (Rust-реализация)

Документ фиксирует осознанные отступления Rust-интерпретатора от [спецификации](./specification-v1.0.md). Все пункты — решения владельца проекта, а не дефекты реализации. При расхождении спеки и этого файла приоритет имеет ERRATA.

## 1. Модули и импорт

- **Одноуровневый импорт по умолчанию.** `(import senko)` импортирует пакет `senko`, префикс квалифицированных имён — `senko/`. Форма `(import (senko math))` поддерживает мультимодульные пакеты; префикс — имя модуля (`math/`). Канонические импорты V0.6: `(import (texas net) :as net)` и `(import (amiya async) :as async)`.
- **`:as`** переопределяет префикс; **`:all`** импортирует имена без префикса, конфликт даёт `import-collision`.
- **Пакеты:** V0.5 — `senko`, `kaltsit`, `w`; V0.6 — `texas`, `lappland`, `amiya`; `exusiai` (Tensor) отложен до V2.0.
- Поиск модулей: нативный реестр → `stdlib/<имя>.lupus` → каталоги `LUPUS_PATH`.
- Файловые модули кэшируются по каноническому пути и экспортируют только `define-public`; циклы дают `import-cycle`.

## 2. FFI

Python-FFI заменён нативными модулями. `(#lupus ffi python "...")` диагностируется как `invalid-directive`; коды `ffi-*` из спеки не выдаются.

## 3. Ошибки

- stderr содержит строгий JSON; `--pretty` меняет только представление, stdout остаётся выводом программы.
- `location` задаётся, если есть span узла AST, включая runtime/lint/type; `null` остаётся у ошибок без привязки к исходнику (`io-error` до разбора, spawn, `no-tests-found`).
- Строковые поля JSON экранируются по правилам JSON.
- `io-error` относится к чтению основного файла; `unknown-module` — только к разрешению import.
- Дополнительные коды: `import-cycle`, `math-domain-error`, `const-non-literal`; `match-redundant` и `value-restriction` не выдаются без HM-тайпчекера.

## 4. Синтаксис и семантика

- Одиночная `;` начинает комментарий до конца строки.
- `nth` возвращает сам элемент; выход за границы — `index-out-of-bounds`.
- Отрицательный float задаётся выражением `(- x)`, а не литералом `-3.5`.
- `define-const` эквивалентен неизменяемому `define`; линт может предупредить `const-non-literal`.
- Tensor не реализован; типы/операции планируются с `exusiai` в V2.0.

## 5. Типы и дженерики

HM-тайпчекера нет: аннотации параметров и полей парсятся, но не унифицируются. Параметры дженерик-структур — идентификаторы без проверки регистра. `Map` хранится как упорядоченный список пар; NaN запрещён как ключ.

## 6. Прочее

Песочница, kennel/host-API и лимиты выполнения появились в V0.6 (см. §17). Неописанные директивы `#lupus` дают `invalid-directive`.

## 7. V0.5-rc2: лимиты глубины

- `stack-depth-exceeded`: максимум 10 000 вызовов пользовательских функций/замыканий; builtins не учитываются.
- `nesting-too-deep`: максимум 1 000 уровней скобок; span указывает на скобку, превысившую лимит.
- CLI выполняет вычисление в отдельном потоке с увеличенным стеком; логический лимит не меняется.

## 8. V0.5-rc2: арифметика и exit

Checked integer operations дают `integer-overflow`; нулевой целочисленный делитель — `divide-by-zero`; `(exit n)` принимает только `0..=255`, иначе `invalid-exit-code`. `int->float` выше 2^53 теряет точность по IEEE 754.

## 9. V0.5-rc2: oracle

Для exit≠0 oracle сравнивает stdout по префиксу, потому что V0.4 печатал диагностику в stdout, а V0.5 — JSON в stderr. Для exit 0 сравнение побайтовое. Корпус пропускает конструкции, отсутствовавшие в эталоне V0.4.

## 10. V0.5.1: аудит и Unicode

- Пустой `lupus test` даёт `no-tests-found`, exit 1.
- Неверные escape-последовательности дают `invalid-escape`; корректные UTF-16 surrogate pairs объединяются в Unicode scalar.
- Ошибка использования CLI даёт plain-text usage в stderr, exit 2; stdout пуст. `--help` успешен, exit 0.
- `Location.col` — в Unicode-символах, `span` — в UTF-8 байтах. BOM в начале пропускается.
- Идентификаторы допускают Unicode alphabetic и `_` в начале; в продолжении — alphabetic, decimal digit, `_`, `-`. Emoji запрещены; `/` остаётся в qualified symbol токене.
- В `while` замыкания видят финальное значение; `for` создаёт отдельное окружение на итерацию. Подробнее: [спецификация §1.3](./specification-v1.0.md#13-примечания-к-грамматике).

## 11. Лексер: `/` в символьном токене

Квалифицированное имя, например `senko/sqrt`, лексится одним символьным токеном, хотя спецификация описывает разбиение на токены. Семантика совпадает; рефакторинг отложен.

## 12. V0.5.2: дельта-аудит

- Комбинирующие знаки Mn/Mc разрешены только в продолжении идентификатора; исходник не нормализуется, NFC/NFD различаются. ASCII-имена файлов модулей рекомендуются.
- Все ошибки использования CLI: exit 2, usage в stderr, stdout пуст; `--help`/`-h`: exit 0.
- `-` + буква трактуется как неизвестный флаг; одиночный `-` и отрицательные числа остаются позиционными.
- Число с буквенным хвостом (`1a`) даёт `unknown-token`; `1.5e3` допустимо, `1 a` — два токена.
- `char::is_alphabetic()` включает категорию Nl по UAX31.
- `lupus eval --import w,senko "<expr>"` доступен в V0.6; без флага видны только core bindings.

## 13. V0.6: `and`/`or`, типы, `defstruct`

### 13.1. Значения и truthiness

`and`/`or` вычисляют слева направо, с коротким замыканием, и возвращают значение операнда. Пустые формы: `(and)` → `true`, `(or)` → `false`. Ложны только `false` и `none`; числа 0, пустые строки, контейнеры и `failure` истинны. `()` — пустой список.

### 13.2. Проверки типов

Неверный тип аргумента builtin всегда даёт `type-mismatch`. Доступ к пустому контейнеру и индекс за границами — `index-out-of-bounds`; `tail` списка из одного элемента возвращает `none`.

### 13.3. Типы полей структур

Конструктор `defstruct` проверяет известные скалярные и составные типы полей после проверки арности; generic-параметры являются wildcard. Неизвестные именованные типы не проверяются.

## 14. V0.6: conservative mark-and-sweep GC

GC запускается по порогу аллокаций (по умолчанию 1000; `LUPUS_GC_THRESHOLD` задаёт положительный порог). Корни: глобальная среда, активные вызовы, кэш модулей и значения хоста. Mark обходит граф сред/значений; sweep очищает недостижимые окружения и разрывает циклы через closure/container. `(gc-collect)` запускает сборку вручную. Оценки памяти приблизительны, пауза линейна по графу; нативные ресурсы освобождаются штатным Rust `Drop`.

## 15. V0.6: сеть и инъекция отказов

`texas` предоставляет TCP/UDP API; сетевые ошибки возвращаются как `(failure "net: ...")`, ошибки типов остаются runtime-ошибками. Read timeout для recv-операций — 5 секунд. `lappland/malice` принимает float `0.0..=1.0`, `lappland/delay` — float `>=1.0`; `LUPUS_MALICE_SEED` делает последовательность воспроизводимой. UDP bind слушает `0.0.0.0:<port>`.

## 16. V0.6: async и каналы

`amiya` предоставляет spawn, sleep, channel, send, recv, recv-timeout, wait и wait-all. `spawn` принимает безаргументное замыкание, задача возвращает `unit`; окружение снимка копируется. Переносятся сериализуемые `SendValue`; socket/listener/task не маршалируются. Закрытый канал возвращает `failure`; recv-timeout возвращает `none` при timeout. Каждая задача — поток ОС.

## 17. V0.6: kennel, profiles, fuel

- `kennel::run_program` возвращает захваченный вывод; `Host::register_native` экспортирует функции как `host/<name>`.
- `pure`: core только; `core`: core + kaltsit + файлы; `full`: все пакеты и host. Запрещённый ресурс даёт `profile-denied`.
- Fuel задаётся `Config.max_steps`/`fuel` или `LUPUS_FUEL`; исчерпание — `exhausted`. `set-fuel!` может только снизить потолок, иначе `fuel-raise-denied`.
- `max_memory_values` — приблизительная накопительная квота; `max_depth` ограничивает пользовательские вызовы.
- `lupus eval --import w,senko "<expr>"` предварительно импортирует пакеты; флаг допустим только для eval.
- Дополнительные коды: `profile-denied`, `fuel-raise-denied`, `exhausted`, `host-error`.

## 18. V0.7: release-проверка GC

Проверка паузы GC выполняется в release-профиле; порог 20 000 µs по умолчанию, настраивается через `LUPUS_GC_PAUSE_LIMIT_US`. Релизные Windows-архивы собираются отдельно; `windows-build` CI проверяет сборку и тесты на Windows, но не создаёт артефакт.

---

# Lupus V1.0 Specification Errata (Rust implementation)

This document records intentional differences between the Rust interpreter and the [specification](./specification-v1.0-english.md). These are project decisions, not implementation defects. In case of conflict, this errata takes precedence.

## 1. Modules and imports

A one-level `(import senko)` import uses the `senko/` namespace. Nested forms support multi-module packages; canonical V0.6 examples are `(import (texas net) :as net)` and `(import (amiya async) :as async)`. `:as` renames a prefix; `:all` imports unqualified names and collisions produce `import-collision`. Native packages: V0.5 `senko`, `kaltsit`, `w`; V0.6 `texas`, `lappland`, `amiya`; Tensor package `exusiai` is deferred to V2.0. File modules are searched in `stdlib` and `LUPUS_PATH`, cached by canonical path, and export only `define-public`; import cycles produce `import-cycle`.

## 2. FFI

Python FFI has been replaced by native modules. `(#lupus ffi python "...")` produces `invalid-directive`; `ffi-*` codes are not emitted.

## 3. Errors

Errors on stderr use strict JSON; `--pretty` changes presentation only. `location` is populated whenever an AST span exists, including runtime/lint/type errors. Errors without source locations may use null. `io-error` covers reading the main file; `unknown-module` is reserved for imports.

## 4–6. Syntax, types, and other

A single `;` starts a comment. `nth` returns an element and raises `index-out-of-bounds` outside bounds. Negative floats use an expression such as `(- x)`. Tensor is deferred to V2.0. HM type inference is not implemented; annotations are parsed but not unified. `Map` preserves insertion order and rejects NaN keys. Sandbox and host embedding arrived in V0.6.

## 7–12. V0.5 implementation notes

User recursion depth is limited to 10,000; parser nesting to 1,000. Checked integer arithmetic reports `integer-overflow`; integer division by zero reports `divide-by-zero`; `exit` accepts 0–255. Oracle output comparison for failing V0.4 cases is prefix-based because diagnostics moved from stdout to stderr. CLI usage errors exit 2; help exits 0. Unicode identifiers accept alphabetic characters, with combining marks allowed only after the first character; source is not Unicode-normalized. `while` closures capture the final mutable binding, while each `for` iteration has a fresh scope. Qualified names with `/` remain one lexer token. `lupus eval --import` is available in V0.6.

## 13. V0.6: truthiness, types, and structs

`and`/`or` short-circuit and return operand values; only `false` and `none` are falsey. `()` is an empty list. Wrong builtin argument types produce `type-mismatch`; empty-container access and out-of-range indexing produce `index-out-of-bounds`. Struct constructors validate known scalar and composite field types after arity checking; generic parameters are wildcards.

## 14. V0.6: garbage collection

A conservative mark-and-sweep collector runs after an allocation threshold (default 1,000; configurable with `LUPUS_GC_THRESHOLD`). `(gc-collect)` triggers a collection manually. It traces environments and nested values to break cycles. Pause and memory figures are approximate; native resources use normal Rust `Drop`.

## 15–16. V0.6: networking and async

`texas` exposes TCP/UDP operations; network errors are returned as `failure` values, with a five-second read timeout. `lappland/malice` and `lappland/delay` provide deterministic fault injection when seeded by `LUPUS_MALICE_SEED`. `amiya` provides tasks and channels; each task uses an OS thread and receives a snapshot of its closure environment. Sockets, listeners, and task handles are not marshalled.

## 17. V0.6: embedding, profiles, and fuel

`kennel::run_program` captures program output; host functions are exposed as `host/<name>`. Profiles are `pure`, `core`, and `full`; denied access produces `profile-denied`. Fuel is configurable via the API or `LUPUS_FUEL`; exhausted fuel reports `exhausted`. `set-fuel!` may only lower the budget. `max_memory_values` is an approximate cumulative quota. `lupus eval --import` pre-imports packages. Additional codes include `fuel-raise-denied` and `host-error`.

## 18. V0.7: release GC check

The GC pause assertion runs in the release profile with a default threshold of 20,000 µs, configurable using `LUPUS_GC_PAUSE_LIMIT_US`. The Windows CI job checks builds/tests but does not produce release archives.
