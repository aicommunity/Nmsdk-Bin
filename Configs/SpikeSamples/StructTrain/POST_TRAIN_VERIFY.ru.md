> Исторический документ. Архивные ссылки служат для извлечения удалённых файлов.
> Версия исходного опыта и его выводы сохраняются в описании ниже.

> Обновление05.12.2026: команды исторических кампаний ниже сохранены как описание исходного протокола. Удалённые исполняемые исходники доступны в Git Bin `20c044f86286f101f344d3c42b78b6558f105508` по прежним путям; это снимок для извлечения, а не утверждение о коде конкретного прогона. Новые TimeLearner-опыты запускаются из корневого `Scripts/StructTrain/TimeLearner`. Исходные результаты и числовые таблицы не пересчитаны.

# Проверка C++ PostTune — контракт и состояние

> Исторические SoftCold/OpenGaps/T2/T4 shell-запускатели удалены из текущего дерева. Их исходники доступны в Bin commit `39d811e5e0798eecf124f32356c9fc6edbe4538a`; см. `Configs/SpikeSamples/StructTrain/RETIRED_SOFTCOLD_LAUNCHERS.md` и корневой migration manifest. Приведённые ниже прежние команды относятся к исходной кампании; результаты сохранены.


> Снимок ниже описывает legacy-контур указанной даты, а не полную приёмку
> ControllerVersion=2. Актуальный [native threshold/grid контракт](../../../../Docs/StructTrain/TimeLearner/NativeThresholdCalibration.ru.md)
> и [статус](../../../../Docs/StructTrain/TimeLearner/CurrentStatus-2026-10-31.ru.md)
> находятся в корневом репозитории. Общий outer-loop driver Classic/Branch
> выполняет measured threshold grid, fresh rebuild/confirmation и commit/rollback
> через native import/lifecycle. Он не включается старым AutoCalibrate флагом
> и не означает готовность всех PostTune modes или production worker.
> Source search_unresolved не превращается в сходимость после калибровки.
> Новый scorer использует label/ID/hash и полные окна; target не определяется
> первой строкой. Полные временные Soma/input графики хранятся M40 cache,
> compact primary/модели/метрики и выбранные рисунки — в корневом Git.


Сверено с PulseLib d4149190 / Bin 9733281, 2026-09-24. [Повторный аудит](../../../../Docs/Audit/TimeLearner-2026-09-24-review/README.md) и [план исправлений/контролей](../../../../Docs/Audit/TimeLearner-2026-09-24-review/PLAN.ru.md).

Сводка разработчика сообщает 2/7 cold PASS: asym50 и br100_search. Пять FAIL: br25_on/off, asym25, br100_keep, phase6_480. [Результаты](_repro/POSTTUNE_VERIFY_RESULT.md) не сопровождаются доступным полным комплектом свежих run-артефактов. Повторный аудит не объявляет эти результаты ложными, но не принимает их как независимую проверку всего HEAD.


## SoftCold bounds / W3 (2026-10-08)

- Tip-R bounds **derived** из мембран: `ResistanceMin/Max` пишет только C++ (`UpdateResistanceBoundsFromMembranes`); harness **не** пишет absolute `ResistanceMin` и не переопределяет `MaxSynapseToMembraneResistanceRatio` в штатном SoftCold full49.
- `EnableRmaxLengthEscape=false` (W3 off): при TipR@Rmax + overshoot → `failure_reason=1`, без length-escape.
- Runtime Rmax для stall-монитора: из audit cold-reset (`RMAX_RUNTIME`), не из устаревшего XML floor.
- Реестр: колонки **SoftCold** / **SoftColdDetail**; apply — `scripts/apply_softcold_rcs_to_registry.py`.


## Требования к новому run

1. Новый исполняемый каталог с явно заданными Model/Parameters/Matrix/ini. Старые flags/live/CSV не являются входами. soft_cold поверх fat Model отдельно обозначается и не приравнивается к полной новой инициализации. Preflight XML (`DendriteLength=1 1 1 1`) — состояние **до** NM; после C++ `ResetToUntrained` у Branch последняя длина reference = 0 (см. `Train/cold_reset_contract.json`). Не смешивать эти два контракта.
2. Связанный build manifest: root/gitlinks/dirty diff, compiler/options, библиотеки, Console SHA. Зафиксировать входы, overrides и scripts до запуска. В `provenance.json`: `source_sha256`/`config_sha256_before` и `*_after`; при diff — `inputs_mutated_during_run`.
3. Train до доказанного завершения с raw rc/termination reason, Need, Phase, Complete, Result и конечными weights. Salvage и контролируемый stop отмечаются отдельно; exited/incomplete сами по себе не успех. `failure_class` ∈ {ok, train_incomplete, process_error, quality_fail, gate_fail, tipr_mismatch}: `Need=1` / incomplete ≠ завершённое обучение даже при `gate_rc=0`.
4. Test-калибровка должна быть свежей для этих weights/Matrix. Cpp mid требует current-run inference flag, конечных полных метрик и пригодного landscape. Один inference=1 в старом файле недостаточен.
5. Gate проверяет полную Matrix и observation window, один target-spike после последнего стимула и отсутствие foil-spikes; invalid/censored измерения не считаются тишиной.
6. Search сравнивается с собственным snapshot: applied_best либо подтверждённый same_reverted. Keep проверяет собственные веса. Отличие от другого Keep-клона не является свидетельством работы Search.
7. В run-bundle сохраняются параметры до/после Train→Test, flags, traces, CSV, hashes, команды, raw exit codes и verdict reasons.

