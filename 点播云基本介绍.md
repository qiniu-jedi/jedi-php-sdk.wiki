# 简介

本SDK是七牛点播云解决方案的PHP SDK，利用本SDK，客户可以方便地将七牛提供的点播云服务集成到自己的业务系统汇总。

# 概念

* 视频基本信息

点播云主要解决的是视频的上传，转码，加水印等功能。其中关于视频，我们需要了解相关的一些概念。在七牛点播云系统中，一个视频的基本属性有 key ，name，tags，description，size，creation_time，modification_time，分为代表以下含义：

|属性|描述|
|----|----|
|key|视频文件的key，该key在指定的点播空间中唯一存在|
|name|视频文件的名称，该name在指定的点播空间中可以不唯一|
|tags|视频文件的标签，可以为一个视频指定多个标签|
|description|视频文件的描述|
|size|视频文件的大小，单位字节|
|creation_time|视频文件的创建时间|
|modification_time|视频文件的最后修改时间|

* 视频格式信息

视频的格式信息主要是指视频文件中音频数据和视频数据的码率，编码格式，分辨率等信息，主要有如下一些内容：

```php
[avinfo] => Array
        (
            [format] => Array
                (
                    [duration] => 182.633333
                    [format_long_name] => QuickTime / MOV
                )

            [audio] => Array
                (
                    [bit_rate] => 131482
                    [codec_name] => aac
                    [sample_rate] => 48000
                )

            [video] => Array
                (
                    [bit_rate] => 984019
                    [codec_name] => h264
                    [avg_frame_rate] => 633750/25339
                    [width] => 1920
                    [height] => 1080
                )

        )
```

format

|属性|描述|
|----|----|
|duration|视频时长，单位秒|
|format_long_name|视频格式名称，一般为用户可读|

audio

|属性|描述|
|----|----|
|bit_rate|音频码率|
|codec_name|音频编码格式|
|sample_rate|音频采样率|

video

|属性|描述|
|----|----|
|bit_rate|视频码率|
|codec_name|视频编码格式|
|avg_frame_rate|视频平均帧率|
|width|视频分辨率宽|
|height|视频分辨率高|

* 视频转码信息
 
```php
[transcoding] => Array
        (
            [0] => Array
                (
                    [transset_id] => q00020001
                    [transset_name] => HLS
                    [transconf_id] => q00020000
                    [transconf_name] => 标清
                    [format] => hls
                    [status] => succeed
                    [url] => http://oepsvorh4.cvoda.com/aWYtZGlhbmJvOnFpbml1Lm1wNA==_q00020001.m3u8
                )

        )
```

转码信息是指在将文件上传到点播云空间之后，自动触发的转码操作。

* 视频封面信息

```php
[thumbnails] => Array
        (
            [urls] => Array
                (
                    [0] => http://oepsvorh4.cvoda.com/aWYtZGlhbmJvOnFpbml1Lm1wNA==_thumbnails_000001.jpg
                    [1] => http://oepsvorh4.cvoda.com/aWYtZGlhbmJvOnFpbml1Lm1wNA==_thumbnails_000002.jpg
                    [2] => http://oepsvorh4.cvoda.com/aWYtZGlhbmJvOnFpbml1Lm1wNA==_thumbnails_000003.jpg
                    [3] => http://oepsvorh4.cvoda.com/aWYtZGlhbmJvOnFpbml1Lm1wNA==_thumbnails_000004.jpg
                    [4] => http://oepsvorh4.cvoda.com/aWYtZGlhbmJvOnFpbml1Lm1wNA==_thumbnails_000005.jpg
                    [5] => http://oepsvorh4.cvoda.com/aWYtZGlhbmJvOnFpbml1Lm1wNA==_thumbnails_000006.jpg
                    [6] => http://oepsvorh4.cvoda.com/aWYtZGlhbmJvOnFpbml1Lm1wNA==_thumbnails_000007.jpg
                    [7] => http://oepsvorh4.cvoda.com/aWYtZGlhbmJvOnFpbml1Lm1wNA==_thumbnails_000008.jpg
                    [8] => http://oepsvorh4.cvoda.com/aWYtZGlhbmJvOnFpbml1Lm1wNA==_thumbnails_000009.jpg
                    [9] => http://oepsvorh4.cvoda.com/aWYtZGlhbmJvOnFpbml1Lm1wNA==_thumbnails_000010.jpg
                )

            [active] => 1
        )
```

视频封面主要是给播放器使用的，用来提示视频的播放内容用途，视频文件上传之后，会在不同的时间偏移位置截取多张图片，可以选择其中的一张作为视频的封面。

|属性|描述|
|---|----|
|urls|截图的视频封面的链接列表|
|active|当前作为封面的文件链接索引|

* 视频其他信息
