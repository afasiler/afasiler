# Ahmet Furkan Asiler

Computer Engineering @ Ankara University. I work on AI and low-level systems: models small enough for microcontrollers, and the memory layout that makes them fit.

**Internship work** (private, each built single-handedly)

- **Water from satellite** (TÜBİTAK 1007): reservoir area, level, volume and water quality from Sentinel-2, with a React frontend and .NET backend. **Result:** MAPE 9.67% and R² 0.855 on 7 reservoirs in Turkey.
- **Call-center analytics**: turns call recordings into customer emotion, purchase decision and agent fraud signals with Whisper and BERTurk. **Result:** moving to a better speech model cut word error rate from 14.7% to 11.1%.
- **Tire-sidewall OCR**: an end-to-end pipeline that reads brand, size, DOT code and more from tire photos (CRAFT + PaddleOCR), GPU-accelerated with TensorRT and ONNX.

**Projects**

- [afalloc](https://github.com/afasiler/afalloc): memory allocators in C, from scratch, replacing `malloc`/`free` on microcontrollers and macOS/Linux. **Result:** on an STM32F411, alloc takes 36 cycles and free 40 (newlib-nano: 86-90 and 52-67), with no per-block header.
- [minecraft-hypixel-trading-model](https://github.com/afasiler/minecraft-hypixel-trading-model): collects market data for 26 Hypixel SkyBlock items every minute to train an RL trading agent (in development). **Result:** the collector runs in production, and storage dropped from about 18 GB to 200 MB a year.
- [rv1103-model-training](https://github.com/afasiler/rv1103-model-training): trains and exports a thermal human detector (PyTorch to ONNX to RKNN) for a Luckfox Pico. **Result:** a 76k-parameter MobileNetV2 + center-point model.

**Private projects**

- **tank-cascade**: finds tanks in video frames on an STM32F411 (128 KB RAM, 96 MHz). **Result:** 18-19 fps on the board with a 5.4k-parameter classifier, finding about half of the tank cells. Now being rebuilt.
- **Thermal human detection, on-device**: the C side of the detector above, with V4L2 camera capture, its own arena allocator and RKNN NPU inference.
- **Flight controller**: my own flight controller in bare-metal C on an STM32F411, with a MuJoCo quadcopter simulation for hardware-in-the-loop and RL experiments.
- **Crop mapping**: tells which of six crops grows in each field from Sentinel-2 images, with a live demo. **Result:** 90.7% accuracy on clean labels in regions the model never saw (87.5% on all labels).
- **Thermal gun and human detection**: fine-tuning ETH-PBL's TinyissimoYOLO, a tiny object detector for microcontrollers, on thermal images.

**Stack:** C, Python, Java, SQL, PyTorch