Калибровка и оценка по одной Matrix — принятый A07. Held-out не обязателен. A12 отложен при достаточно малом шаге.

## Текущие ограничения автоматизации

posttune_verify.py (после remediation R06): `prepare_clean_case` копирует allowlist (`Model_00.xml`, `Parameters_00.xml`, `Project.ini`, `Interface.xml`, optional `Matrix*`/`Pack*`) в чистый workdir; `accept_run` блокирует Need≠0 / incomplete / `diff_after_revert` / empty fires / nonfinite TipR·mid; `wait_need0` удаляет live до Train и не делает salvage без `--allow-salvage`; phase9 не читает stale Test flag. Режимы: cold (default), `--allow-salvage`, inherited/smoke отдельно.

CLI:

```text
python3 scripts/posttune_verify.py --case br25_on
python3 scripts/posttune_verify.py --case asym50
# SoftCold: model-time Project autosave (Need/TipR XML freshness during poll):
python3 scripts/posttune_verify.py --case asym50_preinh --autosave-model-s 10 --snap-every 20
# SoftCold wave C (расширенные CASES): br50_gen, br*_preinh, … — см. CASES в скрипте
# WAVE=C1 bash scripts/softcold_c_batch.sh
# GoldTest NOT_RETESTED:
# python3 scripts/gold_retest_batch.py --manifest _repro/NOT_RETESTED_manifest_YYYYMMDD.txt
# debug only:
python3 scripts/posttune_verify.py --case br25_on --use-archive-inplace
python3 scripts/posttune_verify.py --case br25_on --allow-salvage
```

`--autosave-model-s N` (default SoftCold **10** model-seconds, `0`=off) пишет `<ProjectAutoSaveModelTimeInterval>` в workdir `Train/Project.ini` при soft-cold. `wait_need0` логирует `AUTOSAVE_SEEN` при росте mtime Parameters и может early-stop при Need=0 + TipR settled.
Контрольные опыты P1.5: [_repro/CONTROL_RUNS_P15.md](_repro/CONTROL_RUNS_P15.md). Морфогенез P2 только после FAIL: [_repro/MORPHOGENESIS_P2.md](_repro/MORPHOGENESIS_P2.md).

Актуальная сводка постановок и результатов cold-прогонов после исправлений (без исторических ярлыков V1–V6): [EXPERIMENTS_AFTER_FIXES.ru.md](../../../../Docs/Audit/TimeLearner-2026-09-24-review/EXPERIMENTS_AFTER_FIXES.ru.md). Табличный HEAD-срез: [EXPERIMENTS.md](EXPERIMENTS.md) · [SUCCESSFUL_EXPERIMENTS.md](SUCCESSFUL_EXPERIMENTS.md).

`flush_current_train_flag` (harness H2): синхронизирует **текущий** Train `posttune_complete.flag` → Parameters/Model TipR/Need/mid, когда Console `-S` отстаёт от Finalize. Это **не** `--allow-salvage` и **не** поднятие archive/live артефактов: flag должен лежать в clean workdir текущего прогона.

C++ (R01–R05): SampleState / Timeout без Success mid; сброс PostTuneResult на attempt; delay≥LateResponseWindow; analyzer sample-close-first + censored CSV; единый collector (Branch без soma side-channel). Требуется пересборка Console перед cold PASS.

## Запуск и артефакты

