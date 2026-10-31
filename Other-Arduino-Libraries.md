Other Arduino libraries that provide TensorFlow Lite Micro (TFLM), from the Arduino Library Manager index and GitHub, as of 2026-10-31. Versions are the latest in the Library Manager; "last commit" is the latest commit on the default branch.

## Libraries that ship the TFLM runtime

| Library | Boards | Last commit | Notes |
|---|---|---|---|
| Arduino_TensorFlowLite ([tflite-micro-arduino-examples](https://github.com/tensorflow/tflite-micro-arduino-examples)) | mbed Nano 33 BLE | 2023-12 | Official Google package. Upstream sync disabled in March 2023, repository archived in February 2025, no longer in the Library Manager |
| [Chirale_TensorFLowLite](https://github.com/spaziochirale/Chirale_TensorFlowLite) 2.0.0 | mbed (Nano, Nicla, Portenta, Giga), ESP32 | 2024-07 | Fork of the official package, refreshed once |
| [Harvard_TinyMLx](https://github.com/tinyMLx/arduino-library) 1.2.4-Alpha | mbed_nano | 2025-12 | For the edX TinyML course and its shield; old TFLM |
| [Adafruit TensorFlow Lite](https://github.com/adafruit/Adafruit_TFLite) 1.2.5 | Adafruit SAMD51 (Arcada) | 2023-12 | Old TFLM snapshot |
| [TensorFlowLite_ESP32](https://github.com/tanakamasayuki/Arduino_TensorFlowLite_ESP32) 1.0.0 | ESP32 | 2026-07 | Deprecated; recommends the TFLM built into the ESP32 core |
| [ESP_TF](https://github.com/Nickjgniklu/ESP_TF) 2.1.1 | ESP32 | 2026-09 | With ESP-NN; actively maintained |
| [tflm_esp32](https://github.com/eloquentarduino/tflm_esp32) 2.0.0 | ESP32 | 2024-07 | Runtime for EloquentTinyML |
| [tflm_cortexm](https://github.com/eloquentarduino/tflm_cortexm) 1.0.0 | Cortex-M | 2023-12 | Runtime for EloquentTinyML |
| [tensorflow-runtime-universal](https://github.com/salernosimone/tensorflow-runtime-universal-arduino) 1.0.0 | Cortex-M, ESP32 | 2025-04 | One runtime for both architectures, by the EloquentTinyML author |
| [MicroTFLite](https://github.com/johnosbb/MicroTFLite) 1.0.4 | ESP32, mbed | 2025-01 | Runtime with a simplified API |
| [EdgeNeuron](https://github.com/ConsentiumIoT/EdgeNeuron) 1.2.3 | ESP32 | 2025-08 | Runtime with a simplified API |
| [esp-tflite-micro](https://github.com/espressif/esp-tflite-micro) | ESP32 | 2026-09 | From Espressif, precompiled with ESP-NN and built into the Arduino ESP32 core (not a separate library), see [ESP32](ESP32) |

## Wrappers

These provide a simplified API and need one of the runtimes above:

| Library | Runtime | Last commit |
|---|---|---|
| [EloquentTinyML](https://github.com/eloquentarduino/EloquentTinyML) 3.0.1 | tflm_esp32 or tflm_cortexm | 2024-07 |
| [ArduTFLite](https://github.com/spaziochirale/ArduTFLite) 1.0.2 | Chirale_TensorFLowLite | 2024-07 |

## Not TFLM

These show up when searching for TensorFlow or TinyML in the Library Manager, but do not provide TFLM:

- Own inference engines: [AIfES for Arduino](https://github.com/Fraunhofer-IMS/AIfES_for_Arduino), [MicroFlow](https://github.com/Bobingstern/MicroFlow)
- Single applications: AudioCompass, PILOT_KWS, SEFR
- Course companions: IISc_EdgeAI, tinyml4all

## Compared to this library

- Apart from Adafruit's board-specific package, every library above is limited to ESP32 and/or Arm mbed boards. This library builds on any core with C++17, see [Supported Platforms](Supported-Platforms).
- None of them follows upstream automatically. This library is regenerated weekly from tflite-micro `main`, see [Generating the Library](Generating-the-Library).
- On ESP32, the TFLM built into the core (with ESP-NN) is usually the better choice, see [ESP32](ESP32).
