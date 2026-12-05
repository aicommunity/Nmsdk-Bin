> Обновление05.12.2026: команды исторических кампаний ниже сохранены как описание исходного протокола. Удалённые исполняемые исходники доступны в Git Bin `20c044f86286f101f344d3c42b78b6558f105508` по прежним путям; это снимок для извлечения, а не утверждение о коде конкретного прогона. Новые TimeLearner-опыты запускаются из корневого `Scripts/StructTrain/TimeLearner`. Исходные результаты и числовые таблицы не пересчитаны.

# TimeLearner tools migration

The Branch dynamics analyzer and its tests have moved to the root repository.
Run from the root checkout:

```text
python -m Scripts.StructTrain.TimeLearner analyze /path/TimeLearnerTrainingDynamics.log --format branch-dynamics --time-step-hz 2000 --output NEW-summary.json
```

No executable wrapper remains in Bin. This is descriptive schema-1 Branch
telemetry analysis; it proves neither complete experiment observations nor
classification, and its local gain estimate is not a whole-model stability proof.
Use the actual model frequency and envelope. Existing outputs are not replaced.

[Migration sources, checks and limits](../../../../../Docs/StructTrain/TimeLearner/BranchDynamicsMigration.ru.md).
The remaining tools in this directory still require separate migration/review.

Four historical AsymRm leaf tools were retired on23.11.2026: `compare_l_target.py`,
`done_fingerprint.py`, `verify_pattern_span.py`, `verify_element_params.py`.
Their original sources are in Bin commit `8cb6dba07b30432272984c8ce3136b48ad06f064`,
under `Configs/SpikeSamples/StructTrain/SelectivityAsymRm/scripts/`.
No wrapper is retained. Models, configurations, measurements and historical
criteria are unchanged. The remaining eleven AsymRm tools and their shared matrix callers were retired
as one38-file dependency group on03.12.2026. Other analysis tools still require
review; this is not full migration acceptance.

## Retired legacy matrix dependency group (03.12.2026)

The eleven AsymRm analyzers, their five direct callers and the recursive
legacy matrix/campaign/report/test callers have left the current tree.
Do not launch a current experiment through their historical commands.
No wrapper or executable copy remains at these38 paths.

Sources can be read from Bin commit
`e0036af9665e0b5250a1ef0f0944a3adca61156f` at their original paths.
The root `Docs/StructTrain/TimeLearner/script_migration.json` records every
path, blob, byte count and SHA256; the companion
`AsymRm38DependencyRetirement-20261203.ru.md` explains scope and limits.

The existing matrix.json, experiment configurations, generated snapshots,
models, observations and historical reports are preserved. The333-case
registry describes its own snapshot and is not an implicit new campaign.
Run current work from the root package `Scripts/StructTrain/TimeLearner`
with declared native training/evaluation jobs and complete observations.
A historical result is interpreted using its original version and protocol;
retiring these tools does not invalidate August's visual4/8–6/8 observations.
