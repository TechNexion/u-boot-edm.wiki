## Test OV5645 MIPI-CSI2 camera

### Camera prview

#### For PICO-IMX8MQ:   
```
~# gst-launch-1.0 v4l2src io-mode=3 device=/dev/video0 ! video/x-raw,width=1280,height=720 ! kmssink   

Setting pipeline to PAUSED ...   
Pipeline is live and does not need PREROLL ...   
Setting pipeline to PLAYING ...    
New clock: GstSystemClock    
^Chandling interrupt.    
Interrupt: Stopping pipeline ...    
Execution ended after 0:00:07.463855820   
Setting pipeline to PAUSED ...   
Setting pipeline to READY ...   
Setting pipeline to NULL ...   
Total showed frames (134), playing for (0:00:07.464056820), fps (17.953).   
Freeing pipeline ...
```

#### For PICO-IMX8MM:

```
~# gst-launch-1.0 v4l2src io-mode=2 device=/dev/video0 ! video/x-raw,width=1920,height=1080 ! glimagesink
```
or

```
~# gst-launch-1.0 v4l2src io-mode=2 device=/dev/video0 ! video/x-raw,width=1920,height=1080 ! waylandsink window-width=1280 window-height=720
```

Note:

The parameter `width=1280 window-height=720` for `waylandsink` corresponds to the display resolution.

It has to use Yocto with `xwayland backend`. `wayland backend` can't display properly. It only shows green on display. 

It's known issue in Yocto 2.5.


