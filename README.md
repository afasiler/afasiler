# Ahmet Furkan Asiler

Computer Engineering @ Ankara University. I work on AI and low-level systems: models small enough for microcontrollers, and the memory layout that makes them fit.

**Projects**

- [afalloc](https://github.com/afasiler/afalloc): memory allocators in C, from scratch, replacing `malloc`/`free` on microcontrollers and macOS/Linux. **Result:** on an STM32F411, alloc takes 36 cycles and free 40 (newlib-nano: 86-90 and 52-67), with no per-block header.
- [radar-system](https://github.com/afasiler/radar-system): full-stack flight tracker. A Python/FastAPI physics engine flies the routes, PostGIS stores the telemetry and a React/Leaflet frontend shows it live, with history rewind. **Result:** smooth 60 FPS movement from 2-second updates.
- [minecraft-hypixel-trading-model](https://github.com/afasiler/minecraft-hypixel-trading-model): collects market data for 26 Hypixel SkyBlock items every minute to train an RL trading agent (in development). **Result:** the collector runs in production, and storage dropped from about 18 GB to 200 MB a year.
- [rv1103-model-training](https://github.com/afasiler/rv1103-model-training): trains and exports a thermal human detector (PyTorch to ONNX to RKNN) for a Luckfox Pico. **Result:** a 76k-parameter MobileNetV2 + center-point model.
- [audiometer-system](https://github.com/afasiler/audiometer-system): JavaFX desktop app for hearing tests (Hughson-Westlake), talking to the hardware over serial. A multidisciplinary team project.

**Private projects**

- **tank-cascade**: finds tanks in video frames on an STM32F411 (128 KB RAM, 96 MHz). **Result:** 18-19 fps on the board with a 5.4k-parameter classifier, finding about half of the tank cells. Now being rebuilt.
- **Thermal human detection, on-device**: the C side of the detector above, with V4L2 camera capture, its own arena allocator and RKNN NPU inference.
- **Drone flight sim**: a MuJoCo quadcopter simulation paired with bare-metal STM32F411 firmware, for hardware-in-the-loop and RL experiments.
- **Crop mapping**: tells which of six crops grows in each field from Sentinel-2 images, with a live demo. **Result:** 90.7% accuracy on clean labels in regions the model never saw (87.5% on all labels).
- **Water from satellite** (internship, TÜBİTAK 1007): reservoir area, level, volume and water quality from Sentinel-2, with a React frontend and .NET backend. **Result:** MAPE 9.67% and R² 0.855 on 7 reservoirs in Turkey.
- **Call-center analytics** (internship): turns call recordings into customer emotion, purchase decision and agent fraud signals with Whisper and BERTurk. **Result:** moving to a better speech model cut word error rate from 14.7% to 11.1%.
- **Tire-sidewall OCR**: reads brand, size and DOT code from tire photos (CRAFT + PaddleOCR). **Result:** 18% better accuracy from CLAHE preprocessing, at almost no speed cost.

**Stack:** C, Python, Java, SQL, PyTorch
