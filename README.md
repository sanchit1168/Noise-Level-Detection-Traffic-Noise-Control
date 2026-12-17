<div align="center">

# 🔊 Noise Level Detection and Traffic Noise Control

**A threshold-based audio monitoring prototype, with a proposed roadside honking-reduction application**

Python · Tkinter · sounddevice · NumPy · Matplotlib

*B.Tech ECE, Galgotias University, 2023-2027*

</div>

---

## Overview

Repeated honking at road intersections adds avoidable noise. The idea behind this project is to place an acoustic monitoring unit near a traffic signal, detect when sound goes past a configured limit, and trigger an approved awareness or enforcement response.

This repository holds the project report and the plan for it. What is built today is a **desktop software prototype** that demonstrates the core loop: live microphone input, threshold comparison, live graph and event response.

## What is implemented and what is not

| | Status |
|---|---|
| Live microphone capture | ✅ Implemented |
| Current / max / min readout | ✅ Implemented |
| Live rolling graph with threshold line | ✅ Implemented |
| Threshold set by text field or slider (0 to 100) | ✅ Implemented |
| Stop monitoring when the threshold is exceeded | ✅ Implemented |
| Calibrated dB SPL measurement | ❌ Not yet |
| Horn recognition | ❌ Not yet |
| Traffic-signal integration | 📝 Proposed only |
| Field trials | ❌ None done |

> ⚠️ **The reading is a relative level, not calibrated decibels.** The code computes `np.linalg.norm(indata) * 10`. The "dB" labels in the interface are provisional and must not be read as certified measurements. No accuracy or noise-reduction results are claimed.

## Architecture of the prototype

<p align="center">
  <img src="docs/images/prototype-architecture.png" width="850" alt="Data flow: microphone, sounddevice, callback, rolling list, threshold comparison, plot and labels">
</p>

Input is microphone audio. Processing is a block-level norm calculation and threshold comparison. Output is the GUI readings, graph, status message and the stop action.

## How it works

1. The user sets a threshold with the text field or the slider.
2. **Start** validates the threshold, resets the session min and max, and opens a `sounddevice.InputStream`.
3. For every audio block the callback computes the scaled Euclidean norm and appends it to a rolling list (latest 100 values kept).
4. Current, max and min labels update; the graph redraws every 100 ms with a red dashed threshold line.
5. If a value exceeds the threshold, the status changes and the stream is stopped.
6. **Stop** ends a session manually; **Clear Plot** resets data and statistics.

### Program modules

| Function | Role |
|---|---|
| `__init__` | Builds the window, controls, labels, figure and state |
| `update_threshold` | Copies the slider value into the entry (2 decimals) |
| `validate_threshold` | Converts entry text to a float, shows an error if invalid |
| `start_recording` | Validates, resets extrema, defines the callback, opens the stream, starts refresh and the worker thread |
| `run_recording` | Keeps the input stream context alive |
| `stop_recording` | Stops and closes the stream, restores button states |
| `update_plot` | Redraws recent readings and the threshold line |
| `clear_plot` | Clears stored data and resets the displays |

## Proposed roadside deployment

<p align="center">
  <img src="docs/images/proposed-roadside-model.png" width="850" alt="Proposed pipeline: calibrated microphone, signal processing and horn classification, event logging, authorised traffic-controller interface, awareness or approved response">
</p>

**Not part of the submitted implementation.** A real deployment would need a calibrated measurement microphone, a weatherproof enclosure, a processing unit, stable power, and a safety-approved interface to an authorised traffic controller. The response must not compromise traffic safety.

## Known limitations

- Relative amplitude, not dB SPL (needs RMS, a log conversion and microphone calibration).
- The norm grows with block size, so readings depend on the audio configuration.
- No horn recognition: sirens, shouting or engines can trigger it equally.
- The audio callback touches Tkinter widgets and stops its own stream. A thread-safe queue is the robust fix.
- The threshold is captured at session start, while the graph reads the entry field again, so the two can differ if changed mid-session.
- Only the last 100 readings are kept, with no timestamped log or export.

## Testing plan

The report lists these tests; **no results have been recorded yet**.

- **Functional:** valid and invalid threshold, slider sync, manual stop, clear plot, trigger by a loud sound.
- **Measurement:** compare against a calibrated sound-level meter at several levels, distances and microphones.
- **Robustness:** no microphone, device unplugged, threshold changed mid-run, repeated Start presses.

## Roadmap

- [ ] Add the Python source to `src/`
- [ ] Replace the norm with RMS and a calibrated dB conversion
- [ ] Thread-safe GUI updates through a queue
- [ ] Timestamped event logging and export
- [ ] Horn-event classification
- [ ] Outdoor testing
- [ ] Safe integration with an authorised traffic controller

## Repository layout

```
.
├── docs/
│   ├── Noise_Level_Detection_and_Traffic_Noise_Control_Report.docx
│   └── images/
├── src/                 Python source (to be added)
├── requirements.txt
└── README.md
```

## Getting started

Once the source is added to `src/`:

```bash
pip install -r requirements.txt
python src/<main_file>.py
```

You need Python 3, Tkinter, and a working microphone.

## Author

**Sanchit Narayan**, B.Tech ECE, Galgotias University.

## Report

[`docs/Noise_Level_Detection_and_Traffic_Noise_Control_Report.docx`](docs/Noise_Level_Detection_and_Traffic_Noise_Control_Report.docx)
