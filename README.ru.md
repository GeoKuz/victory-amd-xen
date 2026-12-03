# VIctory-AMD XEN — сборка GTA VI для Windows (AMD RDNA)

Это форк слоя совместимости VIctory: он запускает Xbox-версию GTA VI на Windows,
переводя её графические программы в Direct3D 12. Файлов игры здесь нет — нужна своя
копия пакета Xbox Series 1.0.2.1.

База: `eikkapine/victory-amd`, коммит `72e51f8`, с перенесёнными правками из апстрима и
соседних форков (список ниже).

## Как собрать

```powershell
cargo build --locked --release -p victory
```

Нужны Rust (версия закреплена в `rust-toolchain.toml`) и MSVC Build Tools с
«Desktop development with C++». На машинах с кириллицей в пути профиля сборка
`libmimalloc-sys` падает, если cargo берёт реестр из `C:\Users\<имя>\.cargo`;
лечится `CARGO_HOME=C:\cargo-home` (путь без не-ASCII).

## Как играть

1. `cargo build --locked --release -p victory` (или взять готовый архив релиза).
2. Положить `victory.exe` рядом с папкой игры либо указать `GameDir` в `victory.ini`.
3. Запустить `victory.exe` без аргументов (лаунчер) либо `scripts\play.ps1`.

Кэши и сохранения — в `%LOCALAPPDATA%\victory` (меняется `VICTORY_CACHE_DIR` /
`VICTORY_DATA_DIR`).

## Требования

- Windows 10/11 x64, процессор с AVX2.
- Видеокарта Direct3D 12 с shader model 6.6 и mesh shaders (разрабатывалось на AMD
  RX 9070 XT; NVIDIA работает через FSR 3/свой апскейлер).
- 32 ГБ RAM минимум (игра держит 20+ ГБ), 64 ГБ рекомендуется.
- Своя копия игры; ничего не расшифровывается и не обходится.

## Источники: что и откуда взято

| Источник | Что взято |
|---|---|
| [Marvisak/VIctory](https://github.com/Marvisak/VIctory) | исходный слой совместимости, вся база |
| [eikkapine/victory-amd](https://github.com/eikkapine/victory-amd) | наш базовый форк, коммит `72e51f8` |
| [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) | работа, вошедшая в линию eikkapine/victory-amd |
| [eikkapine/victory-amd#104](https://github.com/eikkapine/victory-amd/pull/104) | пул буферов окон титула (`WINDOW_POOL`); асинхронное декодирование Opus (`VICTORY_APU_ASYNC`) |
| [eikkapine/victory-amd#107](https://github.com/eikkapine/victory-amd/pull/107) | индекс очереди текстур (`VICTORY_TEXTURE_DUE_CURSOR`) |
| [eikkapine/victory-amd#132](https://github.com/eikkapine/victory-amd/pull/132) | идея форсирования застрявшей головы очереди без present (перенесено только условие, `VICTORY_STALL_FORCE_MS`) |
| [eikkapine/victory-amd#39](https://github.com/eikkapine/victory-amd/pull/39) | `VICTORY_MEMORY_PEEL` / `VICTORY_MEMORY_UINT4` (перенесено, по умолчанию выключено) |
| upstream `2dc89da` (v2026.11.30.5) | `VICTORY_CARD_WINDOW_IDLE_MS` — время жизни окон в памяти карты |
| [lobomfz/VIctory-xmem `9f573f8`](https://github.com/lobomfz/VIctory-xmem) | пул readback-буферов (`VICTORY_RECYCLE_READBACK`) |
| [ReTerryDavis/ReVIctory `998caa6`](https://github.com/ReTerryDavis/ReVIctory) | lock-free seqlock для `ranged` и быстрый путь `send_copied` |
| [ReTerryDavis/ReVIctory `30f351d`](https://github.com/ReTerryDavis/ReVIctory) | резерв локальной VRAM через DXGI (`VICTORY_VRAM_RESERVE`) |
| [ReTerryDavis/ReVIctory, `dsp.rs` и `dsp/convolve.rs`](https://github.com/ReTerryDavis/ReVIctory) | конволюция DSP: звук телевизоров и телефонов (`VICTORY_DSP_CONVOLUTION`) |
| [Darner (TrustNo1; зеркало `tyr0nsur/Darner`)](https://codefloe.com/TrustNo1/Darner) | идеи мягкого лимита host-копий, отпуска показанных копий и low-mip под очередью: `VICTORY_TEXTURE_SOFT_MB`, `VICTORY_TEXTURE_SLOTS`, `VICTORY_PRESSURE_QUEUE` (`DARNER_TEXTURE_SOFT_MB`, `DARNER_SLOT_EVICT`, `DARNER_SMALL_WHEN_FULL`) |

Форки [Whiplash](https://github.com/fxceless/victory-fork), [SlaktarnVI](https://github.com/Slaktarn700/SlaktarnVI)
и [Leonida/Mandy](https://github.com/ProjectLeonida/mandy) изучались, но их код сюда не
переносился.

## Что сделано здесь (наше)

- `SlowAlloc` — журнал медленных созданий буферов с указанием места, размера и снимком
  бюджетов VRAM до и после (`VICTORY_SLOW_ALLOC_MS`).
- Пул 256-байтных бюджетных буферов списков (`BudgetBuf`, `VICTORY_BUDGET_POOL=0`
  выключает).
- Кольцо staging по умолчанию 512 МБ (`VICTORY_STAGING_MAX_MB=512`).
- Раскладка потоков по CCD: по умолчанию всё на быстром комплексе
  (`VICTORY_CCD_MODE=fast`, `split`/`off` для A/B).
- Бюджет форсирования застрявшей головы очереди и его настройка
  (`VICTORY_STALL_FORCE_MS`, 250 мс).
- DSP-конволюция из ReVIctory (`dsp.rs` + `dsp/convolve.rs`): вернула звук телевизоров
  и телефонных звонков; `VICTORY_DSP_CONVOLUTION` (`auto` по умолчанию, `0` — тишина).
- Мягкий лимит host-копий `VICTORY_TEXTURE_SOFT_MB`: за лимитом отпускаются копии,
  простаивающие ≥5 с; новые копии не отказываются. A/B: FPS без изменений (48,4 против
  48,5 мс), макс. рабочий набор 17,52 → 16,82 ГБ.
- `VICTORY_TEXTURE_SLOTS`: отпускает host-копии, которые показывают слоты (упрощение
  `DARNER_SLOT_EVICT`); в базе такие копии не отпускались никогда.
- `VICTORY_PRESSURE_QUEUE=<n>`: при ≥n due-слотов за пасс новые копии создаются без
  старших мипов и растут, когда очередь спадает (аналог `DARNER_SMALL_WHEN_FULL`).
  Все три свитча по умолчанию выключены; тест на спринт-стенде не завершён.
- Скрипты запуска и замеров: `forkbench.ps1` (стенд), `launch-amd.ps1`,
  автовыбор игрока на стартовых экранах.
- Подбор и фиксация настроек в `victory.ini`, серия A/B-замеров (в репозитории — в
  `docs/` и заметках к бэкапам).
- Портативная сборка: лаунчер с автоопределением папки игры, README для конечного
  пользователя.

## Лицензия

GPL-3.0-or-later, как и исходный VIctory: см. `LICENSE`. Сторонние компоненты и их
лицензии — `THIRD-PARTY.md`. Файлы игры не распространяются.
