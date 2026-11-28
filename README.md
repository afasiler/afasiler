# Ahmet Furkan Asiler

Computer Engineering @ Ankara University. I work on AI and low-level systems: models small enough for microcontrollers, and the memory layout that makes them fit.

**Projects**

- [afalloc](https://github.com/afasiler/afalloc): memory allocators in C, from scratch. Its pool allocator for MCUs takes 36 cycles per alloc on an STM32F411 (newlib-nano `malloc`: 86-90) with no per-block header. It also has a hardened general-purpose allocator for macOS/Linux.
- **tank-cascade** (private): tank detection in video on an STM32F411 (128 KB RAM, 96 MHz). A small RL agent picks the image blocks worth checking and a 5k-parameter classifier checks them. It ran on the board at 15-19 fps and is now being rebuilt.
- **Thermal human detection** (private): runs on a Luckfox Pico (RV1103). It does V4L2 capture with its own arena allocator and runs RKNN NPU inference, using a MobileNetV2 + center-point model trained and quantized on the host.
- **Water from satellite** (private, internship, TÜBİTAK 1007): reservoir area, level and volume from Sentinel-2 with a U-Net, plus chlorophyll-a and turbidity models, served live behind a web platform.
- **Crop mapping** (private): SAM segments the fields and a model classifies six crops from Sentinel-2. Comes with a live demo.
- **Call-center analytics** (private, internship): diarization and Whisper feed one BERTurk backbone with heads for customer emotion, purchase decision and agent fraud.

Smaller: tire-sidewall OCR, [radar-system](https://github.com/afasiler/radar-system) (real-time flight tracker), a Hypixel SkyBlock market data pipeline with an RL trader.

**Stack:** C, Python, Java, SQL, PyTorch
