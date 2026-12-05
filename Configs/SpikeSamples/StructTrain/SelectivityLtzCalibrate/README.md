> Обновление05.12.2026: команды исторических кампаний ниже сохранены как описание исходного протокола. Удалённые исполняемые исходники доступны в Git Bin `20c044f86286f101f344d3c42b78b6558f105508` по прежним путям; это снимок для извлечения, а не утверждение о коде конкретного прогона. Новые TimeLearner-опыты запускаются из корневого `Scripts/StructTrain/TimeLearner`. Исходные результаты и числовые таблицы не пересчитаны.

# Historical LTZ campaign: launcher retirement

On 2026-12-01 the remaining `verify_pattern_span.py` copy was retired too.
It is byte-identical to the already retired FastSpan/AsymRm helper. No
executable caller remains in the reviewed Bin/root trees. The exact source is
available from Bin commit `402867ffcf2b9d6fc145bbe5e16f016e15269054` at
`Configs/SpikeSamples/StructTrain/SelectivityLtzCalibrate/scripts/verify_pattern_span.py`.
Its Git blob and SHA256 are recorded in the root migration manifest. It is not
retained as a wrapper. Native observation/preflight checks in the root package
remain the path for new experiments; a historical span check is not evidence
of complete observations or correct classification. This closes only this
addressed copy; the remaining tools below still require their own migration.

Sixteen campaign setup/run/reset helpers and the regression verifier are retired
from the current tree. Their exact sources remain in Bin commit
`fc67a3b0958e8becdfbe1cd3f0e4e054d966d54f`; the root
`Docs/StructTrain/TimeLearner/script_migration.json` records every path/blob.
Configurations, models, primary data and old scientific observations are retained.

New experiments use the root `Scripts/StructTrain/TimeLearner` package with
capability preflight and native model transport. This does not claim a drop-in
scientific equivalent of every old LTZ scenario. The shared `copy_config.sh` /
`copy_config_branch.sh` still have historical external callers and remain pending
with the other Python analysis tools. This is a partial migration.

