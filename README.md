# Ahmet Furkan Asiler

Computer Engineering @ Ankara University. I work on AI and low-level systems: models small enough for microcontrollers, and the memory layout that makes them fit.

**Projects**

- [afalloc](https://github.com/afasiler/afalloc): memory allocators in C, from scratch. Its pool allocator for MCUs takes 36 cycles per alloc on an STM32F411 (newlib-nano `malloc`: 86-90) with no per-block header. It also has a hardened general-purpose allocator for macOS/Linux.
- [rv1103-model-training](https://github.com/afasiler/rv1103-model-training): the host side of my thermal human detector. A MobileNetV2 + center-point model, trained in PyTorch and exported through ONNX to RKNN for a Luckfox Pico (RV1103).
- [radar-system](https://github.com/afasiler/radar-system): real-time flight tracking and simulation with a separate physics engine.
- [minecraft-hypixel-trading-model](https://github.com/afasiler/minecraft-hypixel-trading-model): a data pipeline collecting Hypixel SkyBlock Bazaar market data, with an RL trading agent in development.
- [audiometer-system](https://github.com/afasiler/audiometer-system): JavaFX clinical software for a multidisciplinary team project, talking to the hardware over serial.

**Private projects**

- **tank-cascade** (private): tank detection in video on an STM32F411 (128 KB RAM, 96 MHz). A small RL agent picks the image blocks worth checking and a 5k-parameter classifier checks them. It ran on the board at 15-19 fps and is now being rebuilt.
- **Thermal human detection, on-device**: the C pipeline on the RV1103, with V4L2 capture, its own arena allocator and RKNN NPU inference.
- **Flight controller**: bare-metal STM32F411 firmware with a MuJoCo hardware-in-the-loop sandbox.
- **Crop mapping**: SAM segments the fields and a model classifies six crops from Sentinel-2. Comes with a live demo.
- **Water from satellite** (internship, TÜBİTAK 1007): reservoir area, level and volume from Sentinel-2 with a U-Net, plus chlorophyll-a and turbidity models, served live behind a web platform.
- **Call-center analytics** (internship): diarization and Whisper feed one BERTurk backbone with heads for customer emotion, purchase decision and agent fraud.
- **Tire-sidewall OCR**

**Stack:** C, Python, Java, SQL, PyTorch
