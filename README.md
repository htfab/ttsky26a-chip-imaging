## Tiny Tapeout Sky 26A tile map

➡️ [View TTSky26A tile map](https://htfab.github.io/ttsky26a-chip-imaging/#url=data/ttsky26a.json)  

GDS and local interconnect (LI) were rendered using [tinytapeout-chip-renders](https://github.com/TinyTapeout/tinytapeout-chip-renders/) at a scale of 5:

```
$ cd tinytapeout-chip-renders/scripts
$ python render.py ttsky26a --scale 5
```

They were then sliced using the [GroupXIV slicer](https://github.com/whitequark/groupXIV).
