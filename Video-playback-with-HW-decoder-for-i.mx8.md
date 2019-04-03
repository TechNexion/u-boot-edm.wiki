## Video playback with HW decoder

### Video and audio playback via gstreamer

#### For i.mx8MQ:
HEVC/H.264 movie playback:
```
~# gst-launch-1.0 playbin3 uri=file:/run/media/sda1/LG_Eye_of_Storm_4K_Demo.ts   

Setting pipeline to PAUSED ...   
Pipeline is PREROLLING ...   
```

#### For i.mx8MM:
H.264 movie playback:
```
export TEST_FILE=/run/media/sda/bbb_sunflower_1080p_30fps_normal.mp4

~# gst-launch-1.0 filesrc location=$TEST_FILE typefind=true \
     ! video/quicktime ! aiurdemux ! queue max-size-time=0 \
     ! vpudec ! waylandsink window-width=1280 window-height=720 async=false enable-last-sample=false qos=false sync=true
```