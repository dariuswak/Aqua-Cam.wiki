# TODO

* (all done)

# Notes

## iPhone 13 Pro

* 4K format - NO DEPTH DATA on photos while recording video

### Selected video formats
```
'420f' 1920x1080, { 1- 60 fps}, HRSI:4224x2376, fov:106.748, gdc fov:106.440, supports vis, max zoom:123.75 (upscales @2.00), AF System:2, ISO:24.0-2304.0, SS:0.000015-1.000000, supports HDR, supports wide color, supports multicam, supports high photo quality>
'x420' 1920x1080, { 1- 60 fps}, HRSI:4224x2376, fov:106.748, gdc fov:106.440, supports vis, max zoom:123.75 (upscales @2.00), AF System:2, ISO:24.0-2304.0, SS:0.000015-1.000000,               supports wide color, supports multicam>

'420f' 1920x1080, { 1-120 fps}, fov:67.850, gdc fov:67.622, supports vis, max zoom:135.00 (upscales @2.00), AF System:2, ISO:24.0-768.0, SS:0.000015-1.000000, supports wide color>

'420f' 1920x1440, { 1- 60 fps}, HRSI:4032x3024, fov:101.896, supports vis, max zoom:157.50 (upscales @1.91), AF System:2, ISO:24.0-2304.0, SS:0.000015-1.000000, supports HDR, supports wide color, supports multicam, supports high photo quality>
'x420' 1920x1440, { 1- 60 fps}, HRSI:4032x3024, fov:101.896, supports vis, max zoom:157.50 (upscales @1.91), AF System:2, ISO:24.0-2304.0, SS:0.000015-1.000000,               supports wide color, supports multicam>

'420f' 3840x2160, { 1- 60 fps}, fov:106.748, gdc fov:106.569, supports vis, max zoom:129.12 (upscales @1.00), AF System:2, ISO:24.0-2304.0, SS:0.000015-1.000000, supports HDR, supports wide color>
'x420' 3840x2160, { 1- 60 fps}, fov:106.748, gdc fov:106.569, supports vis, max zoom:129.12 (upscales @1.00), AF System:2, ISO:24.0-2304.0, SS:0.000015-1.000000,               supports wide color>

'420f' 4032x3024, { 1- 30 fps}, HRSI:4032x3024, fov:101.896, max zoom:189.00 (upscales @1.00), AF System:2, ISO:24.0-2304.0, SS:0.000015-1.000000, supports HDR, supports wide color, supports highest photo quality>
```
`x420` is 10-bit HDR. `supports HDR` relates to photos. Video HDR seem to be tradeoff over photo quality/HDR.

### Original video bitrates
```
420f 4032x3024 25595440    30fps

x420 3840x2160 52633428
420f 3840x2160 47848568

x420 1920x1440 17141274
420f 1920x1440 15582977

420f 1920x1080 22498560    120fps
x420 1920x1080 12818995
420f 1920x1080 11653631
```

### Recording bitrates
```
resolution   fps       original   doubled
==========   =====     ========   =========
1920x1080, { 1- 60     11653631   25000000
1920x1080, { 2-120     22498560   50000000
3840x2160, { 1- 60     50366912   100000000
4032x3024, { 1- 30     25595440   73500000
```

## iPhone 16 Pro

### Selected video formats

```


```

### Format notes
* <1080pp formats excluded, insufficient quality
* 420v formats excluded, insufficient quality (reduced Y range)
* x422 formats excluded, [ProRes](https://support.apple.com/en-us/102207) only

* Telephoto camera doesn't support 8K photo formats

* Ultra Wide camera 4/3 photo formats support [Geometric Distortion Correction](https://developer.apple.com/documentation/avfoundation/avcapturedevice/3194614-geometricdistortioncorrectionsup)
* Ultra Wide camera 4/3 HD photo format 'supports CS RoI', whatever it is

* Wide camera supports "Medium" level of stabilisation for HD 120fps, instead of "Low"
* Wide camera supports x420 10-bit HDR format for HD 120fps

 