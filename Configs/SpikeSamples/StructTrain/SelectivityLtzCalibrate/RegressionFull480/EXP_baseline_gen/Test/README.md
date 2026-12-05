> Обновление05.12.2026: команды исторических кампаний ниже сохранены как описание исходного протокола. Удалённые исполняемые исходники доступны в Git Bin `20c044f86286f101f344d3c42b78b6558f105508` по прежним путям; это снимок для извлечения, а не утверждение о коде конкретного прогона. Новые TimeLearner-опыты запускаются из корневого `Scripts/StructTrain/TimeLearner`. Исходные результаты и числовые таблицы не пересчитаны.

## EXP00_baseline_autothr — Test (селективность, 8 trials)

**Путь:** `Bin/Configs/SpikeSamples/StructTrain/SelectivityPresynapticInhib/EXP00_baseline_autothr/Test`  
**Статус:** экспериментальный конфиг StructTrain / SelectivityPresynapticInhib

### Назначение

Проверяет обученный нейрон на наборе из 8 стимулов (`SelectivityLog/results.csv`).
Веса синхронизируются из Train (`copy_config.sh sync`).

Вариант с включённым `AutoCalibrateFixedLTZThreshold` (исторический batch / follow-up).

### Параметры нейрона

- **NeuronClassName:** `NSPNeuronGen`
- **k (PSI):** нет (baseline без Preinh)
- **Autothr:** `AutoCalibrateFixedLTZThreshold=1`, mode=`gap_fraction`, fraction=`0.85`, clamp ≈`[0.0115, 0.05]`
- **Cold train (типично):** `IsNeedToTrain=1`, `ResetToUntrainedState=1`, `StructureBuildMode=1`, стартовые L=`[1,1,1,1]`

### Структура модели

```mermaid
flowchart TD
  ds[NDataset / стимул] --> tip[Tip ExcSynapse PSI]
  tip --> cable[Dendrite cable]
  cable --> soma[Soma membranes]
  soma --> ltz[LTZone]
  ltz --> out[Output spike]
  learner[NNeuronTimeLearner] --> tip
  learner --> cable
```

### Эксперимент

1. Обучение структуры на целевом паттерне (sync длин + нормализация амплитуд).
2. `EndOfLearning` → `CalibrateFixedLTZThresholdFromTraining` (`thr = min + 0.85·(max−min)` по last synced LTZ).
3. Тест: 8 trials, метрика `match` в `SelectivityLog/results.csv`.

### Watch-метрики

| Chart | Свойство | Смысл |
|---|---|---|
| Dendrite Amplitudes | `DendriteNeuronAmplitude[i]` | `DendriteN_1.SumPotential` |
| Neuron Sums | `DendriticSumPotential` | avg `SumChannelInput` каналов сомы (`≈/4`) |
| Neuron Sums | `SomaSumPotential` | avg `Output` каналов сомы |

`DendriticSumPotential ≈ mean(DendriteNeuronAmplitude[1..4]) = DendriteNeuronAmplitude[0]/4`.  
Подробнее: [корневой README серии](../../../../SelectivityPresynapticInhib/README.md).

### Использование

```bash
# после sync Train→Test:
NeuroModelerConsole -c Bin/Configs/SpikeSamples/StructTrain/SelectivityPresynapticInhib/EXP00_baseline_autothr/Test/Project.ini -s -t 20 -x
```

Родительский обзор: [`../README.md`](../../../../SelectivityPresynapticInhib/README.md).

### Связанные материалы

- [`REPORT_k_sweep.md`](../../../../SelectivityPresynapticInhib/REPORT_k_sweep.md) — сводка k-sweep
- [`REPORT_gui_autothr.md`](../../../../SelectivityPresynapticInhib/REPORT_gui_autothr.md) — GUI/autothr
- Компоненты: `Libraries/Nmsdk-PulseLib/Docs/Components/NNeuronTimeLearner.md`
