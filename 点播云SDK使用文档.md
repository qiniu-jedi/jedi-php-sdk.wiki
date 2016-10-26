# 简介

本SDK是七牛点播云解决方案的PHP SDK，利用本SDK，客户可以方便地将七牛提供的点播云服务集成到自己的业务系统汇总。

# 概念

* 视频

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