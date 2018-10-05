## Video playback with HW decoder

### Video and audio playback via gstreamer

> ~# gst-launch-1.0 playbin3 uri=file:/run/media/sda1/LG_Eye_of_Storm_4K_Demo.ts   

> Setting pipeline to PAUSED ...   
> Pipeline is PREROLLING ...   

> ====== AIUR: 4.3.5 build on Sep  7 2018 03:56:46. ======   
>         Core: BLN_MAD-MMLAYER_MPG2PARSER_04.05.16  build on Sep 14 2017 02:37:53   
>  file: /usr/lib/imx-mm/parser/lib_mpg2_parser_arm_elinux.so.3.1   
> ------------------------   
>     Track 00 [video_0] Enabled   
>         Duration: 0:01:42.569134000   
>         Language: und   
>     Mime:   
>         video/x-h265, parsed=(boolean)true, alignment=(string)au, stream-format=(string)byte-stream, width=   (int)3840, height=(int)2160, framerate=(fraction)30/1  
> ------------------------  
> ------------------------  
>     Track 01 [audio_0] Enabled  
>         Duration: 0:01:42.656000000  
>         Language: und  
>     Mime:  
>         audio/mpeg, mpegversion=(int)4, channels=(int)2, rate=(int)48000, bitrate=(int)192000  
> ------------------------  
> ====== VPUDEC: 4.3.5 build on Sep  7 2018 03:56:54. ======  
>         wrapper: 3.0.0 (VPUWRAPPER_ARM64_LINUX Build on Sep  7 2018 03:46:28)  
>         vpulib: 1.1.1  
>         firmware: 1.1.1.65535  
> [  679.287620] alloc_contig_range: [81c00, 81ef8) PFNs busy  
> [  679.293784] alloc_contig_range: [81c00, 81ff8) PFNs busy  
> [  679.300614] alloc_contig_range: [81e00, 820f8) PFNs busy  

> ====== BEEP: 4.3.5 build on Sep  7 2018 03:56:49. ======  
>         Core: AAC decoder Wrapper  build on Dec  7 2017 18:13:51  
>  file: /usr/lib/imx-mm/audio-codec/wrap/lib_aacd_wrap_arm_elinux.so.3  
> CODEC: BLN_MAD-MMCODECS_AACD_ARM_03.09.00_ARMV8  build on Sep 20 2017 15:02:50.  
> Redistribute latency...  
> [  679.686167] alloc_contig_range: [81c00, 827de) PFNs busy  
> [  679.692600] alloc_contig_range: [81c00, 828de) PFNs busy  
> [  679.699135] alloc_contig_range: [81e00, 829de) PFNs busy  
> [  679.793572] alloc_contig_range: [81c00, 827de) PFNs busy    
> [  679.799733] alloc_contig_range: [81c00, 828de) PFNs busy   
> [  679.806126] alloc_contig_range: [81e00, 829de) PFNs busy   
> Pipeline is PREROLLED ...   
> Setting pipeline to PLAYING ...     
> New clock: GstAudioSinkClock   
> ^Chandling interrupt.   
> Interrupt: Stopping pipeline ...   
> Execution ended after 0:00:02.552283582   
> Setting pipeline to PAUSED ...   
> Setting pipeline to READY ...   
> Total showed frames (79), playing for (0:00:02.520000000), fps (31.349).   
> Setting pipeline to NULL ...   
> Freeing pipeline ...   