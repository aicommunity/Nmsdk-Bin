> Обновление05.12.2026: команды исторических кампаний ниже сохранены как описание исходного протокола. Удалённые исполняемые исходники доступны в Git Bin `20c044f86286f101f344d3c42b78b6558f105508` по прежним путям; это снимок для извлечения, а не утверждение о коде конкретного прогона. Новые TimeLearner-опыты запускаются из корневого `Scripts/StructTrain/TimeLearner`. Исходные результаты и числовые таблицы не пересчитаны.

> Исторический отчёт: указанные ниже setup/scale операции относятся к исходной серии. Скрипты извлекаются из Git по ссылкам; новые запуски задают паттерны и допуски явно через корневой пакет. Конфиги, измерения и выводы исходного отчёта сохранены.

> Историческая процедура AsymRm. Оставшиеся10 shell-драйверов удалены из текущего дерева; исходники доступны в Bin commit `34387285116ee96bb09f99cb2ee95881fd3b9e0a`, путь `Configs/SpikeSamples/StructTrain/SelectivityAsymRm/scripts/`. Полный retrieval manifest: корневой `Docs/StructTrain/TimeLearner/script_migration.json`; область и проверки: `AsymRmDriverRetirement.ru.md`. Старые команды ниже описывают прежнюю кампанию. Конфиги, модели, измерения и исходное тело отчёта сохранены; удаление скриптов не выполняет очистку логов и не пересматривает исторические результаты. Новые задания — через корневой `Scripts/StructTrain/TimeLearner`. Оставшиеся Python-анализаторы ещё требуют отдельного review.

# AsymRm: параметры 25 vs 50 vs 100 мс

Дата: 2026-09-08. Источник: Train `Parameters_00.xml` на диске.

## Главный вывод

**`SynapseDissociationTC` (D), `MembraneCapacity` (C), Rm/Rsyn внутри пакета одинаковы для всех span.**  
Со span масштабируются только ISI (`InputPattern`) и окна `PeakMeasureMargin` / `SyncTolerance` (Test; Train SyncTol иногда шире).

Это согласуется с гипотезой: временная динамика EPSP подобрана под ~25 мс; на 50/100 при том же D отношение EPSP/ISI ухудшает разделение → `fire_all` на Done; Pack C gen 50/100 stall — отдельный слой (amp_dt), не другие D/C.

## Таблица (pack A gen)

| Тег | span25 | span50 | span100 |
|-----|--------|--------|---------|
| `SynapseDissociationTC` | **0.001** | **0.001** | **0.001** |
| `SynapseSecretionTC` | 0.001 | 0.001 | 0.001 |
| `MembraneCapacity` | 2.5e−11 | 2.5e−11 | 2.5e−11 |
| `ExcMembraneResistance` | 1e7 | 1e7 | 1e7 |
| `PeakMeasureMargin` | 0.002 | ≈0.00292 | ≈0.00583 |
| `SyncTolerance` (Train) | 0.0025 | 0.005 | ≈0.00417 |
| `DendriteLength` | 6 5 4 1 | 11 9 7 1 | 21 17 11 1 |
| `FixedLTZThreshold` | ≈0.087 | 0.100 | 0.100 |
| `IsNeedToTrain` | 0 | 0 | 0 |
| Test gate (2026-09-08) | **PASS 6/8** | fire_all 1/8 | fire_all 1/8 |

## Pack C gen (сравнение Done 25 vs stuck 50/100)

| Тег | span25 (Done) | span50 (stuck) | span100 (stuck) |
|-----|---------------|----------------|-----------------|
| D / C | 0.001 / 2.5e−11 | то же | то же |
| `ExcMembraneResistance` | 5e6 | 5e6 | 5e6 |
| `FixedLTZThreshold` | ≈0.086 | **0.0115 cold** | **0.0115 cold** |
| `IsNeedToTrain` | 0 | **1** | **1** |
| `InitialSomaPotential` d0–2 | ≈0.100 | ≈**0.042** | ≈**0.042** |

Setup: [исторический setup_asymrm.sh](https://github.com/aicommunity/Nmsdk-Bin/blob/34387285116ee96bb09f99cb2ee95881fd3b9e0a/Configs/SpikeSamples/StructTrain/SelectivityAsymRm/scripts/setup_asymrm.sh) всегда пишет D=`0.001`. Scale ISI/Peak: [исторический patch_pattern_scale.py](https://github.com/aicommunity/Nmsdk-Bin/blob/3d5fc67c33f7be9ad3806db0b00b9d92588049bb/Configs/SpikeSamples/StructTrain/SelectivityAsymRm/scripts/patch_pattern_scale.py).

## Пилоты (новые EXP, оригиналы не трогать)

| Новый EXP | Источник | Изменение | Итог |
|-----------|----------|-----------|------|
| `EXP_span50ms_packA_gen_Dspan` | packA gen 50 | D=**0.002** cold | Need=1, amp pathology (abort) |
| `EXP_span100ms_packA_gen_Dspan` | packA gen 100 | D=**0.004** cold | Done, test **fire_all** 1/8 |
| `EXP_span50ms_packC_gen_ampaudit` | packC gen 50 stuck | AmpDtAudit | ≥66 событий; TipR skip `|dt|>5` |
| `EXP_span100ms_packC_gen_ampaudit` | packC gen 100 stuck | AmpDtAudit | 0 событий за T=80 |

См. `grid_cells_pilot.tsv`, `SELECTIVITY_REPORT.md`, `PACKC_GEN_DIAGNOSIS.md`.
