# DSP on smoke-detector sensor data

Filtering and spectral analysis of the temperature channel from an IoT smoke-detection dataset, with a synthetic signal whose true shape is known so the filters can be scored honestly.

Academic digital-signal-processing project. One notebook, one cell.

## What the code does

**Load.** Reads `smoke_detection_iot.csv` (the IoT smoke-detection dataset from Kaggle), drops the unnamed index column, parses `UTC`, and takes `Temperature[C]` as the signal to process.

**Synthetic ground truth.** Because real sensor data has no clean reference, the notebook builds one: `2·sin(2π·0.5·t) + 0.5·sin(2π·3·t)` over the same number of samples, plus Gaussian noise with σ = 0.5 and seed 42. The clean synthetic signal is known exactly, so mean squared error against it is a real measurement of how well each filter recovers a signal.

**Real-data version.** For the real series the notebook adds its own noise and defines a 50-sample rolling mean as the "clean approximation". That is an approximation, not truth, and the notebook labels it that way.

**Five filters**, all written by hand except the Butterworth:
- moving average, window 20
- exponential smoothing, α = 0.2
- first-order IIR low-pass, α = 0.1
- 3rd-order Butterworth with normalized cutoff 0.05, applied with `filtfilt` for zero phase
- scalar Kalman filter, Q = 1e-5, R = 0.01

**Analysis.** MSE for every filter against the synthetic truth and against the real-data approximation, plus plots of clean vs noisy vs filtered signals, and a Welch power spectral density comparison on a log scale that shows what each filter does to the 3 Hz component.

## Results

From the notebook's own output:

| Filter | MSE vs synthetic truth | MSE vs real-data approximation |
| --- | --- | --- |
| Kalman | 0.005544 | 0.076247 |
| Butterworth | 0.011298 | 0.948867 |
| Moving average | 0.012974 | 0.527953 |
| IIR low-pass | 0.013571 | 0.472419 |
| Exponential smoothing | 0.028245 | 0.835313 |

The Kalman filter wins on both, and the Butterworth is second on the synthetic signal. The real-data column needs care: it measures distance from a rolling mean, not from a true signal, so the Butterworth's high value there says more about how the metric is defined than about the filter.

## Files

| File | What it is |
| --- | --- |
| `dsp_smoke_detection.ipynb` | The analysis notebook with outputs and plots |

## Running it

Upload `smoke_detection_iot.csv` to Colab and run the single cell. Needs pandas, numpy, scipy, matplotlib, scikit-learn.

## Notes and limits

- Only one sensor channel (`Temperature[C]`) is processed; the dataset's other sensors (humidity, TVOC, eCO2, PM2.5, smoke concentration) are not used.
- The whole notebook is one cell, so nothing is reusable as a function.
- The "real" ground truth is a rolling mean, which lags and smooths the signal, so the real-data MSE column is indicative only.

---

**بالعربي:** مشروع معالجة إشارات رقمية على بيانات حساس دخان (IoT). النوتبوك بيقرأ عمود الحرارة `Temperature[C]` من ملف `smoke_detection_iot.csv`، وبيبني إشارة صناعية معروفة (موجة 0.5 هرتز + موجة 3 هرتز + ضوضاء) عشان يقدر يقيس كفاءة الفلاتر بـ MSE مقابل الحقيقة المعروفة. بعد كده بيطبق خمس فلاتر: moving average وexponential smoothing وIIR low-pass وButterworth من الدرجة الثالثة وKalman filter، وبيقارن بينهم بـ MSE ورسم الطيف بـ Welch PSD. النتيجة: Kalman الأفضل في الحالتين (MSE 0.005544 مقابل الإشارة الصناعية)، وبعده Butterworth (0.011298). لكن عمود البيانات الحقيقية مش حقيقة معروفة، هو مقارنة بمتوسط متحرك، فلازم يتقرأ بحذر.