Текущий orchestrator: [scripts/posttune_verify.py](https://github.com/aicommunity/Nmsdk-Bin/blob/e0036af9665e0b5250a1ef0f0944a3adca61156f/Configs/SpikeSamples/StructTrain/scripts/posttune_verify.py). По умолчанию **не** меняет EXP_* archive — работает в `_repro/runs/<case>_*_work`.

Console/gates используют Linux-путь Bin/Platform/Linux/NeuroModelerConsole через repro_cold_lib.NM. Нужна пересборка именно используемого runtime и сохранение его manifest.

Исторические времена Train: Branch25 320, Asym25 160, Branch100Keep 640, Search 2400, Asym50 **640** (D2: 320 оставлял Need=1 без Train flag), Phase6 900 модельных секунд. Увеличение времени допускается как отдельный зафиксированный override, а не скрытая смена протокола. Provenance: `weights_identity.tipr_sha256` + `params_source` ∈ {`nm_save`,`flag_flush`,`none`}.

Логи: Train/run_posttune_verify.log и Test/run_gate.log. Runtime debug/live исключены .gitignore; необходимые доказательства сохраняются явно в run-bundle. Политика ограничений logs/deadline должна соответствовать используемым скриптам, а не старому универсальному порогу.

## Разные типы приёмки

- Gold/inherited weights — контроль уже существующего состояния (**не** доказывает SoftCold).
- Cold calibration-quality (SoftCold) — новое обучение и свежий same-Matrix mid/gate при полной provenance.
- Search reverted PASS — работоспособность fallback; улучшение поиска требует положительного сравнения с собственным snapshot.
- Phase6 CASES ожидает 10000010: это regression-pass с одним foil FP. Строгая избирательность 10000000 оценивается отдельно.

В реестре: колонки **Working** / **SoftCold** / **SoftColdDetail** ([PROTOCOL_WORKING_VS_LASTCHECK.ru.md](../../../../Docs/Audit/TimeLearner-2026-09-26-review/evidence/PROTOCOL_WORKING_VS_LASTCHECK.ru.md)). SoftCold workdir может задавать `ProjectAutoSaveModelTimeInterval` (модельные секунды) для периодического Save во время Train — см. [MODEL_TIME_AUTOSAVE.ru.md](../../../../Docs/Audit/TimeLearner-2026-09-26-review/evidence/MODEL_TIME_AUTOSAVE.ru.md).

Gold thresholds и допуск ±5% — сравнительный исторический ориентир при сопоставимом протоколе, а не универсальный признак правильности новых весов. Branch25 ≈.0718 и Branch100 ≈.00718 не следует смешивать.

## Историческая матрица прежнего протокола

Таблица ниже сохранена из предыдущей версии документа как запись заявлений прежнего среза. Она не означает текущий PASS и не заменяет новые требования. Историческое условие V5b «TipR≠keep» заменено выше сравнением с собственным snapshot. PHASE12 содержит 12 VALIDATED (в том числе две LtzCal-копии) и 20 VALIDATED_CLONE, а не 32 независимых cold-обучения.

| # | Клон | TipR mode | Ожидание | Исторически заявленный результат |
|---|------|-----------|----------|--------|
| V1 | `SelectivityBranch/EXP_br_span25_packA_gen_C1e9_posttune` | 1 CanonRmin | TipR `2e7×3+8.6e7`; mid≈gold Test `0.0718` (±5%); fires 8/8; Need→0 | **PASS** fires `10000000` mid≈0.07180 |
| V2 | `…/EXP_br_span25_packA_gen_C1e9_posttune_off` | OFF → CalibrateLtz | Need→0; путь ScaleTipR (TipR ≠ канон допустим); gate с Python tiprmin OK | **PASS** fires `10000000` mid≈0.0163 |
| V3 | `SelectivityAsymRm/EXP_span25ms_packA_gen_posttune` | 2 FlatLastR | TipR `8.6e7×4`; mid≈gold `0.03759`; 8/8 | **PASS** mid≈0.037589 fires `10000000` |
| V4 | `SelectivityAsymRm/EXP_span50ms_packA_gen_posttune` | 1 CanonRmin | TipR Canon; **cpp** mid ±5% к `0.011759`; fires `10000000` | **PASS** mid≈0.011646 `mid_source=cpp` |
| V5 | `…/EXP_br_span100_…_posttune_keep` | 3 KeepDone | TipR snapshot; cpp mid; fires `10000000` | **PASS** mid≈0.00718 |
| V5b | `…/EXP_br_span100_…_posttune_search` | 4 SearchSynthetic | **полный Train** mode=4, `SearchIters=12`, `AutoScaleIterationGap=1`; trial BestTips + free-run reject; TipR≠keep **или** `search_reverted=1`; cpp mid; fires **строго** `10000000` | **PASS** TipR search `search_reverted=1` (Train silent); mid≈0.00714; fires `10000000` |
| V6 | `SelectivityPhaseA/Phase6/EXP_480_gen_posttune` | 1 CanonRmin | TipR Canon; **cpp** mid ±5% к tiprmin `0.016894`; fires `10000010` | **PASS** mid≈0.016896 `mid_source=cpp` |
