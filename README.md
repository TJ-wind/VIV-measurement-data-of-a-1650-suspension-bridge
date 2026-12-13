# 桥梁涡振中的风速与加速度时程

[快速开始](#快速开始) · [English version](#wind-and-acceleration-time-histories-during-bridge-vortex-induced-vibration)

本数据集收录了 2010–2022 年间一座大跨度悬索桥的 **692 个候选涡激振动（VIV，简称涡振）事件**，共含 **15,698 对**十分钟风速与主梁加速度记录。每个事件单独打包为一个 ZIP 文件。[viv-data-v1](https://github.com/TJ-wind/VIV-measurement-data-of-a-1650-suspension-bridge/releases/tag/viv-data-v1) 中的 [event_index.csv](https://github.com/TJ-wind/VIV-measurement-data-of-a-1650-suspension-bridge/releases/download/viv-data-v1/event_index.csv) 列出了各事件的首末记录起始时刻、记录对数和压缩包文件名。

## 桥梁与监测背景

监测对象是一座跨海大跨度悬索桥，主跨 1,650 m，主梁采用分离式双箱梁。

<p align="center">
  <a href="figures/site-terrain.png"><img src="figures/site-terrain.png" alt="桥址卫星图，沿桥轴标出主跨四分之一、二分之一和四分之三处" width="480"></a><br>
  <em>图 1　桥址地形与监测截面。橙线标出主跨的四分之一、跨中和四分之三处。</em>
</p>

### 风速传感器布置

沿主跨设四分之一跨、跨中和四分之三跨三个测风截面（图 2 下图）。每个截面在桥面两侧的照明灯杆上各安装一台 Young 8100 型三维超声风速仪。四分之一跨的两台仪器为 UA1 和 UA2，跨中为 UA3 和 UA4，四分之三跨为 UA5 和 UA6。每台仪器记录西向（`x`）、北向（`y`）和竖向（`z`）三个风速分量，单位为 m/s。

探头高于桥面，以减小桥面绕流对风速测量的影响。比较不同跨位的来流时，可根据观测时段的风向，在各截面选取迎风侧仪器。跨中 UA3 和 UA4 靠近主缆，其读数还可能受到主缆尾流的影响。

### 加速度传感器布置

主梁加速度在相同的三个截面测量（图 2 上图）。每个截面配置三台单向加速度计。其中两台分别安装在桥面两侧，横向相距约 30 m，测量主梁的竖向加速度。第三台测量主梁沿桥面横向的加速度。九个通道的单位均为 cm/s²。

四分之一跨的竖向通道为 AC10 和 AC12，侧向通道为 AC11。跨中的竖向通道为 AC13 和 AC15，侧向通道为 AC14。四分之三跨的竖向通道为 AC16 和 AC18，侧向通道为 AC17。

<p align="center">
  <a href="figures/monitoring-layout.png"><img src="figures/monitoring-layout.png" alt="桥梁立面及桥面平面图，标出跨径和三个截面的 AC10 至 AC18、UA1 至 UA6" width="860"></a><br>
  <em>图 2　传感器布置。立面图中的蓝色方块标出加速度监测截面，平面图中的橙色圆点标出桥面两侧的超声风速仪。</em>
</p>

## 快速开始

1. 下载或克隆 [main](https://github.com/TJ-wind/VIV-measurement-data-of-a-1650-suspension-bridge/tree/main) 分支，获取绘图脚本和依赖清单。
2. 从 [viv-data-v1](https://github.com/TJ-wind/VIV-measurement-data-of-a-1650-suspension-bridge/releases/tag/viv-data-v1) 单独下载示例压缩包 [2013_02_05_21_40_to_2013_02_06_04_00.zip](https://github.com/TJ-wind/VIV-measurement-data-of-a-1650-suspension-bridge/releases/download/viv-data-v1/2013_02_05_21_40_to_2013_02_06_04_00.zip)。
3. 将压缩包解压到仓库根目录，使 `2013_02_05_21_40_to_2013_02_06_04_00/` 与 `plot_viv_event.py` 位于同一级目录，MAT 文件直接位于该事件目录内。若已有旧版同名目录，请在新目录中解压代码和数据，以免混用。

示例含 39 对 MAT 文件，覆盖 2013-02-05 21:40 至次日 04:10（UTC+8）。目录名末尾的 `04_00` 表示最后一对十分钟记录的**起始时刻**。

在仓库根目录用 Python 3.9 或更高版本运行以下命令。脚本默认绘制 2013-02-06 00:50–01:00 的风速和加速度时程，将两张图保存到 `figures/`。

```bash
python -m pip install -r requirements.txt
python plot_viv_event.py
```

查看其中 30 秒的局部波形，或绘制完整事件，可分别运行以下命令。起点计入所选区间，终点不计入。

```bash
python plot_viv_event.py --start "2013-02-06 00:52:40" --end "2013-02-06 00:53:10" --output figures_detail
python plot_viv_event.py "2013_02_05_21_40_to_2013_02_06_04_00" --output figures_full
```

## 事件如何选取

对六个竖向加速度通道按十分钟分段，逐一检查可用通道。识别时对加速度进行 1 Hz 低通滤波。若同一通道同时满足以下四项条件，则将该时段标记为候选涡振段。

- 加速度功率谱密度（PSD）的最高峰与次高峰之比 $P_1/P_2 \ge 10$。
- 最高峰对应的频率 $f_1 \ge 0.14$ Hz。
- 由加速度均方根 $a_{\mathrm{RMS}}$ 估算的位移均方根 $d_{\mathrm{RMS}} = a_{\mathrm{RMS}}/(2\pi f_1)^2 > 1$ cm。
- 加速度绝对值的平均值小于 45 cm/s²。

合并后共得到 1,148 个候选事件，剔除 456 个核心时长不足 30 分钟的短事件，保留 692 个。

| 步骤 | 选取方法 |
| --- | --- |
| 合并候选段 | 若前一候选段的结束时刻与下一候选段的起始时刻相隔不超过 2 小时，则将两段归入同一事件。 |
| 筛选事件 | 从首个候选段开始到末个候选段结束为事件核心，包含中间的间断时段。仅保留核心时长至少为 30 分钟的事件。 |
| 提取记录 | 在事件核心前后各增加 1 小时的背景记录。这两小时计入文件总时长，不计入核心时长。 |

## 文件与通道

同一起始时刻的两个文件组成一对。每个 MATLAB v7.3 文件包含表格 `data`，首列 `time` 为绝对时间，文件名与表内时间均按 UTC+8 解释。风速和加速度可以有不同的采样率，联合分析时应按时间对齐。

| 文件后缀 | 测量列 | 单位 |
| --- | --- | --- |
| `_Windtimehistory.mat` | `UA1x`, `UA1y`, `UA1z`, …, `UA6x`, `UA6y`, `UA6z` | m/s |
| `_VIVtimehistory.mat` | `AC10`–`AC18` | cm/s² |

| 主跨截面 | 风速测点 | 桥面两侧竖向加速度 | 侧向加速度 |
| --- | --- | --- | --- |
| 1/4 跨 | UA1, UA2 | AC10, AC12 | AC11 |
| 跨中 | UA3, UA4 | AC13, AC15 | AC14 |
| 3/4 跨 | UA5, UA6 | AC16, AC18 | AC17 |

风速分量 `x` 向西，`y` 向北，`z` 为竖向。水平分量的正号表示空气流向。

## 示例

使用 `viv-data-v1` 示例压缩包中 2013-02-06 00:50–01:00 的加速度记录，AC13 和 AC15 的均方根分别为 **23.54 cm/s²** 和 **25.47 cm/s²**。以下代码对各通道的有效样本直接计算均方根，不滤波、不减去均值。

```python
from pathlib import Path
from plot_viv_event import acc_columns, example_event, read_mat

path = Path(example_event) / "2013_02_06_00_50_VIVtimehistory.mat"
acc = read_mat(path, acc_columns)
rms = acc[["AC13", "AC15"]].pow(2).mean().pow(0.5)
print(rms.round(2))
```


## 数据质量说明

- **风速零值。** 风速传感器 UA6 测点可能会出现较多连续零值，即 UA6 在部分记录中可见三个分量同时、连续归零。评估风速和湍流统计量时，应标记这类重复零值块。绘图脚本将每个风速分量中恰为零的点显示为断点，MAT 保留原值。
- **缺测与精度。** 风速和加速度均保留两位小数，缺测值记为 `NaN`。部分 50 Hz 数据按 100 Hz 时间网格存储，隔行出现的 `NaN` 是采样间隔产生的空位。统计丢包率时应排除这些空位。
- **测点选择。** UA3、UA4 邻近主缆，局部扰流会影响来流估计。


---

# Wind and acceleration time histories during bridge vortex-induced vibration

[Quick start](#quick-start) · [中文版](#桥梁涡振中的风速与加速度时程)

The dataset covers **692 candidate vortex-induced vibration (VIV) events** recorded on a long-span suspension bridge from 2010 to 2022. It contains **15,698 pairs** of ten-minute wind and girder acceleration records, with one ZIP archive per event. The [event_index.csv](https://github.com/TJ-wind/VIV-measurement-data-of-a-1650-suspension-bridge/releases/download/viv-data-v1/event_index.csv) file in [viv-data-v1](https://github.com/TJ-wind/VIV-measurement-data-of-a-1650-suspension-bridge/releases/tag/viv-data-v1) lists the start times of the first and last records, the number of record pairs and the archive filename for each event.

## Bridge and monitoring background

The monitored structure is a long-span suspension bridge over a sea channel. It has a main span of 1,650 m and a twin-box girder with a gap between the two boxes.

<p align="center">
  <a href="figures/site-terrain.png"><img src="figures/site-terrain.png" alt="Satellite view of the bridge with the quarter-span, midspan and three-quarter-span sections marked" width="480"></a><br>
  <em>Figure 1. Bridge site and monitoring sections. Orange lines mark the quarter-span, midspan and three-quarter-span sections.</em>
</p>

### Anemometer layout

Wind is measured at quarter span, midspan and three-quarter span (Figure 2, deck plan). Each section has two Young 8100 three-component ultrasonic anemometers mounted on lighting columns, one on each side of the deck. UA1 and UA2 are at quarter span, UA3 and UA4 at midspan, and UA5 and UA6 at three-quarter span. Each instrument records the westward (`x`), northward (`y`) and vertical (`z`) components of wind velocity in m/s.

The sensing heads are mounted above the deck to reduce flow interference from the deck. When comparing incoming wind at different sections, use the wind direction during the observation interval to identify the windward instrument at each section. At midspan, UA3 and UA4 are close to the main cables, and the cable wakes can affect their readings.

### Accelerometer layout

Girder acceleration is measured at the same three sections (Figure 2, elevation). Each section has three uniaxial accelerometers. Two measure vertical acceleration on opposite sides of the deck, approximately 30 m apart. The third measures lateral acceleration across the deck. All nine channels record acceleration in cm/s².

At quarter span, AC10 and AC12 measure vertical acceleration and AC11 measures lateral acceleration. At midspan, the vertical channels are AC13 and AC15, and the lateral channel is AC14. At three-quarter span, the vertical channels are AC16 and AC18, and the lateral channel is AC17.

<p align="center">
  <a href="figures/monitoring-layout.png"><img src="figures/monitoring-layout.png" alt="Bridge elevation and deck plan showing span lengths, acceleration channels AC10–AC18 and anemometers UA1–UA6" width="860"></a><br>
  <em>Figure 2. Sensor layout. Blue squares in the elevation mark the acceleration monitoring sections. Orange circles in the deck plan mark the ultrasonic anemometers on opposite sides of the deck.</em>
</p>

## Quick start

1. Download or clone the [main](https://github.com/TJ-wind/VIV-measurement-data-of-a-1650-suspension-bridge/tree/main) branch to obtain the plotting script and its requirements file.
2. Download the example archive [2013_02_05_21_40_to_2013_02_06_04_00.zip](https://github.com/TJ-wind/VIV-measurement-data-of-a-1650-suspension-bridge/releases/download/viv-data-v1/2013_02_05_21_40_to_2013_02_06_04_00.zip) separately from [viv-data-v1](https://github.com/TJ-wind/VIV-measurement-data-of-a-1650-suspension-bridge/releases/tag/viv-data-v1).
3. Extract the archive into the repository root. The folder `2013_02_05_21_40_to_2013_02_06_04_00/` should sit alongside `plot_viv_event.py` and contain the MAT files directly. If you have an older folder with the same name, use a fresh directory for the code and data to avoid mixing versions.

The 39 pairs of MAT files cover the period from 21:40 on 2013-02-05 to 04:10 the next day (UTC+8). The final `04_00` in the folder name is the **start time** of the last ten-minute record pair.

Run the following commands from the repository root with Python 3.9 or later. By default, the script plots wind and acceleration from 00:50 to 01:00 on 2013-02-06 and saves both figures to `figures/`.

```bash
python -m pip install -r requirements.txt
python plot_viv_event.py
```

To plot a 30-second excerpt or the full event, run the first or second command below, respectively. Time selections include the start time and exclude the end time.

```bash
python plot_viv_event.py --start "2013-02-06 00:52:40" --end "2013-02-06 00:53:10" --output figures_detail
python plot_viv_event.py "2013_02_05_21_40_to_2013_02_06_04_00" --output figures_full
```

## How events were selected

We divided the six vertical acceleration channels into ten-minute segments and evaluated each usable channel after low-pass filtering at 1 Hz. We flagged an interval as a candidate VIV segment if at least one channel met all four criteria below.

- The ratio of the highest to the second-highest peak in the acceleration power spectral density (PSD) was $P_1/P_2 \ge 10$.
- The frequency of the highest peak was $f_1 \ge 0.14$ Hz.
- The root-mean-square (RMS) displacement estimated from the RMS acceleration $a_{\mathrm{RMS}}$ was $d_{\mathrm{RMS}} = a_{\mathrm{RMS}}/(2\pi f_1)^2 > 1$ cm.
- The mean absolute acceleration was below 45 cm/s².

Grouping the candidate segments yielded 1,148 events. We excluded 456 events with a core duration of less than 30 minutes and retained 692.

| Step | Method |
| --- | --- |
| Group candidate segments | Assign consecutive candidates to the same event if the gap from the end of one to the start of the next is at most 2 hours. |
| Select events | The event core extends from the start of the first candidate segment to the end of the last, including any intervening gaps. Retain events with a core duration of at least 30 minutes. |
| Extract records | Include 1 hour of context before and after the core. These 2 hours count toward the total record duration and are excluded from the core duration. |

## Files and channels

A wind file and an acceleration file with the same start time form a pair. Each MATLAB v7.3 file contains a table named `data`. Its first column, `time`, contains absolute timestamps. Filenames and table timestamps use UTC+8. Wind and acceleration can have different sampling rates, so align the records by timestamp when analyzing them together.

| File suffix | Measurement columns | Unit |
| --- | --- | --- |
| `_Windtimehistory.mat` | `UA1x`, `UA1y`, `UA1z`, …, `UA6x`, `UA6y`, `UA6z` | m/s |
| `_VIVtimehistory.mat` | `AC10`–`AC18` | cm/s² |

| Main-span section | Anemometers | Vertical acceleration on opposite sides of the deck | Lateral acceleration |
| --- | --- | --- | --- |
| Quarter span | UA1, UA2 | AC10, AC12 | AC11 |
| Midspan | UA3, UA4 | AC13, AC15 | AC14 |
| Three-quarter span | UA5, UA6 | AC16, AC18 | AC17 |

The `x`, `y` and `z` wind velocity components are westward, northward and vertical, respectively. A positive horizontal component indicates flow toward the named direction.

## Example

For the interval from 00:50 to 01:00 on 2013-02-06 in the `viv-data-v1` example archive, the RMS acceleration is **23.54 cm/s² at AC13** and **25.47 cm/s² at AC15**. The code below computes the RMS from the valid samples in each channel without filtering or subtracting the mean.

```python
from pathlib import Path
from plot_viv_event import acc_columns, example_event, read_mat

path = Path(example_event) / "2013_02_06_00_50_VIVtimehistory.mat"
acc = read_mat(path, acc_columns)
rms = acc[["AC13", "AC15"]].pow(2).mean().pow(0.5)
print(rms.round(2))
```

## Data quality notes

- **Zero wind readings.** Some UA6 records contain runs of consecutive samples in which all three wind components are zero. Flag these repeated runs when calculating wind speed and turbulence statistics. The plotting script displays each exact zero in each wind component as a gap. The MAT files retain the recorded values.
- **Missing data and precision.** Wind and acceleration values are stored to two decimal places. Missing measurements are marked as `NaN`. Some 50 Hz records use a 100 Hz time grid, which leaves every other row empty. Exclude these regularly spaced `NaN` placeholders when estimating packet loss.
- **Sensor selection.** UA3 and UA4 are close to the main cables. Local flow disturbances can affect estimates of the incoming wind based on their measurements.
