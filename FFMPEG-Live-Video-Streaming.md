Complete ffmpeg documentation: http://ffmpeg.org/ffmpeg-all.html#rtmp

## General Live Streaming Terminology

![Screenshot_2022-09-27_at_17-45-31_ffserver___FFmpeg](uploads/bc9c298f8ae253b135e84a9ffc131c7d/Screenshot_2022-09-27_at_17-45-31_ffserver___FFmpeg.png)

Image Source: https://trac.ffmpeg.org/wiki/ffserver

## Streaming HLS from a Windows Desktop

Test Pipeline: H264 video -> Encoder -> Video Segmenter -> Video Delivery

This deletes files after they exeed the number of files listed in the .m3u8

`ffmpeg -re -stream_loop -1 -i legend.mp4 -acodec copy -vcodec copy -f hls -hls_time 4 -hls_flags delete_segments stream.m3u8`

This overwrites the segments as it uses segment_Wrap:

`ffmpeg -re -stream_loop -1 -i legend.mp4 -acodec copy -vcodec copy -f segment -segment_list live.m3u8 -segment_list_type hls -segment_list_size 5 -segment_time 4 -segment_wrap 12 live%03d.ts`

## Streaming RTMP from a Windows Desktop

`ffmpeg -re -stream_loop -1 -i legend.mp4 -acodec copy -vcodec copy -f flv -listen 1 rtmp://localhost:1935/`

## Stream video to webspace via ftp

Test Pipeline: H264 video -> Encoder -> Video Segmenter -> ftp
Note: The URL must be [Percent Encoded](https://developer.mozilla.org/en-US/docs/Glossary/percent-encoding) at least for the special characters. Othen you may have those in the password.

**!Issue!:** ffmpeg can not execute DELETE command on FTP. Is there a way to use the segmenter???

`ffmpeg -re -stream_loop -1 -i legend.mp4 -acodec copy -vcodec copy -f hls -hls_time 4 -hls_flags delete_segments ftp://user:password@202.61.232.106:21/xrevent-creator.de/httpdocs/upload/videos/live.m3u
8`

## Progressive Streaming (Video Download)

When encoding MP4 videos for streaming make sure they are encoded with the video header data at the beginning of the file. You normally do this by selecting “Fast Start” in QuickTime encoder, or use the “-movflags faststart” option in FFMPEG, Other encoders will have a similar option. To prepare an MP4 for streaming using FFMPEG you can use the following command: `ffmpeg -i %1 -acodec copy -vcodec copy -movflags faststart %1-streaming.mp4`

HowTo https://trac.ffmpeg.org/wiki/ffserver