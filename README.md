# Ahmet Furkan Asiler

Computer Engineering @ Ankara University. I work on AI and low-level systems: models small enough for microcontrollers, and the memory layout that makes them fit.

**Internship work** (private, each built single-handedly)

- **Water from satellite** (TÜBİTAK 1007): AI that watches reservoirs from space. A U-Net (ResNet34, 9 input bands) finds the water surface, and XGBoost models estimate turbidity and chlorophyll-a pixel by pixel, on top of reservoir area, level and volume from Sentinel-2. **Result:** water surface IoU 0.858 on the SWED benchmark, MAPE 9.67% and R² 0.855 on 7 reservoirs in Turkey, turbidity R² 0.81 on the test set.
- **Call-center analytics**: turns raw call audio into customer emotion, purchase decision and agent fraud signals. One shared BERTurk backbone with small task heads does the work people would throw an LLM at. **Result:** on par with Gemma 2/3 and Llama 3 at 3x the speed, with 92 of 96 scripted fraud dialogues classified correctly and 0.80 emotion F1. A better speech model also cut word error rate from 14.7% to 11.1%.
- **Tire-sidewall OCR**: black text on black rubber, solved end to end. Reads brand, size, DOT code and more from tire photos with a custom tiling strategy over CRAFT + PaddleOCR, GPU-accelerated with TensorRT and ONNX.

**Projects**

- [afalloc](https://github.com/afasiler/afalloc): memory allocators in C, written from scratch, that beat the standard library on real silicon. **Result:** on an STM32F411, alloc takes 36 cycles and free 40 (newlib-nano: 86-90 and 52-67), worst alloc 55 vs 266, with zero header bytes per block. The test suite caught 53 of 56 deliberately injected bugs, and the other 3 were provably harmless.
- [minecraft-hypixel-trading-model](https://github.com/afasiler/minecraft-hypixel-trading-model): a live market data pipeline on a real order-book economy, built to feed an RL trading agent (in development). **Result:** 26 items sampled every minute in production, with storage cut about 90x, from 18 GB to 200 MB a year.

**Private projects**

- **tank-cascade**: computer vision squeezed into a microcontroller (STM32F411, 128 KB RAM, 96 MHz). An RL agent picks where to look and a 5.4k-parameter classifier decides. **Result:** 18-19 fps on the board, bit-exact with its Python reference, finding about half of the tank cells. Now being rebuilt.
- **RV1103 thermal pipeline**: bare C from camera to NPU on a tiny Luckfox Pico, with V4L2 capture and RKNN inference code. Memory comes from an arena allocator based on my [afalloc](https://github.com/afasiler/afalloc), with zero `malloc` calls.
- **Flight controller**: my own flight controller, bare-metal C on an STM32F411 with no vendor HAL between me and the hardware, paired with a MuJoCo quadcopter simulation for hardware-in-the-loop and RL experiments.
- **Crop mapping**: a pixel-wise transformer that names the crop in each field from a season of Sentinel-2 images, with a live demo. **Result:** 90.7% accuracy on clean labels (87.5% on all labels) across 27,000+ fields in regions it never saw, from Spain to Bulgaria to California.
- **Thermal gun and human detection**: pushing ETH-PBL's TinyissimoYOLO, an object detector small enough for microcontrollers, to spot guns and people in thermal images.

**Stack:** C, Python, Java, SQL, PyTorch
