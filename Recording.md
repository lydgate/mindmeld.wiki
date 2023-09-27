# Recording notes

Tried an experiment 2023-09-26 using headsets with laptop at the BL.
Bryan's Sennheiser USB headset is noticeably worse than the Yeti, and shouldn't be used.
Possibly using the portable Zoom H4n as an audio device (with normal headphones) could fix this.
The gaming headset is fine but possibly not as good as the Yeti.

To mix the two files, panning 60/40 with quality = 5.

```
FILE1=1.wav
FILE2=2.wav
QUALITY=5
LEFT=0.6
RIGHT=0.4
ffmpeg -i $FILE1 -i $FILE2 -filter_complex "[0:a]amerge=inputs=2,pan=stereo|FL<$LEFT*c0+$RIGHT*c1|FR<$RIGHT*c0+$LEFT*c1[a]" -map "[a]" -codec:a libmp3lame -qscale:a $QUALITY output.mp3

```

- [ ] Use Chrome on both sides and better interfaces
- [ ] Try Zoom H4n as an audio interface
