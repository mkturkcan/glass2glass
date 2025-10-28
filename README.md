# glass2glass
Glass to glass measurements for camera latency
```bash
rpicam-vid --width 1536 --height 864 --framerate 120 \
  --buffer-count 1 --codec yuv420 --denoise off \
  --inline --flush -t 0 -o - | \
  ffplay -fflags nobuffer -flags low_delay -framedrop -
```
