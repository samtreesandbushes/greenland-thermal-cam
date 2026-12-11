# Thermal Cam Tests for Polar Research Design, Greenland

Test scripts for a low-resolution thermal camera (the MLX90640, 32×24 pixels) on a single-board computer, prepared in 2024 for Guðrún Havsteen-Mikkelsen to use in Greenland, as preparation for her exhibition [*If in a hole, keep digging*](https://www.arctictoday.com/new-exhibition-by-gudrun-havsteen-mikkelsen/) at Officinet. The exhibition draws on "a decade of field research in the investigation on the mineral adventure in Kalaallit Nunaat (Greenland)", including "sensor instruments that have collected data near extraction industries".

![Diagram: an MLX90640 thermal camera (32 × 24 pixels) connects over I²C to a Raspberry Pi, which reads 4 frames a second; thermalCamTest.py shows a live false-colour image, and therm_timelapse.py does the same and saves a JPG every 60 seconds](docs/thermal-cam-diagram.svg)

| Script | What it does |
|---|---|
| `thermalCamTest.py` | Shows a live false-colour thermal image with a temperature scale and prints the frame rate |
| `therm_timelapse.py` | Same live view, and also saves a JPG of the thermal image every 60 seconds (a thermal timelapse) |

## Hardware

- MLX90640 thermal camera breakout (for example Adafruit's), connected over I²C (SDA/SCL)
- Raspberry Pi or another board supported by Adafruit Blinka

## Setup

```bash
pip install adafruit-circuitpython-mlx90640 adafruit-blinka numpy matplotlib
python3 thermalCamTest.py
```

Enable I²C on the Pi first (`sudo raspi-config` → Interface Options → I2C). Both scripts read at 4 Hz, retry a few times on read errors, and rescale the colour range to each frame's minimum and maximum temperature. Change `save_interval` in `therm_timelapse.py` to save more or less often.
