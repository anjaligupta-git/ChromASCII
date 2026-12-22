# ChromASCII

Turn video frames into colorful ASCII art with Python, OpenCV and Pygame.

## Features

- RGB-colored ASCII characters
- Video playback in a Pygame window
- Adjustable character density through `COLS`
- A monochrome playback option

## Getting started

Install Python, then run these commands from the project folder.

```powershell
python -m pip install -r requirements.txt
python chromascii.py
```

For monochrome playback

```powershell
python monochrome.py
```

The included player reads `video.mp4` from the project folder. Replace it with a video you have permission to use, or change `VIDEO_PATH` in the script. Press Esc to close the player.

## Files

- `chromascii.py` — color video player
- `monochrome.py` — grayscale video player
- `video.mp4` — sample video
- `requirements.txt` — Python dependencies

## Built with

Python, OpenCV and Pygame.

