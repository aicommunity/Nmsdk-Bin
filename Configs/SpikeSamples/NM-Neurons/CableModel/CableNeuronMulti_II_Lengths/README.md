## Длина дендрита и распространение сигнала · серия II

<!-- begin-neuron-lab -->
Чем дальше источник от места наблюдения, тем большее значение имеют потери и перезарядка мембраны вдоль пути. На графиках можно сопоставить амплитуду и положение максимума. В этой серии несколько вариантов получают сигнал от общего источника.

## Условия контрольного расчёта

Конфигурация **CableNeuronMulti_II_Lengths**. Запись после сброса охватывает 200 мс при частоте 2000 Гц (400 тактов). Число компонентов с учётом вложенных — 55, число связей — 45.

Входы для проверки — PGenerator.Output. Источник чисел ниже — контроль текущей версии NeuroModeler. Экстремумы даны по записанным отсчётам без интерполяции.

| Выход | Минимум | Максимум | Время пика, мс |
|---|---:|---:|---:|
| CableNeuron.LTZone.OutputPotential | -0.0746701578 | 11.5245705 | 2 |
| CableNeuron2.LTZone.OutputPotential | -0.112032984 | 17.3218587 | 2 |
| CableNeuron3.LTZone.OutputPotential | -0.159545674 | 34.7137209 | 2 |

Время максимума относится к первому достижению наибольшего значения. У постоянного сигнала это первый отсчёт. Задержку разряда можно определить по фронтам входного и выходного импульсов.

<!-- end-neuron-lab -->

**Путь:** `Bin/Configs/SpikeSamples/NM-Neurons/CableModel/CableNeuronMulti_II_Lengths`
**Статус валидации:** VALID (см. `Reports/SpikeSamples-Validation-Report.md`)

### Назначение конфигурации

Эта конфигурация демонстрирует **влияние длины дендритов на распространение сигнала** в многокомпартментной кабельной модели CSNM (вариант II). Конфигурация является альтернативным вариантом `CableNeuronMulti_Lengths` с различными параметрами или структурой нейронов.

Согласно [2] и `CSNM-Models.md`, длина дендритов влияет на задержку и затухание сигнала при распространении от синапса к соме. Данная конфигурация позволяет количественно изучить эти эффекты с параметрами варианта II.

### Структура модели

Конфигурация содержит несколько кабельных нейронов с различной длиной дендритов (вариант II):

```mermaid
flowchart TD
    Generator[PGenerator<br/>NPGenerator<br/>5 Гц] --> CableNeuron[CableNeuron<br/>NPulseNeuronCableMulti<br/>Длина 1]
    Generator --> CableNeuron2[CableNeuron2<br/>NPulseNeuronCableMulti<br/>Длина 2]
    Generator --> CableNeuron3[CableNeuron3<br/>NPulseNeuronCableMulti<br/>Длина 3]
    Generator --> CableNeuron4[CableNeuron4<br/>NPulseNeuronCableMulti<br/>Длина 4]
    Generator --> CableNeuron5[CableNeuron5<br/>NPulseNeuronCableMulti<br/>Длина 5]
    Generator --> CableNeuron6[CableNeuron6<br/>NPulseNeuronCableMulti<br/>Длина 6]
    Generator --> CableNeuron7[CableNeuron7<br/>NPulseNeuronCableMulti<br/>Длина 7]
    Generator --> CableNeuron8[CableNeuron8<br/>NPulseNeuronCableMulti<br/>Длина 8]
    Generator --> CableNeuron9[CableNeuron9<br/>NPulseNeuronCableMulti<br/>Длина 9]
```

### Отличия от базовой версии

Данная конфигурация является вариантом II базовой конфигурации `CableNeuronMulti_Lengths`. Отличия могут включать:
- Различные параметры длины дендритов
- Различные параметры кабельного уравнения
- Различную структуру нейронов

### Связанные материалы

- Теория и функциональное описание:
  - [`Bin/Docs/SpikeSamples/CSNM-Models.md`](../../../../../Docs/SpikeSamples/CSNM-Models.md) — модели кабельных нейронов CSNM
- Описание конфигурации:
  - `Description.rtf` — подробное описание конфигурации (в формате RTF)
- Связанные конфигурации:
  - `CableNeuronMulti_Lengths` — базовая версия
  - `CableNeuronMulti_II_Diameters` — влияние диаметра (вариант II)

## Литература

1. Bakhshiev A. V., Demcheva A. A. Compartmental spiking neuron model CSNM // Izvestiya VUZ. Applied Nonlinear Dynamics, 2022, vol. 30, iss. 3, pp. 299-310. [DOI](https://doi.org/10.18500/0869-6632-2022-30-3-299-310)

2. Демчева А.А. Разработка сегментной спайковой модели нейрона на основе кабельной теории для нейроморфных систем: выпускная квалификационная работа магистра. 2023. [онлайн](https://doi.org/10.18720/SPBPU/3/2023/vr/vr23-5657)
