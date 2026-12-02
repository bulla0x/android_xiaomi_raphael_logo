```markdown
# Raphael Logo Creator

A simple Python tool for creating a custom `logo.img` for the Xiaomi Mi 9T Pro / Redmi K20 Pro (Raphael).

## Requirements

- Python 3
- Four BMP images with a resolution of **1080×2340**
- Custom recovery or fastboot access

## Prepare Your Images

Place these files in the same folder as `raphael_logo.py`:

| File | Screen |
|---|---|
| `error.bmp` | Error screen |
| `fastboot.bmp` | Fastboot screen |
| `lock.bmp` | Locked screen |
| `unlock.bmp` | Unlocked screen |

## Create the Logo

Open a terminal in the folder containing the script and images.

On Windows:

```bash
py raphael_logo.py
```

On Linux or if the first command does not work:

```bash
python3 raphael_logo.py
```

The script creates a custom `logo.img` file in the same folder.

## Flashing

Flash the generated `logo.img` using:

- Custom recovery, or
- Fastboot:

```bash
fastboot flash logo logo.img
```

Reboot your device after flashing:

```bash
fastboot reboot
```

## Important

- Every image must be exactly **1080×2340 pixels**.
- Every image must use the **BMP** format.
- Keep the image file sizes reasonably small.
- Make sure the script and all four images are in the same folder.
- Flashing at your own risk. Incorrect installation may damage or brick your device.

## Video Guide

Watch the [Raphael logo guide](https://t.me/Genhodee/251887) on Telegram.
```
