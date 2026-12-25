# ohos.multimedia.media（媒体服务）

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

media模块为开发者提供一套简单且易于理解的接口，使得开发者能够方便接入系统并使用系统的媒体资源。

媒体子系统包含了音视频相关媒体业务，主要提供音视频播放（[AVPlayer](#class-avplayer)）、音视频录制（[AVRecorder](#class-avrecorder)）、视频转码（[AVTranscoder](#class-avtranscoder)）、音视频元数据获取（[AVMetadataExtractor](#class-avmetadataextractor)）、视频缩略图获取（[AVImageGenerator](#class-avimagegenerator)）以及音频池（[SoundPool](#class-soundpool)）等能力。

## 导入模块

```cangjie
import kit.MediaKit.*
```

## 权限列表

ohos.permission.MICROPHONE

## 使用说明

API示例代码使用说明：

- 若示例代码首行有“// index.cj”注释，表示该示例可在仓颉模板工程的“index.cj”文件中编译运行。
- 若示例需获取[Context](../AbilityKit/cj-apis-app-ability-ui_ability.md#class-context)应用上下文，需在仓颉模板工程中的“main_ability.cj”文件中进行配置。
- 获取当前应用沙箱所在路径可通过UIAbilityContext.[filesDir](../AbilityKit/cj-apis-app-ability-ui_ability.md#prop-filesdir)获取。

上述示例工程及配置模板详见[仓颉示例代码说明](../cj-development-intro.md#仓颉示例代码说明)。

## func createAVImageGenerator()

```cangjie
public func createAVImageGenerator(): AVImageGenerator
```

**功能：** 创建AVImageGenerator实例。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

**返回值：**

|类型|说明|
|:----|:----|
|[AVImageGenerator](#class-avimagegenerator)|返回AVImageGenerator实例。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400101 | No memory. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVImageGenerator
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

try {
    let generator = createAVImageGenerator()
    Hilog.info(0, "MediaDemo", "createAVImageGenerator succeeded")
} catch (e: BusinessException) {
    Hilog.error(0, "MediaDemo", e.message)
}

```

## func createAVMetadataExtractor(AsyncCallback\<AVMetadataExtractor>)

```cangjie
public func createAVMetadataExtractor(callback: AsyncCallback<AVMetadataExtractor>): Unit
```

**功能：** 创建AVMetadataExtractor实例。

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVMetadataExtractor](#class-avmetadataextractor)>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400101 | No memory. Returned by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVMetadataExtractor
import kit.MediaKit.createAVMetadataExtractor
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

let callback: AsyncCallback<AVMetadataExtractor> = { err: Option<BusinessException>, data: Option<AVMetadataExtractor> =>
    if (let Some(e) <- err) {
        Hilog.error(0, "MediaDemo", e.message)
    }
}
createAVMetadataExtractor(callback)

```

## func createAVPlayer(AsyncCallback\<AVPlayer>)

```cangjie
public func createAVPlayer(callback: AsyncCallback<AVPlayer>): Unit
```

**功能：** 异步方式创建音视频播放实例。

- 推荐单个应用创建的音视频播放实例（即音频、视频、音视频三类相加）不超过16个。
- 可创建的音视频播放实例数量依赖于设备芯片的支持情况，如芯片支持创建的数量少于上述情况，请以芯片规格为准。如RK3568推荐单个应用创建6个以内的音视频播放实例。
- 应用需要按照实际业务需求合理使用AVPlayer对象，按需创建并及时释放，避免持有过多AVPlayer实例导致内存消耗过大，否则在一定情况下可能导致系统终止应用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVPlayer](#class-avplayer)>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400101 | No memory. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVPlayer
import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

let callback: AsyncCallback<AVPlayer> = { err: Option<BusinessException>, data: Option<AVPlayer> =>
    if (let Some(e) <- err) {
        Hilog.error(0, "MediaDemo", e.message)
    }
}
createAVPlayer(callback)

```

## func createAVRecorder(AsyncCallback\<AVRecorder>)

```cangjie
public func createAVRecorder(callback: AsyncCallback<AVRecorder>): Unit
```

**功能：** 创建音视频录制实例。
应用可创建多个音视频录制实例，但由于设备共用音频通路，一个设备仅能有一个实例进行音频录制。创建第二个实例录制音频时，将会因为音频通路冲突导致创建失败。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVRecorder](#class-avrecorder)>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400101 | No memory. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVRecorder
import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

let callback: AsyncCallback<AVRecorder> = { err: Option<BusinessException>, data: Option<AVRecorder> =>
    if (let Some(e) <- err) {
        Hilog.error(0, "MediaDemo", e.message)
    }
}
createAVRecorder(callback)

```

## func createAVTranscoder(AsyncCallback\<AVTranscoder>)

```cangjie
public func createAVTranscoder(callback: AsyncCallback<AVTranscoder>): Unit
```

**功能：** 创建视频转码实例。
可创建的视频转码实例不能超过2个。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVTranscoder](#class-avtranscoder)>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400101 | No memory. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVTranscoder
import kit.MediaKit.createAVTranscoder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

let callback: AsyncCallback<AVTranscoder> = { err: Option<BusinessException>, data: Option<AVTranscoder> =>
    if (let Some(e) <- err) {
        Hilog.error(0, "MediaDemo", e.message)
    }
}
createAVTranscoder(callback)

```

## func createSoundPool(Int32, AudioRendererInfo, AsyncCallback\<SoundPool>)

```cangjie
public func createSoundPool(maxStreams: Int32, audioRenderInfo: AudioRendererInfo, callback: AsyncCallback<SoundPool>): Unit
```

**功能：** 创建音频池实例。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|maxStreams|Int32|是|-|同时播放的最大流数量，取值范围为1~32。|
|audioRenderInfo|AudioRendererInfo|是|-|音频渲染器信息。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[SoundPool](#class-soundpool)>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400101 | No memory. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.SoundPool
import kit.MediaKit.createSoundPool
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

let callback: AsyncCallback<SoundPool> = { err: Option<BusinessException>, data: Option<SoundPool> =>
    if (let Some(e) <- err) {
        Hilog.error(0, "MediaDemo", e.message)
    }
}
let rendererInfo = AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)
createSoundPool(3, rendererInfo, callback)

```

## class AVDataSrcDescriptor

```cangjie
public class AVDataSrcDescriptor {
    public init(
        fileSize: Int64,
        callback: Callback3ArgumentWithReturn<Array<UInt8>, UInt32, Int64, Int32>
    )
}
```

**功能：** 音视频文件资源描述，用于DataSource播放方式，使用场景：应用在未获取完整音视频资源时，允许用户创建播放实例并开始播放，达到提前播放的目的。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop callback

```cangjie
public mut prop callback: Callback3ArgumentWithReturn<Array<UInt8>, UInt32, Int64, Int32>
```

**功能：** 用户设置的回调函数，用于填写数据。 - buffer: 表示被填写的内存，必选。 - length: 表示被填写内存的最大长度，必选。 - pos：表示填写的数据在资源文件中的位置，可选。当fileSize设置为-1时，该参数禁止被使用。 - 返回值，number类型，返回填充数据的长度。返回-1表示到达流的末尾，返回-2表示遇到不可恢复的错误。

**类型：** [Callback3ArgumentWithReturn](../arkinterop/cj-api-callback_invoke.md#class-callback3argumentwithreturna-b-c-d)\<Array\<UInt8>, UInt32, Int64, Int32>

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop fileSize

```cangjie
public mut prop fileSize: Int64
```

**功能：** 待播放文件大小（字节），-1代表大小未知。如果fileSize设置为-1，播放模式类似于直播，不能进行seek及setSpeed操作，不能设置loop属性，因此不能重新播放。

**类型：** Int64

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### init(Int64, Callback3ArgumentWithReturn\<Array\<UInt8>, UInt32, Int64, Int32>)

```cangjie
public init(
        fileSize: Int64,
        callback: Callback3ArgumentWithReturn<Array<UInt8>, UInt32, Int64, Int32>
    )
```

**功能：** AVDataSrcDescriptor的构造函数。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|fileSize|Int64|是|-|待播放文件大小（字节），-1代表大小未知。如果fileSize设置为-1，播放模式类似于直播，不能进行seek及setSpeed操作，不能设置loop属性，因此不能重新播放。|
|callback|[Callback3ArgumentWithReturn](../arkinterop/cj-api-callback_invoke.md#class-callback3argumentwithreturna-b-c-d)\<Array\<UInt8>, UInt32, Int64, Int32>|是|-|用户设置的回调函数，用于填写数据。 - buffer: 表示被填写的内存，必选。 - length: 表示被填写内存的最大长度，必选。 - pos: 表示填写的数据在资源文件中的位置，可选。当fileSize设置为-1时，该参数禁止被使用。 - 返回值，number类型，返回填充数据的长度。返回-1表示到达流的末尾，返回-2表示遇到不可恢复的错误。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVDataSrcDescriptor
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback3ArgumentWithReturn
import kit.PerformanceAnalysisKit.Hilog

class DataSourceCallback <: Callback3ArgumentWithReturn<Array<UInt8>, UInt32, Int64, Int32> {
    public init() {}
    public open func invoke(err: ?BusinessException, buffer: Array<UInt8>, length: UInt32, pos: Int64): Int32 {
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", e.message)
            return -2
        }
        return 0
    }
}

let obj = AVDataSrcDescriptor(1024, DataSourceCallback())
Hilog.info(0, "MediaDemo", "fileSize: ${obj.fileSize}")

```

## class AVFileDescriptor

```cangjie
public class AVFileDescriptor {
    public var fd: Int32
    public var offset: Int64
    public var length: Int64
    public init(
        fd: Int32,
        offset!: Int64 = 0,
        length!: Int64 = -1
    )
}
```

**功能：** 音视频文件资源描述，一种特殊资源的播放方式，使用场景：应用中的音频资源被连续存储在同一个文件中，需要根据偏移量和长度进行播放。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 22

### var fd

```cangjie
public var fd: Int32
```

**功能：** 资源句柄，通过[getRawFd](../LocalizationKit/cj-apis-resource_manager.md#func-getrawfdstring)获取，也可以通过[open](../CoreFileKit/cj-apis-file_fs.md#static-func-openstring-int64)获取。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 22

### var length

```cangjie
public var length: Int64
```

**功能：** 资源长度，需要基于预置资源的信息输入，非法值会造成音视频资源解析错误。

**类型：** Int64

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 22

### var offset

```cangjie
public var offset: Int64
```

**功能：** 资源偏移量，需要基于预置资源的信息输入，非法值会造成音视频资源解析错误。

**类型：** Int64

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 22

### init(Int32, Int64, Int64)

```cangjie
public init(
        fd: Int32,
        offset!: Int64 = 0,
        length!: Int64 = -1
    )
```

**功能：** 构造音视频文件资源描述类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|fd|Int32|是|-|资源句柄，通过[getRawFd](../LocalizationKit/cj-apis-resource_manager.md#func-getrawfdstring)获取，也可以通过[open](../CoreFileKit/cj-apis-file_fs.md#static-func-openstring-int64)获取。|
|offset|Int64|否|0|**命名参数。** 资源偏移量，默认值为0，需要基于预置资源的信息输入，非法值会造成音视频资源解析错误。|
|length|Int64|否|-1|**命名参数。** 资源长度，默认值为-1，需要基于预置资源的信息输入，非法值会造成音视频资源解析错误。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVFileDescriptor
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

try {
    let obj = AVFileDescriptor(0, offset: 0, length: -1)
    Hilog.info(0, "MediaDemo", "created")
} catch (e: BusinessException) {
    Hilog.error(0, "MediaDemo", e.message)
}

```

## class AVImageGenerator

```cangjie
public class AVImageGenerator
```

**功能：** 视频缩略图获取类，用于从视频资源中获取缩略图。在调用AVImageGenerator的方法前，需要先通过[createAVImageGenerator()](#func-createavimagegenerator)构建一个AVImageGenerator实例。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

### prop fdSrc

```cangjie
public mut prop fdSrc: AVFileDescriptor
```

**功能：** 媒体文件描述，通过该属性设置数据源。

使用示例：

假设一个连续存储的媒体文件，地址偏移：0，字节长度：100。其文件描述为AVFileDescriptor { fd = 资源句柄; offset = 0; length = 100; }。

> **说明：**
>
> 将资源句柄（fd）传递给AVImageGenerator实例之后，不允许通过该资源句柄做其他读写操作，包括但不限于将同一个资源句柄传递给多个AVPlayer/AVImageGenerator/AVTranscoder。同一时间通过同一个资源句柄读写文件时存在竞争关系，将导致视频缩略图数据获取异常。

**类型：** [AVFileDescriptor](#class-avfiledescriptor)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 22

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400101 | No memory. |
  | 5400102 | Operation not allowed. |

### func fetchFrameByTime(Int64, AVImageQueryOptions, PixelMapParams)

```cangjie
public func fetchFrameByTime(timeUs: Int64, options: AVImageQueryOptions, param: PixelMapParams): PixelMap
```

**功能：** 获取视频缩略图。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|timeUs|Int64|是|-|需要获取的缩略图在视频中的时间点，单位为微秒（μs）。|
|options|[AVImageQueryOptions](#enum-avimagequeryoptions)|是|-|需要获取的缩略图时间点与视频帧的对应关系。|
|param|[PixelMapParams](#class-pixelmapparams)|是|-|需要获取的缩略图的格式参数。|

**返回值：**

|类型|说明|
|:----|:----|
|[PixelMap](../ImageKit/cj-apis-image.md#class-pixelmap)|视频缩略图。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400101 | No memory. |
  | 5400102 | Operation not allowed. |
  | 5400106 | Unsupported format. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.*
import kit.LocalizationKit.AppResource
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

try {
    let timeUs = 0
    let queryOption = AVImageQueryOptions.AvImageQueryNextSync
    let param = PixelMapParams(width: 300, height: 300)
    let generator = createAVImageGenerator()
    let abilityContext = Global.abilityContext // 此处需手动配置模板，获取Context上下文。上下文获取方式请参见使用说明。
    let rawFd = abilityContext.resourceManager.getRawFd("trailer.mp4")    // 请替换您的资源路径，获取文件路径参考本文使用说明
    generator.fdSrc = AVFileDescriptor(rawFd.fd, offset: rawFd.offset, length: rawFd.length)
    let pic = generator.fetchFrameByTime(timeUs, queryOption, param)
    generator.release()
} catch (e: BusinessException) {
    Hilog.info(0, "test", "${e.message}")
}
```

### func release()

```cangjie
public func release(): Unit
```

**功能：** 释放资源。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400101 | No memory. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVImageGenerator

let generator = createAVImageGenerator()
generator.release()

```

## class AVMetadata

```cangjie
public class AVMetadata {}
```

**功能：** 音视频元数据，包含各个元数据字段。

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop album

```cangjie
public mut prop album: ?String
```

**功能：** 专辑的标题

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop albumArtist

```cangjie
public mut prop albumArtist: ?String
```

**功能：** 专辑的艺术家

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop artist

```cangjie
public mut prop artist: ?String
```

**功能：** 媒体资源的艺术家

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop author

```cangjie
public mut prop author: ?String
```

**功能：** 媒体资源的作者

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop composer

```cangjie
public mut prop composer: ?String
```

**功能：** 媒体资源的作曲家

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop customInfo

```cangjie
public mut prop customInfo: ?HashMap<String, String>
```

**功能：** 从moov.meta.list获取的自定义参数键值映射。

**类型：** ?HashMap\<String, String>

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop dateTime

```cangjie
public mut prop dateTime: ?String
```

**功能：** 媒体资源的创建时间

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop dateTimeFormat

```cangjie
public mut prop dateTimeFormat: ?String
```

**功能：** 媒体资源的创建时间，按YYYY-MM-DD HH:mm:ss格式输出

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop duration

```cangjie
public mut prop duration: ?String
```

**功能：** 媒体资源的时长

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop genre

```cangjie
public mut prop genre: ?String
```

**功能：** 媒体资源的类型或体裁。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop hasAudio

```cangjie
public mut prop hasAudio: ?String
```

**功能：** 媒体资源是否包含音频

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop hasVideo

```cangjie
public mut prop hasVideo: ?String
```

**功能：** 媒体资源是否包含视频

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop hdrType

```cangjie
public mut prop hdrType: ?HdrType
```

**功能：** 媒体资源的HDR类型

**类型：** ?[HdrType](#enum-hdrtype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop location

```cangjie
public mut prop location: ?Location
```

**功能：** 视频的地理位置信息。

**类型：** ?[Location](#class-location)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop mimeType

```cangjie
public mut prop mimeType: ?String
```

**功能：** 媒体资源的mime类型

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop sampleRate

```cangjie
public mut prop sampleRate: ?String
```

**功能：** 音频的采样率，单位为赫兹（Hz）

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop title

```cangjie
public mut prop title: ?String
```

**功能：** 媒体资源的标题。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop trackCount

```cangjie
public mut prop trackCount: ?String
```

**功能：** 媒体资源的轨道数量

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop videoHeight

```cangjie
public mut prop videoHeight: ?String
```

**功能：** 视频的高度，单位为像素（px）

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop videoOrientation

```cangjie
public mut prop videoOrientation: ?String
```

**功能：** 视频的旋转方向，单位为度（°）。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop videoWidth

```cangjie
public mut prop videoWidth: ?String
```

**功能：** 视频的宽度，单位为像素（px）

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

## class AVMetadataExtractor

```cangjie
public class AVMetadataExtractor {}
```

**功能：** 元数据获取类，用于从媒体资源中获取元数据。在调用AVMetadataExtractor的方法前，需要先通过createAVMetadataExtractor()构建一个AVMetadataExtractor实例。
获取音频或视频元数据的demo可参考：[使用AVMetadataExtractor提取音视频元数据信息](../../media/media/cj-avmetadataextractor.md)。

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### prop fdSrc

```cangjie
public mut prop fdSrc: ?AVFileDescriptor
```

**功能：** 媒体文件描述，通过该属性设置数据源。在获取元数据之前，必须设置数据源属性。 使用示例： 假设一个连续存储的媒体文件，地址偏移：0，字节长度：100。其文件描述为AVFileDescriptor { fd = 资源句柄; offset = 0; length = 100; }。 将资源句柄（fd）传递给AVMetadataExtractor实例之后，不允许通过该资源句柄做其他读写操作，包括但不限于将同一个资源句柄传递给多个AVPlayer/[AVMetadataExtractor](#class-avmetadataextractor)/[AVImageGenerator](#class-avimagegenerator)/[AVTranscoder](#class-avtranscoder)。同一时间通过同一个资源句柄读写文件时存在竞争关系，将导致音视频元数据获取异常。

**类型：** ?[AVFileDescriptor](#class-avfiledescriptor)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

### func fetchMetadata(AsyncCallback\<AVMetadata>)

```cangjie
public func fetchMetadata(callback: AsyncCallback<AVMetadata>): Unit
```

**功能：** 获取媒体元数据。

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVMetadata](#class-avmetadata)>|是|-|回调函数。异步返回音视频元数据对象（[AVMetadata](#class-avmetadata)）。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Returned by callback. |
  | 5400106 | Unsupported format. Returned by callback. |
  | 5411012 | Http cleartext traffic is not permitted. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVMetadata
import kit.MediaKit.createAVMetadataExtractor
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVMetadataExtractor { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<AVMetadata> = { err: Option<BusinessException>, data: Option<AVMetadata> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.fetchMetadata(callback)
    }
}

```

### func release(AsyncCallback\<Unit>)

```cangjie
public func release(callback: AsyncCallback<Unit>): Unit
```

**功能：** 释放资源。

**系统能力：** SystemCapability.Multimedia.Media.AVMetadataExtractor

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。当释放资源成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Returned by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVMetadataExtractor
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVMetadataExtractor { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.release(callback)
    }
}

```

## class AVPlayer

```cangjie
public class AVPlayer {}
```

**功能：** 播放管理接口，用于管理和播放媒体资源。支持音视频播放、播放控制（播放、暂停、停止、跳转、倍速等）、状态管理和事件监听。适用于本地音视频播放、网络流媒体播放、直播等多种场景。使用AVPlayer可以快速实现播放功能，简化开发流程，提升应用性能和用户体验。在调用AVPlayer的方法前，需要先通过createAVPlayer()构建一个AVPlayer实例。
在使用AVPlayer实例的方法时，建议开发者注册相关回调，主动获取当前状态变化。onStateChange(...)：监听播放状态机AVPlayerState切换。onError(...)：监听错误事件。
应用需要控制AVPlayer实例数量，播放结束后应及时调用release()释放资源。建议同时持有的AVPlayer实例数量不超过合理范围，避免内存消耗过大触发系统保护机制终止应用。
音视频播放开发指导请参考：[使用AVPlayer播放音频](../../media/media/cj-avplayer-playback.md)。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop audioInterruptMode

```cangjie
public mut prop audioInterruptMode: ?InterruptMode
```

**功能：** 音频焦点模型，默认ShareMode，动态属性。只允许在prepared、playing、paused或completed状态下设置。在第一次调用play()之前设置，以便此后中断模式生效。音频焦点事件：设置audioInterruptMode后，当多个音视频资源同时播放时，会根据音频焦点模型触发audioInterrupt事件。

**类型：** ?InterruptMode

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop audioRendererInfo

```cangjie
public mut prop audioRendererInfo: ?AudioRendererInfo
```

**功能：** 设置音频渲染信息。若媒体源包含视频，则usage默认值为StreamUsageMovie，否则usage默认值为StreamUsageMusic，rendererFlags默认值为0。若默认usage不满足需求，则须主动配置AudioRendererInfo。只允许在initialized状态下设置，并在第一次调用prepare()之前设置，以便音频渲染器信息在之后生效。制约关系：audioRendererInfo的usage变动时，会导致audioEffectMode恢复为默认值；调用setLoudnessGain前需要设置audioRendererInfo，且usage参数必须是StreamUsageMusic、StreamUsageMovie或StreamUsageAudiobook。

**类型：** ?AudioRendererInfo

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop currentTime

```cangjie
public prop currentTime: Int32
```

**功能：** 当前播放位置，单位为毫秒（ms），可查询参数。 返回为（-1）表示无效值，prepared、playing、paused或completed状态下有效。 直播场景默认返回（-1）。

**类型：** Int32

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop dataSrc

```cangjie
public mut prop dataSrc: ?AVDataSrcDescriptor
```

**功能：** 流式媒体资源描述，只允许在idle状态下设置。不设置时播放器无播放源，无法播放。 使用场景：应用播放从远端下载到本地的文件，在应用未下载完整音视频资源时，提前播放已获取的资源数据。若将已获取的资源数据写入到本地文件中，同时从本地文件中读取数据，即可实现边播边缓存的能力。 支持的视频格式（mp4、mpeg-ts、mkv）。 支持的音频格式（m4a、aac、mp3、ogg、wav、flac、amr、ape）。 使用示例： 假设用户正在从远端服务器获取音视频媒体文件，希望下载到本地的同时播放已经下载好的部分： 1.用户需要获取媒体文件的总大小size（单位为字节），获取不到时设置为-1。 2.用户需要实现回调函数func用于填写数据，如果size = -1，则func形式为：`func(buffer: Array<UInt8>, length: number)`，此时播放器只会按照顺序获取数据；否则func形式为：`func(buffer: Array<UInt8>, length: number, pos: number)`，播放器会按需跳转并获取数据。 3.用户设置AVDataSrcDescriptor {fileSize = size, callback = func}。 注意事项： 如果播放的是mp4/m4a格式用户需要保证moov字段（媒体信息字段）在mdat字段（媒体数据字段）之前，或者moov之前的字段小于10M，否则会导致解析失败无法播放。

**类型：** ?[AVDataSrcDescriptor](#class-avdatasrcdescriptor)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop duration

```cangjie
public prop duration: Int32
```

**功能：** 音视频时长，单位为毫秒（ms），可查询参数。 返回为（-1）表示无效值，prepared、playing、paused或completed状态下有效。 直播场景默认返回（-1）。

**类型：** Int32

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop fdSrc

```cangjie
public mut prop fdSrc: ?AVFileDescriptor
```

**功能：** 媒体文件描述，只允许在idle状态下设置。不设置时，播放器无播放源，无法播放。 使用场景：应用中的媒体资源被连续存储在同一个文件中。 支持的视频格式（mp4、mpeg-ts、mkv）。 支持的音频格式（m4a、aac、mp3、ogg、wav、flac、amr、ape）。 使用示例： 假设一个连续存储的媒体文件： 视频1（地址偏移：0，字节长度：100）； 视频2（地址偏移：101，字节长度：50）； 视频3（地址偏移：151，字节长度：150）； 1. 播放视频1：[AVFileDescriptor](#class-avfiledescriptor) { fd = 资源句柄; offset = 0; length = 100; }。 2. 播放视频2：AVFileDescriptor { fd = 资源句柄; offset = 101; length = 50; }。 3. 播放视频3：AVFileDescriptor { fd = 资源句柄; offset = 151; length = 150; }。 假设是一个独立的媒体文件：请使用src=fd://xx。

**类型：** ?[AVFileDescriptor](#class-avfiledescriptor)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop height

```cangjie
public prop height: Int32
```

**功能：** 视频高，单位为像素（px），可查询参数。 返回为（0）表示无效值，prepared、playing、paused或completed状态下有效。

**类型：** Int32

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop loop

```cangjie
public mut prop loop: Bool
```

**功能：** 循环播放属性，默认false，设置为true表示循环播放，动态属性。 只允许在prepared、playing或paused状态下设置。 直播状态下不支持设置本属性。 循环播放行为：设置loop=true时，播放至结尾会跳转至开头重播，触发endOfStream事件；未设置loop或loop=false时，播放至结尾会触发stateChange事件上报completed状态。

**类型：** Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop state

```cangjie
public prop state: AVPlayerState
```

**功能：** 音视频播放的状态，全状态有效，可查询参数。

**类型：** [AVPlayerState](#enum-avplayerstate)

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop surfaceId

```cangjie
public mut prop surfaceId: ?String
```

**功能：** 视频窗口ID。 仅支持在initialized状态下初始化。 初始化后可以在prepared、playing、paused或completed/stopped状态下重新设置，重新设置后视频播放将在新的窗口渲染。 使用场景：视频播放时的窗口渲染（纯音频播放时不涉及）。 使用示例： 通过getXComponentSurfaceId接口创建surfaceId。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop url

```cangjie
public mut prop url: ?String
```

**功能：** 媒体URL，只允许在idle状态下设置。不设置时播放器无播放源，无法播放。 支持的视频格式：mp4、mpeg-ts、mkv。 支持的音频格式：m4a、aac、mp3、ogg、wav、flac、amr、ape。 支持路径示例： 1. fd类型播放：fd://xx。 2. http网络播放：`http://xx`。 3. https网络播放：`https://xx`。 4. HLS网络播放路径：`http://xx`或者`https://xx`。 - 设置网络播放路径，需声明权限：ohos.permission.INTERNET，相关错误码：201权限校验失败。 - 将资源句柄传递给AVPlayer实例之后，请不要通过该资源句柄做其他读写操作，包括但不限于将同一个资源句柄传递给多个AVPlayer / [AVMetadataExtractor](#class-avmetadataextractor) / [AVImageGenerator](#class-avimagegenerator) / [AVTranscoder](#class-avtranscoder)。同一时间通过同一个资源句柄读写文件时存在竞争关系，将导致媒体播放器数据获取异常。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop videoScaleType

```cangjie
public mut prop videoScaleType: ?VideoScaleType
```

**功能：** 视频缩放模式，默认VideoScaleTypeFit，动态属性。 只允许在prepared、playing、paused或completed状态下设置。

**类型：** ?[VideoScaleType](#enum-videoscaletype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### prop width

```cangjie
public prop width: Int32
```

**功能：** 视频宽，单位为像素（px），可查询参数。 返回为（0）表示无效值，prepared、playing、paused或completed状态下有效。

**类型：** Int32

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### func addSubtitleFromUrl(String, AsyncCallback\<Unit>)

```cangjie
public func addSubtitleFromUrl(url: String, callback: AsyncCallback<Unit>): Unit
```

**功能：** 依据URL为视频添加外挂字幕，当前仅支持与视频资源同时设置（在AVPlayer设置fdSrc视频资源后设置外挂字幕）。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|url|String|是|-|外挂字幕文件地址。支持http/https网络地址和本地文件路径。当前支持的字幕文件格式包括srt、vtt等常见格式。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.addSubtitleFromUrl("https://example.com/demo.mp4", callback)
    }
}

```

### func deselectTrack(Int32, AsyncCallback\<Unit>)

```cangjie
public func deselectTrack(index: Int32, callback: AsyncCallback<Unit>): Unit
```

**功能：** 使用AVPlayer播放多音轨视频时取消指定音视频轨道播放。可以在prepared/playing/paused状态下调用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int32|是|-|多音视频资源的轨道索引，来自getTrackDescription接口所获取的轨道信息MediaDescription。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.deselectTrack(0, callback)
    }
}

```

### func getPlaybackInfo(AsyncCallback\<PlaybackInfo>)

```cangjie
public func getPlaybackInfo(callback: AsyncCallback<PlaybackInfo>): Unit
```

**功能：** 获取播放过程信息，可以在prepared/playing/paused状态调用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[PlaybackInfo](#type-playbackinfo)>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.PlaybackInfo
import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<PlaybackInfo> = { err: Option<BusinessException>, data: Option<PlaybackInfo> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.getPlaybackInfo(callback)
    }
}

```

### func getSelectedTracks(AsyncCallback\<Array\<Int32>>)

```cangjie
public func getSelectedTracks(callback: AsyncCallback<Array<Int32>>): Unit
```

**功能：** 获取已选择的音视频轨道索引，可以在prepared/playing/paused状态调用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Array\<Int32>>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Array<Int32>> = { err: Option<BusinessException>, data: Option<Array<Int32>> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.getSelectedTracks(callback)
    }
}

```

### func getTrackDescription(AsyncCallback\<Array\<MediaDescription>>)

```cangjie
public func getTrackDescription(callback: AsyncCallback<Array<MediaDescription>>): Unit
```

**功能：** 获取音视频轨道信息，可以在prepared/playing/paused状态调用。获取所有音视频轨道信息，应在数据加载回调后调用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Array\<[MediaDescription](#type-mediadescription)>>|是|-|回调函数，当获取音视频轨道信息成功，err为undefined，data为获取到的MediaDescription数组；否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.MediaDescription
import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Array<MediaDescription>> = { err: Option<BusinessException>, data: Option<Array<MediaDescription>> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.getTrackDescription(callback)
    }
}

```

### func offAmplitudeUpdate(?Callback1Argument\<Array\<Float32>>)

```cangjie
public func offAmplitudeUpdate(callback!: ?Callback1Argument<Array<Float32>> = None): Unit
```

**功能：** 取消订阅获取音频最大电平值事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<Float32>>|否|None|**命名参数。** 取消音频最大电平值更新事件回调方法。如果填写该参数，仅取消注册此回调方法，否则取消注册amplitudeUpdate事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offAmplitudeUpdate()
    }
}

```

### func offAudioInterrupt(?Callback1Argument\<InterruptEvent>)

```cangjie
public func offAudioInterrupt(callback!: ?Callback1Argument<InterruptEvent> = None): Unit
```

**功能：** 取消监听音频焦点变化事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<InterruptEvent>|否|None|**命名参数。** 音频焦点变化事件回调方法。如果填写该参数，仅取消注册此回调方法，否则取消注册audioInterrupt事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offAudioInterrupt()
    }
}

```

### func offAudioOutputDeviceChangeWithInfo(?Callback1Argument\<AudioStreamDeviceChangeInfo>)

```cangjie
public func offAudioOutputDeviceChangeWithInfo(callback!: ?Callback1Argument<AudioStreamDeviceChangeInfo> = None): Unit
```

**功能：** 取消订阅监听音频流输出设备变化及原因。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<AudioStreamDeviceChangeInfo>|否|None|**命名参数。** 回调函数，返回当前音频流的输出设备描述信息及变化原因。如果填写该参数，仅取消注册此回调方法，否则取消注册audioOutputDeviceChangeWithInfo事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offAudioOutputDeviceChangeWithInfo()
    }
}

```

### func offAvailableBitrates(?Callback1Argument\<Array\<Int32>>)

```cangjie
public func offAvailableBitrates(callback!: ?Callback1Argument<Array<Int32>> = None): Unit
```

**功能：** 取消监听HLS/DASH协议网络流可用的比特率列表，调用prepare后，上报此事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<Int32>>|否|None|**命名参数。** HLS/DASH协议网络流可用比特率上报事件回调方法，使用数组存放支持的比特率。如果数组长度为0，则不支持指定比特率。如果填写该参数，仅取消注册此回调方法，否则取消注册availableBitrates事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offAvailableBitrates()
    }
}

```

### func offBitrateDone(?Callback1Argument\<Int32>)

```cangjie
public func offBitrateDone(callback!: ?Callback1Argument<Int32> = None): Unit
```

**功能：** 取消监听setBitrate生效的事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32>|否|None|**命名参数。** setBitrate生效的事件回调方法，上报生效的比特率。如果填写该参数，仅取消注册此回调方法，否则取消注册bitrateDone事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offBitrateDone()
    }
}

```

### func offBufferingUpdate(?OnBufferingUpdateHandler)

```cangjie
public func offBufferingUpdate(callback!: ?OnBufferingUpdateHandler = None): Unit
```

**功能：** 取消监听音视频缓存更新事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[OnBufferingUpdateHandler](#type-onbufferingupdatehandler)|否|None|**命名参数。** 播放缓存事件回调方法。如果填写该参数，仅取消注册此回调方法，否则取消注册bufferingUpdate事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offBufferingUpdate()
    }
}

```

### func offDurationUpdate(?Callback1Argument\<Int32>)

```cangjie
public func offDurationUpdate(callback!: ?Callback1Argument<Int32> = None): Unit
```

**功能：** 取消监听播放资源的时长。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32>|否|None|**命名参数。** 回调函数。返回资源时长。如果填写该参数，仅取消注册此回调方法，否则取消注册durationUpdate事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offDurationUpdate()
    }
}

```

### func offEndOfStream(?Callback0Argument)

```cangjie
public func offEndOfStream(callback!: ?Callback0Argument = None): Unit
```

**功能：** 取消监听资源播放至结尾的事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|否|None|**命名参数。** 资源播放至结尾的事件回调方法。如果填写该参数，仅取消注册此回调方法，否则取消注册endOfStream事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offEndOfStream()
    }
}

```

### func offError(?Callback0Argument)

```cangjie
public func offError(callback!: ?Callback0Argument = None): Unit
```

**功能：** 取消监听播放的错误事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|否|None|**命名参数。** 错误事件回调方法，使用播放器的过程中发生错误，会提供错误码ID和错误信息。如果填写该参数，仅取消注册此回调方法，否则取消注册error事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offError()
    }
}

```

### func offPlaybackRateDone(?OnPlaybackRateDone)

```cangjie
public func offPlaybackRateDone(callback!: ?OnPlaybackRateDone = None): Unit
```

**功能：** 取消订阅播放速率设置完成事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[OnPlaybackRateDone](#type-onplaybackratedone)|否|None|**命名参数。** 播放速率设置完成事件的回调方法；填写时仅取消该回调，否则取消全部回调。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offPlaybackRateDone()
    }
}

```

### func offSeekDone(?Callback1Argument\<Int32>)

```cangjie
public func offSeekDone(callback!: ?Callback1Argument<Int32> = None): Unit
```

**功能：** 取消监听seek生效的事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32>|否|None|**命名参数。** 回调函数。seek生效的事件回调方法，只会上报用户请求的time位置。 视频播放：SeekMode会造成实际跳转位置与用户设置产生偏差，精准位置需要通过currentTime获取，事件回调的time仅代表完成用户某一次请求。如果填写该参数，仅取消注册此回调的方法，否则取消注册seekDone事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offSeekDone()
    }
}

```

### func offStartRenderFrame(?Callback0Argument)

```cangjie
public func offStartRenderFrame(callback!: ?Callback0Argument = None): Unit
```

**功能：** 取消监听视频播放开始首帧渲染的更新事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|否|None|**命名参数。** 视频播放开始首帧渲染事件回调方法。如果填写该参数，仅取消注册此回调方法，否则取消注册startRenderFrame事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offStartRenderFrame()
    }
}

```

### func offStateChange(?OnAVPlayerStateChangeHandle)

```cangjie
public func offStateChange(callback!: ?OnAVPlayerStateChangeHandle = None): Unit
```

**功能：** 取消监听播放状态机AVPlayerState切换的事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[OnAVPlayerStateChangeHandle](#type-onavplayerstatechangehandle)|否|None|**命名参数。** 状态机切换事件回调方法。取消注册监听stateChange事件的所有回调方法，不支持取消某个单个注册监听。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offStateChange()
    }
}

```

### func offSubtitleUpdate(?Callback1Argument\<SubtitleInfo>)

```cangjie
public func offSubtitleUpdate(callback!: ?Callback1Argument<SubtitleInfo> = None): Unit
```

**功能：** 取消订阅获取外挂字幕的事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[SubtitleInfo](#class-subtitleinfo)>|否|None|**命名参数。** 取消外挂字幕事件的回调方法。如果填写该参数，仅取消注册此回调方法，否则取消注册subtitleUpdate事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offSubtitleUpdate()
    }
}

```

### func offTimeUpdate(?Callback1Argument\<Int32>)

```cangjie
public func offTimeUpdate(callback!: ?Callback1Argument<Int32> = None): Unit
```

**功能：** 取消监听资源播放当前时间。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32>|否|None|**命名参数。** 回调函数。返回当前时间。如果填写该参数，仅取消注册此回调方法，否则取消注册timeUpdate事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offTimeUpdate()
    }
}

```

### func offTrackChange(?OnTrackChangeHandler)

```cangjie
public func offTrackChange(callback!: ?OnTrackChangeHandler = None): Unit
```

**功能：** 取消订阅获取轨道变更的事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[OnTrackChangeHandler](#type-ontrackchangehandler)|否|None|**命名参数。** 取消轨道变更事件的回调方法。如果填写该参数，仅取消注册此回调方法，否则取消注册trackChange事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offTrackChange()
    }
}

```

### func offTrackInfoUpdate(?Callback1Argument\<Array\<MediaDescription>>)

```cangjie
public func offTrackInfoUpdate(callback!: ?Callback1Argument<Array<MediaDescription>> = None): Unit
```

**功能：** 取消订阅获取轨道信息更新的事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<[MediaDescription](#type-mediadescription)>>|否|None|**命名参数。** 取消轨道信息更新事件的回调方法。如果填写该参数，仅取消注册此回调方法，否则取消注册trackInfoUpdate事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offTrackInfoUpdate()
    }
}

```

### func offVideoSizeChange(?OnVideoSizeChangeHandler)

```cangjie
public func offVideoSizeChange(callback!: ?OnVideoSizeChangeHandler = None): Unit
```

**功能：** 取消监听视频播放宽高变化事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[OnVideoSizeChangeHandler](#type-onvideosizechangehandler)|否|None|**命名参数。** 视频播放宽高变化事件回调方法。如果填写该参数，仅取消注册此回调方法，否则取消注册videoSizeChange事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offVideoSizeChange()
    }
}

```

### func offVolumeChange(?Callback1Argument\<Float32>)

```cangjie
public func offVolumeChange(callback!: ?Callback1Argument<Float32> = None): Unit
```

**功能：** 取消监听setVolume生效的事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Float32>|否|None|**命名参数。** setVolume生效的事件回调方法，上报生效的媒体音量。如果填写该参数，仅取消注册此回调方法，否则取消注册volumeChange事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offVolumeChange()
    }
}

```

### func onAmplitudeUpdate(Callback1Argument\<Array\<Float32>>)

```cangjie
public func onAmplitudeUpdate(callback: Callback1Argument<Array<Float32>>): Unit
```

**功能：** 订阅音频最大电平值（振幅强度），用于音频可视化等场景，音频资源播放时定时上报。电平值表示音频信号的瞬时振幅大小。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<Float32>>|是|-|音频最大电平值更新事件回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback1Argument<Array<Float32>> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Array<Float32>): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onAmplitudeUpdate(DemoCallback())
    }
}

```

### func onAudioInterrupt(Callback1Argument\<InterruptEvent>)

```cangjie
public func onAudioInterrupt(callback: Callback1Argument<InterruptEvent>): Unit
```

**功能：** 监听音频焦点变化事件，多个音视频资源同时播放时，会根据音频焦点模型InterruptMode触发此事件。应用需根据不同焦点变化事件作相应处理。具体可参考处理音频焦点事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<InterruptEvent>|是|-|音频焦点变化事件回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.InterruptEvent

class DemoCallback <: Callback1Argument<InterruptEvent> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: InterruptEvent): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onAudioInterrupt(DemoCallback())
    }
}

```

### func onAudioOutputDeviceChangeWithInfo(Callback1Argument\<AudioStreamDeviceChangeInfo>)

```cangjie
public func onAudioOutputDeviceChangeWithInfo(callback: Callback1Argument<AudioStreamDeviceChangeInfo>): Unit
```

**功能：** 订阅监听音频流输出设备变化及原因。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<AudioStreamDeviceChangeInfo>|是|-|回调函数，返回当前音频流的输出设备描述信息及变化原因。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioStreamDeviceChangeInfo

class DemoCallback <: Callback1Argument<AudioStreamDeviceChangeInfo> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: AudioStreamDeviceChangeInfo): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onAudioOutputDeviceChangeWithInfo(DemoCallback())
    }
}

```

### func onAvailableBitrates(Callback1Argument\<Array\<Int32>>)

```cangjie
public func onAvailableBitrates(callback: Callback1Argument<Array<Int32>>): Unit
```

**功能：** 监听HLS/DASH协议网络流可用的比特率列表，只会在切换prepared状态后上报。
使用场景：通过此事件获取可用比特率列表后，可以调用setBitrate方法指定播放比特率。如果数组长度为0，则不支持指定比特率。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<Int32>>|是|-|HLS/DASH协议网络流可用比特率上报事件回调方法，使用数组存放支持的比特率。如果数组长度为0，则不支持指定比特率。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback1Argument<Array<Int32>> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Array<Int32>): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onAvailableBitrates(DemoCallback())
    }
}

```

### func onBitrateDone(Callback1Argument\<Int32>)

```cangjie
public func onBitrateDone(callback: Callback1Argument<Int32>): Unit
```

**功能：** 监听setBitrate生效的事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32>|是|-|setBitrate生效的事件回调方法，上报生效的比特率。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback1Argument<Int32> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onBitrateDone(DemoCallback())
    }
}

```

### func onBufferingUpdate(OnBufferingUpdateHandler)

```cangjie
public func onBufferingUpdate(callback: OnBufferingUpdateHandler): Unit
```

**功能：** 订阅音视频缓存更新事件，仅网络播放支持该订阅事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[OnBufferingUpdateHandler](#type-onbufferingupdatehandler)|是|-|播放缓存事件回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.BufferingInfoType
import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback2Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback2Argument<BufferingInfoType, Int32> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: BufferingInfoType, v2: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onBufferingUpdate(DemoCallback())
    }
}

```

### func onDurationUpdate(Callback1Argument\<Int32>)

```cangjie
public func onDurationUpdate(callback: Callback1Argument<Int32>): Unit
```

**功能：** 监听播放资源的时长，单位为毫秒（ms），用于刷新进度条长度，默认只在prepared上报一次，同时允许一些特殊码流刷新多次时长。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32>|是|-|回调函数。返回资源时长。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback1Argument<Int32> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onDurationUpdate(DemoCallback())
    }
}

```

### func onEndOfStream(Callback0Argument)

```cangjie
public func onEndOfStream(callback: Callback0Argument): Unit
```

**功能：** 监听资源播放至结尾的事件；如果用户设置loop=true，播放会跳转至开头重播；如果用户没有设置loop，会通过stateChange上报completed状态。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|是|-|资源播放至结尾的事件回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback0Argument {
    public init() {}
    public open func invoke(err: ?BusinessException): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onEndOfStream(DemoCallback())
    }
}

```

### func onError(Callback0Argument)

```cangjie
public func onError(callback: Callback0Argument): Unit
```

**功能：** 监听AVPlayer的错误事件，该事件仅用于错误提示，不需要用户停止播控动作。如果此时AVPlayerState也切至error状态，用户需要通过reset()或者release()退出播放操作。若调用reset()方法后，播放状态仍为error状态，建议直接调用release()方法，退出播放操作。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|是|-|错误事件回调方法，使用播放器的过程中发生错误，会提供错误码ID和错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，以下错误码的详细介绍请参见[通用错误码说明文档](../cj-errorcode-universal.md)和[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 201 | Permission denied. |
  | 801 | Capability not supported. |
  | 5400101 | No memory. |
  | 5400102 | Operation not allowed. |
  | 5400104 | Time out. |
  | 5400105 | Service died. |
  | 5400106 | Unsupported format. |
  | 5410002 | Seek continuous is unsupported. |
  | 5411001 | IO can not find host. |
  | 5411002 | IO connection timeout. |
  | 5411003 | IO network abnormal. |
  | 5411004 | IO network unavailable. |
  | 5411005 | IO no permission. |
  | 5411006 | IO request denied. |
  | 5411007 | IO resource not found. |
  | 5411008 | IO SSL client cert needed. |
  | 5411009 | IO SSL connect fail. |
  | 5411010 | IO SSL server cert untrusted. |
  | 5411011 | IO unsupported request. |
  | 5411012 | Http cleartext traffic is not permitted. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback0Argument {
    public init() {}
    public open func invoke(err: ?BusinessException): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onError(DemoCallback())
    }
}

```

### func onPlaybackRateDone(OnPlaybackRateDone)

```cangjie
public func onPlaybackRateDone(callback: OnPlaybackRateDone): Unit
```

**功能：** 订阅播放速率设置完成事件，回调返回设置后的播放速率。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[OnPlaybackRateDone](#type-onplaybackratedone)|是|-|播放速率设置完成事件的回调方法，上报设置后的播放速率。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback1Argument<Float64> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Float64): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onPlaybackRateDone(DemoCallback())
    }
}

```

### func onSeekDone(Callback1Argument\<Int32>)

```cangjie
public func onSeekDone(callback: Callback1Argument<Int32>): Unit
```

**功能：** 监听seek方法生效的事件。调用seek方法后，会通过此事件确认是否生效。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32>|是|-|回调函数。seek生效的事件回调方法，只会上报用户请求的time位置。 视频播放：SeekMode会造成实际跳转位置与用户设置产生偏差，精准位置需要通过currentTime获取，事件回调的time仅代表完成用户某一次请求。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback1Argument<Int32> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onSeekDone(DemoCallback())
    }
}

```

### func onStartRenderFrame(Callback0Argument)

```cangjie
public func onStartRenderFrame(callback: Callback0Argument): Unit
```

**功能：** 订阅视频播放开始首帧渲染的更新事件，仅视频播放支持该订阅事件，该事件仅代表播放服务将第一帧画面送显示模块，实际效果依赖显示服务渲染性能。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|是|-|视频播放开始首帧渲染事件回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback0Argument {
    public init() {}
    public open func invoke(err: ?BusinessException): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onStartRenderFrame(DemoCallback())
    }
}

```

### func onStateChange(OnAVPlayerStateChangeHandle)

```cangjie
public func onStateChange(callback: OnAVPlayerStateChangeHandle): Unit
```

**功能：** 注册监听播放状态机AVPlayerState切换的事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[OnAVPlayerStateChangeHandle](#type-onavplayerstatechangehandle)|是|-|状态机切换事件回调方法，若存在多次注册监听，则最后一次注册监听生效。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVPlayerState
import kit.MediaKit.StateChangeReason
import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback2Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback2Argument<AVPlayerState, StateChangeReason> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: AVPlayerState, v2: StateChangeReason): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onStateChange(DemoCallback())
    }
}

```

### func onSubtitleUpdate(Callback1Argument\<SubtitleInfo>)

```cangjie
public func onSubtitleUpdate(callback: Callback1Argument<SubtitleInfo>): Unit
```

**功能：** 订阅外挂字幕事件，当有外挂字幕时，会通过订阅的回调方法通知用户。用户只能订阅一个外挂字幕事件的回调方法，当用户重复订阅时，以最后一次订阅的回调接口为准。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[SubtitleInfo](#class-subtitleinfo)>|是|-|外挂字幕事件回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.SubtitleInfo
import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback1Argument<SubtitleInfo> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: SubtitleInfo): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onSubtitleUpdate(DemoCallback())
    }
}

```

### func onTimeUpdate(Callback1Argument\<Int32>)

```cangjie
public func onTimeUpdate(callback: Callback1Argument<Int32>): Unit
```

**功能：** 监听资源播放当前时间，单位为毫秒（ms），用于刷新进度条当前位置，默认每隔100ms上报一次，因用户操作（seek）产生的时间变化会立刻上报。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32>|是|-|回调函数。返回当前播放时间，单位为毫秒（ms）。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback1Argument<Int32> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onTimeUpdate(DemoCallback())
    }
}

```

### func onTrackChange(OnTrackChangeHandler)

```cangjie
public func onTrackChange(callback: OnTrackChangeHandler): Unit
```

**功能：** 订阅轨道变更事件，当播放的轨道变更时，会通过订阅的回调方法通知用户。用户只能订阅一个轨道变更事件的回调方法，当用户重复订阅时，以最后一次订阅的回调接口为准。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[OnTrackChangeHandler](#type-ontrackchangehandler)|是|-|轨道变更事件回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback2Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback2Argument<Int32, Bool> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Int32, v2: Bool): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onTrackChange(DemoCallback())
    }
}

```

### func onTrackInfoUpdate(Callback1Argument\<Array\<MediaDescription>>)

```cangjie
public func onTrackInfoUpdate(callback: Callback1Argument<Array<MediaDescription>>): Unit
```

**功能：** 订阅轨道信息更新事件，当播放的轨道有更新时，会通过订阅的回调方法通知用户。用户只能订阅一个轨道变更事件的回调方法，当用户重复订阅时，以最后一次订阅的回调接口为准。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<[MediaDescription](#type-mediadescription)>>|是|-|轨道信息更新事件回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.MediaDescription
import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback1Argument<Array<MediaDescription>> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Array<MediaDescription>): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onTrackInfoUpdate(DemoCallback())
    }
}

```

### func onVideoSizeChange(OnVideoSizeChangeHandler)

```cangjie
public func onVideoSizeChange(callback: OnVideoSizeChangeHandler): Unit
```

**功能：** 监听视频播放宽高变化事件，仅视频播放支持该订阅事件，默认只在prepared状态上报一次，但HLS协议码流会在切换分辨率时上报。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[OnVideoSizeChangeHandler](#type-onvideosizechangehandler)|是|-|视频播放宽高变化事件回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback2Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback2Argument<Int32, Int32> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Int32, v2: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onVideoSizeChange(DemoCallback())
    }
}

```

### func onVolumeChange(Callback1Argument\<Float32>)

```cangjie
public func onVolumeChange(callback: Callback1Argument<Float32>): Unit
```

**功能：** 监听setVolume方法生效的事件。调用setVolume方法后，会通过此事件确认是否生效。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Float32>|是|-|setVolume生效的事件回调方法，上报生效的媒体音量。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback1Argument<Float32> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Float32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onVolumeChange(DemoCallback())
    }
}

```

### func pause(AsyncCallback\<Unit>)

```cangjie
public func pause(callback: AsyncCallback<Unit>): Unit
```

**功能：** 暂停播放音视频资源，只能在playing状态调用。
必须在play之后调用，调用成功后进入paused状态，之后可以通过调用play接口恢复播放。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|暂停播放的回调方法。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.pause(callback)
    }
}

```

### func play(AsyncCallback\<Unit>)

```cangjie
public func play(callback: AsyncCallback<Unit>): Unit
```

**功能：** 开始播放音视频资源，只能在prepared/paused/completed状态调用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|开始播放的回调方法。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，以下错误码的详细介绍请参见[通用错误码说明文档](../cj-errorcode-universal.md)和[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :---- |
  | 801 | Capability not supported. Return by callback. |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.play(callback)
    }
}

```

### func prepare(AsyncCallback\<Unit>)

```cangjie
public func prepare(callback: AsyncCallback<Unit>): Unit
```

**功能：** 准备播放音频/视频。该方法会初始化解码器、解析媒体资源信息、准备音视频输出设备等，为播放做准备工作。需在stateChange事件成功触发至initialized状态后，才能调用。
必须在play之前调用，调用成功后进入prepared状态，之后可调用play接口开始播放。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|准备播放的回调方法。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400106 | Unsupported format. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.prepare(callback)
    }
}

```

### func release(AsyncCallback\<Unit>)

```cangjie
public func release(callback: AsyncCallback<Unit>): Unit
```

**功能：** 应用需要根据实际业务需求创建AVPlayer对象，播放结束后及时调用release()方法释放资源，避免同时持有过多实例导致内存消耗过大，否则可能导致系统终止应用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|销毁播放的回调方法。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.release(callback)
    }
}

```

### func reset(AsyncCallback\<Unit>)

```cangjie
public func reset(callback: AsyncCallback<Unit>): Unit
```

**功能：** 重置播放，将播放器恢复到idle状态并清除已设置的媒体资源，只能在initialized/prepared/playing/paused/completed/stopped/error状态调用。
必须在非released状态下调用，调用成功后进入idle状态。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|重置播放的回调方法。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.reset(callback)
    }
}

```

### func seek(Int32, ?SeekMode)

```cangjie
public func seek(timeMs: Int32, mode!: ?SeekMode = None): Unit
```

**功能：** 跳转到指定播放位置，只能在prepared/playing/paused/completed状态调用，可以通过[onSeekDone](#func-onseekdonecallback1argumentint32)事件确认是否生效。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|timeMs|Int32|是|-|指定的跳转时间节点，单位为毫秒（ms），取值范围为0, [duration]。 当模式为SeekContinuous时，可以取值-1，表示SeekContinuous模式结束。该值必须为整数。|
|mode|?[SeekMode](#enum-seekmode)|否|None|**命名参数。** 基于视频I帧的跳转模式，默认值为SeekPrevSync模式，仅在视频资源播放时设置。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.SeekMode
import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.seek(0, mode: Some(SeekMode.SeekNextSync))
    }
}

```

### func selectTrack(Int32, AsyncCallback\<Unit>, ?SwitchMode)

```cangjie
public func selectTrack(index: Int32, callback: AsyncCallback<Unit>, mode!: ?SwitchMode = None): Unit
```

**功能：** 使用AVPlayer播放多音视频轨资源时，允许用户以指定模式切换到指定轨道以继续播放。可以在prepared/playing/paused状态下调用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int32|是|-|多音视频资源的轨道索引。该值必须为整数。 可通过getTrackDescription接口返回的音视频轨道信息MediaDescription中读取的key为MdKeyTrackIndex所对应的值。 每个key值的Object类型和范围，请参考MediaDescriptionKey对应Key值的说明。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|
|mode|?[SwitchMode](#enum-switchmode)|否|None|**命名参数。** 切换轨道的模式。仅在DASH和HLS协议网络流视频轨切换时生效，Smooth表示平滑切换（在片段末尾切换），IMMEDIATE表示立即切换，默认值为Smooth。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.SwitchMode
import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.selectTrack(0, callback, mode: Some(SwitchMode.Smooth))
    }
}

```

### func setBitrate(Int32)

```cangjie
public func setBitrate(bitrate: Int32): Unit
```

**功能：** 设置比特率，以播放所指定比特率的流媒体资源，当前仅对HLS/DASH协议网络流有效。默认情况下，AVPlayer会根据网络连接速度选择合适的比特率。只能在prepared/playing/paused/completed状态调用，可以通过bitrateDone事件确认是否生效。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|bitrate|Int32|是|-|指定比特率，单位为比特每秒（bps）。 须通过availableBitrates事件获得当前HLS/DASH协议网络流可用的比特率列表，如果用户指定的比特率不在此列表中，则播放器将从可用比特率列表中选择最接近的比特率。 如果通过availableBitrates事件获得的比特率列表长度为0，则不支持指定比特率，也不会产生bitrateDone回调。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.setBitrate(0)
    }
}

```

### func setMediaMuted(MediaType, Bool, AsyncCallback\<Unit>)

```cangjie
public func setMediaMuted(mediaType: MediaType, muted: Bool, callback: AsyncCallback<Unit>): Unit
```

**功能：** 设置音频静音/取消音频静音，
只能在prepared/playing/paused/completed状态下调用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|mediaType|[MediaType](#enum-mediatype)|是|-|媒体类型枚举，决定静音或画面显示的控制范围。 API版本12-19：仅支持MediaTypeAud，影响音频静音。 API版本20及以后：支持MediaTypeVid，影响视频画面显示。|
|muted|Bool|是|-|API版本12-19：仅支持设置音频播放策略，表示音频是否静音播放。true为静音播放，false为取消静音播放。 API版本20及以后：增加支持设置视频播放策略，表示视频画面是否关闭。true为关闭画面，false为恢复画面。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.MediaType
import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.setMediaMuted(MediaType.MediaTypeUnsupported, true, callback)
    }
}

```

### func setPlaybackStrategy(PlaybackStrategy, AsyncCallback\<Unit>)

```cangjie
public func setPlaybackStrategy(strategy: PlaybackStrategy, callback: AsyncCallback<Unit>): Unit
```

**功能：** 设置播放策略，只能在initialized状态下调用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|strategy|[PlaybackStrategy](#class-playbackstrategy)|是|-|播放策略配置对象，用于设置播放器的各项参数，如preferredWidth、preferredHeight、preferredBufferDuration、preferredHdr、mutedMediaType等，以优化播放体验。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.PlaybackStrategy
import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.setPlaybackStrategy(PlaybackStrategy(), callback)
    }
}

```

### func setVolume(Float32)

```cangjie
public func setVolume(volume: Float32): Unit
```

**功能：** 设置媒体播放音量，只能在prepared/playing/paused/completed状态调用，可以通过[onVolumeChange](#func-onvolumechangecallback1argumentfloat32)事件确认是否生效。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|volume|Float32|是|-|指定的相对音量大小，取值范围为[0.00, 1.00]，1表示最大音量，即100%。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        obj.setVolume(0.8)
    }
}

```

### func stop(AsyncCallback\<Unit>)

```cangjie
public func stop(callback: AsyncCallback<Unit>): Unit
```

**功能：** 停止播放音视频资源，只能在prepared、playing、paused或completed状态调用，调用成功后进入stopped状态。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVPlayer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVPlayer { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.stop(callback)
    }
}

```

## class AVRecorder

```cangjie
public class AVRecorder {}
```

**功能：** AVRecorder是音视频录制管理类，用于音视频录制的全流程管理，支持音频录制、视频录制及音视频混合录制，可灵活配置编码参数、添加水印、设置元数据、监听录制状态和错误事件等。适用于录制音视频并保存到文件的场景，包括需要在音频流打断期间保持录制连续性、实时监控音频振幅等场景。在调用AVRecorder的方法前，需要先调用createAVRecorder接口构建一个AVRecorder实例。典型录制流程：[createAVRecorder](#func-createavrecorderasynccallbackavrecorder) → prepare → getInputSurface（纯视频/音视频录制时） → start → pause/resume → stop → release。

- 相机视频录制功能需配合相机模块使用，相机模块接口的使用详情请参考相机管理。
- 使用相机进行视频录制时，需要与相机模块配合，相机模块接口的使用详情见相机管理。
音视频录制示例可参考：音频录制开发指导、视频录制开发指导。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop state

```cangjie
public prop state: AVRecorderState
```

**功能：** 音视频录制的状态。

**类型：** [AVRecorderState](#enum-avrecorderstate)

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### func getAudioCapturerMaxAmplitude(AsyncCallback\<Int32>)

```cangjie
public func getAudioCapturerMaxAmplitude(callback: AsyncCallback<Int32>): Unit
```

**功能：** 获取当前音频最大振幅。适用于需要实时监控音频振幅的场景，如录音音量可视化显示、音频质量检测等。
必须在prepare和stop之间调用。
调用接口时，获取到的返回值是上一次获取最大振幅的时刻到当前这段区间内的音频最大振幅。例如，在1s时获取了一次最大振幅，到2s时再获取到的最大振幅是1-2s这个区间里面的最大值。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Int32>|是|-|回调函数。获取当前音频最大振幅成功时，err为undefined，data为获取到的最大振幅，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Int32> = { err: Option<BusinessException>, data: Option<Int32> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.getAudioCapturerMaxAmplitude(callback)
    }
}

```

### func getAvailableEncoder(AsyncCallback\<Array\<EncoderInfo>>)

```cangjie
public func getAvailableEncoder(callback: AsyncCallback<Array<EncoderInfo>>): Unit
```

**功能：** 获取可用的编码器参数。适用于需要根据设备能力选择合适编码器的场景。
必须在非released/error状态下调用。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Array\<[EncoderInfo](#class-encoderinfo)>>|是|-|回调函数。获取可用的编码器参数成功时，err为undefined，data为获取到的编码器参数，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.EncoderInfo
import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Array<EncoderInfo>> = { err: Option<BusinessException>, data: Option<Array<EncoderInfo>> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.getAvailableEncoder(callback)
    }
}

```

### func getAVRecorderConfig(AsyncCallback\<AVRecorderConfig>)

```cangjie
public func getAVRecorderConfig(callback: AsyncCallback<AVRecorderConfig>): Unit
```

**功能：** 获取实时的配置参数。适用于需要确认录制配置是否正确应用的场景，如调试录制参数、验证配置生效情况等。
必须在prepare之后调用。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVRecorderConfig](#class-avrecorderconfig)>|是|-|回调函数。获取实时配置的参数成功时，err为undefined，data为获取到的配置参数，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVRecorderConfig
import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<AVRecorderConfig> = { err: Option<BusinessException>, data: Option<AVRecorderConfig> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.getAVRecorderConfig(callback)
    }
}

```

### func getCurrentAudioCapturerInfo(AsyncCallback\<AudioCapturerChangeInfo>)

```cangjie
public func getCurrentAudioCapturerInfo(callback: AsyncCallback<AudioCapturerChangeInfo>): Unit
```

**功能：** 获取当前音频采集参数。适用于需要确认当前音频采集设备类型或验证音频配置的场景。
必须在prepare和stop之间调用。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<AudioCapturerChangeInfo>|是|-|回调函数。当获取音频采集参数成功时，err为undefined，data为获取到的audio.AudioCapturerChangeInfo，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioCapturerChangeInfo

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<AudioCapturerChangeInfo> = { err: Option<BusinessException>, data: Option<AudioCapturerChangeInfo> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.getCurrentAudioCapturerInfo(callback)
    }
}

```

### func getInputSurface(AsyncCallback\<String>)

```cangjie
public func getInputSurface(callback: AsyncCallback<String>): Unit
```

**功能：** 获得录制需要的surface。适用于纯视频或音视频录制时需要获取surface传递视频数据的场景。相机视频录制功能需配合相机模块使用，详情请参考相机管理。
开发者从此surface中获取surfaceBuffer，填入待录制的视频数据。填入的视频数据需要携带时间戳（单位ns）和buffer size，时间戳的起始时间以系统启动时间为基准。
必须在prepare和start之间调用。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<String>|是|-|回调函数。当获取surface成功，err为undefined，data为获取到的surfaceId，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<String> = { err: Option<BusinessException>, data: Option<String> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.getInputSurface(callback)
    }
}

```

### func offAudioCapturerChange(?Callback1Argument\<AudioCapturerChangeInfo>)

```cangjie
public func offAudioCapturerChange(callback!: ?Callback1Argument<AudioCapturerChangeInfo> = None): Unit
```

**功能：** 取消订阅录音配置变化的回调事件。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<AudioCapturerChangeInfo>|否|None|**命名参数。** 回调函数，用于接收变化后的录音配置全量信息。如果指定参数则取消对应callback（callback对象不能是匿名函数），否则取消所有callback。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offAudioCapturerChange()
    }
}

```

### func offError(?Callback0Argument)

```cangjie
public func offError(callback!: ?Callback0Argument = None): Unit
```

**功能：** 取消订阅录制错误事件。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|否|None|**命名参数。** 录制错误事件的回调方法；填写时仅取消该回调，否则取消全部回调。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offError()
    }
}

```

### func offStateChange(?OnAVRecorderStateChangeHandler)

```cangjie
public func offStateChange(callback!: ?OnAVRecorderStateChangeHandler = None): Unit
```

**功能：** 取消订阅录制状态机切换事件。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[OnAVRecorderStateChangeHandler](#type-onavrecorderstatechangehandler)|否|None|**命名参数。** 录制状态变化事件的回调方法；填写时仅取消该回调，否则取消全部回调。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offStateChange()
    }
}

```

### func onAudioCapturerChange(Callback1Argument\<AudioCapturerChangeInfo>)

```cangjie
public func onAudioCapturerChange(callback: Callback1Argument<AudioCapturerChangeInfo>): Unit
```

**功能：** 订阅录音配置变化的回调事件。当录音配置发生变化时，会触发回调返回变化后的录音配置全量信息。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<AudioCapturerChangeInfo>|是|-|回调函数，用于接收变化后的录音配置全量信息。回调参数为audioCapturerChangeInfo（变化后的录音配置信息，类型为audio.AudioCapturerChangeInfo）。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，以下错误码的详细介绍请参见[通用错误码说明文档](../cj-errorcode-universal.md)和[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |
  | 5400105 | Service died. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioCapturerChangeInfo

class DemoCallback <: Callback1Argument<AudioCapturerChangeInfo> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: AudioCapturerChangeInfo): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onAudioCapturerChange(DemoCallback())
    }
}

```

### func onError(Callback0Argument)

```cangjie
public func onError(callback: Callback0Argument): Unit
```

**功能：** 订阅录制错误事件，仅用于错误提示，不会改变录制状态。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|是|-|回调函数，用于接收事件通知。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，以下错误码的详细介绍请参见[通用错误码说明文档](../cj-errorcode-universal.md)和[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 201 | Permission denied. |
  | 801 | Capability not supported. |
  | 5400101 | No memory. |
  | 5400102 | Operation not allowed. |
  | 5400104 | Time out. |
  | 5400105 | Service died. |
  | 5400106 | Unsupported format. |
  | 5410002 | Seek continuous unsupported. |
  | 5411001 | IO can not find host. |
  | 5411002 | IO connection timeout. |
  | 5411003 | IO network abnormal. |
  | 5411004 | IO network unavailable. |
  | 5411005 | IO no permission. |
  | 5411006 | IO request denied. |
  | 5411007 | IO resource not found. |
  | 5411008 | IO SSL client cert needed. |
  | 5411009 | IO SSL connect fail. |
  | 5411010 | IO SSL server cert untrusted. |
  | 5411011 | IO unsupported request. |
  | 5411012 | Http cleartext traffic is not permitted. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback0Argument {
    public init() {}
    public open func invoke(err: ?BusinessException): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onError(DemoCallback())
    }
}

```

### func onStateChange(OnAVRecorderStateChangeHandler)

```cangjie
public func onStateChange(callback: OnAVRecorderStateChangeHandler): Unit
```

**功能：** 订阅录制状态机切换事件，回调返回新的录制状态和状态切换原因。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[OnAVRecorderStateChangeHandler](#type-onavrecorderstatechangehandler)|是|-|录制状态变化事件的回调方法，返回新的录制状态和状态变化原因。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，以下错误码的详细介绍请参见[通用错误码说明文档](../cj-errorcode-universal.md)和[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVRecorderState
import kit.MediaKit.StateChangeReason
import kit.MediaKit.createAVRecorder
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback2Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback2Argument<AVRecorderState, StateChangeReason> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: AVRecorderState, v2: StateChangeReason): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onStateChange(DemoCallback())
    }
}

```

### func pause(AsyncCallback\<Unit>)

```cangjie
public func pause(callback: AsyncCallback<Unit>): Unit
```

**功能：** 暂停录制。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。如果暂停录制成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.pause(callback)
    }
}

```

### func prepare(AVRecorderConfig, AsyncCallback\<Unit>)

```cangjie
public func prepare(config: AVRecorderConfig, callback: AsyncCallback<Unit>): Unit
```

**功能：** 准备录制。设置音视频录制的参数，并初始化录制上下文。

**需要权限：** ohos.permission.MICROPHONE

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|config|[AVRecorderConfig](#class-avrecorderconfig)|是|-|配置音视频录制的相关参数。音频录制时需设置audioSourceType，视频录制时需设置videoSourceType。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。当prepare接口成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，以下错误码的详细介绍请参见[通用错误码说明文档](../cj-errorcode-universal.md)和[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 201 | Permission denied. Return by callback. |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400106 | Unsupported format. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVRecorderConfig
import kit.MediaKit.AVRecorderProfile
import kit.MediaKit.ContainerFormatType
import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let profile = AVRecorderProfile()
        profile.fileFormat = ContainerFormatType.CftMpeg4
        let config = AVRecorderConfig(profile, "test.mp4")
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.prepare(config, callback)
    }
}

```

### func release(AsyncCallback\<Unit>)

```cangjie
public func release(callback: AsyncCallback<Unit>): Unit
```

**功能：** 释放音视频录制资源。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。当释放音视频录制资源成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.release(callback)
    }
}

```

### func reset(AsyncCallback\<Unit>)

```cangjie
public func reset(callback: AsyncCallback<Unit>): Unit
```

**功能：** 重置音视频录制，将录制器恢复至初始状态以便重新配置参数。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。当重置音视频录制成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.reset(callback)
    }
}

```

### func resume(AsyncCallback\<Unit>)

```cangjie
public func resume(callback: AsyncCallback<Unit>): Unit
```

**功能：** 恢复录制。
必须在pause之后调用，调用成功后进入started状态，之后可以再次调用pause接口暂停录制，或调用stop接口停止录制。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。如果恢复录制成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.resume(callback)
    }
}

```

### func start(AsyncCallback\<Unit>)

```cangjie
public func start(callback: AsyncCallback<Unit>): Unit
```

**功能：** 开始录制。
必须在prepare之后调用，调用成功后进入started状态。录制视频时，还需在getInputSurface接口调用成功后，才能调用此接口。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。如果开始录制成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.start(callback)
    }
}

```

### func stop(AsyncCallback\<Unit>)

```cangjie
public func stop(callback: AsyncCallback<Unit>): Unit
```

**功能：** 停止录制。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。如果停止录制成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.stop(callback)
    }
}

```

### func updateRotation(Int32, AsyncCallback\<Unit>)

```cangjie
public func updateRotation(rotation: Int32, callback: AsyncCallback<Unit>): Unit
```

**功能：** 更新视频旋转角度。适用于设备方向发生变化（如横竖屏切换）时需要动态调整录制视频旋转角度的场景。
必须在prepare和start之间调用。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|rotation|Int32|是|-|旋转角度，单位为度（°）。取值仅支持0°、90°、180°和270°。传入不支持的角度值时，返回错误码401。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVRecorder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVRecorder { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.updateRotation(0, callback)
    }
}

```

## class AVRecorderConfig

```cangjie
public class AVRecorderConfig {
    public init(
        profile: AVRecorderProfile,
        url: String,
        audioSourceType!: ?AudioSourceType = None,
        videoSourceType!: ?VideoSourceType = None,
        fileGenerationMode!: ?FileGenerationMode = None,
        metadata!: ?AVMetadata = None,
        maxDuration!: ?Int32 = None
    )
}
```

**功能：** 通过audioSourceType和videoSourceType区分纯音频录制、纯视频录制或音视频录制。纯音频录制时，仅需要设置audioSourceType；纯视频录制时，仅需要设置videoSourceType；音视频录制时，audioSourceType和videoSourceType均需要设置。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop audioSourceType

```cangjie
public mut prop audioSourceType: ?AudioSourceType
```

**功能：** 选择录制的音频源类型。选择音频录制时必填。

**类型：** ?[AudioSourceType](#enum-audiosourcetype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop fileGenerationMode

```cangjie
public mut prop fileGenerationMode: ?FileGenerationMode
```

**功能：** 创建媒体文件的模式。

**类型：** ?[FileGenerationMode](#enum-filegenerationmode)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop maxDuration

```cangjie
public mut prop maxDuration: ?Int32
```

**功能：** 设置录制的最大时长，单位为秒，有效值取值范围[1, 2^31-1]，无效输入会重置为最大值。录制到达设定时长后，录制会自动停止，并通过stateChange回调录制状态，[AVRecorderState](#enum-avrecorderstate) = 'stopped'，[StateChangeReason](#enum-statechangereason) = Background。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop metadata

```cangjie
public mut prop metadata: ?AVMetadata
```

**功能：** 设置元数据信息。详细内容请参考[AVMetadata](#class-avmetadata)。

**类型：** ?[AVMetadata](#class-avmetadata)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop profile

```cangjie
public mut prop profile: AVRecorderProfile
```

**功能：** 录制的profile，必要参数。

**类型：** [AVRecorderProfile](#class-avrecorderprofile)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop rotation

```cangjie
public mut prop rotation: ?Int32
```

**功能：** 录制的视频旋转角度，单位为度（°）。mp4格式支持0°、90°、180°和270°，默认值为0°。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop url

```cangjie
public mut prop url: String
```

**功能：** 录制输出URL：fd://xx (fd number)，必要参数。

**类型：** String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop videoSourceType

```cangjie
public mut prop videoSourceType: ?VideoSourceType
```

**功能：** 选择录制的视频源类型。选择视频录制时必填。

**类型：** ?[VideoSourceType](#enum-videosourcetype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### init(AVRecorderProfile, String, ?AudioSourceType, ?VideoSourceType, ?FileGenerationMode, ?AVMetadata, ?Int32)

```cangjie
public init(
        profile: AVRecorderProfile,
        url: String,
        audioSourceType!: ?AudioSourceType = None,
        videoSourceType!: ?VideoSourceType = None,
        fileGenerationMode!: ?FileGenerationMode = None,
        metadata!: ?AVMetadata = None,
        maxDuration!: ?Int32 = None
    )
```

**功能：** AVRecorderConfig的构造函数。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|profile|[AVRecorderProfile](#class-avrecorderprofile)|是|-|录制的profile，必要参数。|
|url|String|是|-|录制输出URL：fd://xx (fd number)，必要参数。|
|audioSourceType|?[AudioSourceType](#enum-audiosourcetype)|否|None|**命名参数。** 选择录制的音频源类型。选择音频录制时必填。|
|videoSourceType|?[VideoSourceType](#enum-videosourcetype)|否|None|**命名参数。** 选择录制的视频源类型。选择视频录制时必填。|
|fileGenerationMode|?[FileGenerationMode](#enum-filegenerationmode)|否|None|**命名参数。** 创建媒体文件的模式。|
|metadata|?[AVMetadata](#class-avmetadata)|否|None|**命名参数。** 设置元数据信息。详细内容请参考 [AVMetadata](#class-avmetadata)。|
|maxDuration|?Int32|否|None|**命名参数。** 设置录制的最大时长，单位为秒，有效值取值范围[1, 2^31-1]，无效输入会重置为最大值。录制到达设定时长后，录制会自动停止，并通过stateChange回调录制状态，[AVRecorderState](#enum-avrecorderstate) = 'stopped'，[StateChangeReason](#enum-statechangereason) = Background。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVRecorderConfig
import kit.MediaKit.AVRecorderProfile
import kit.MediaKit.ContainerFormatType
import kit.PerformanceAnalysisKit.Hilog

let profile = AVRecorderProfile()
profile.fileFormat = ContainerFormatType.CftMpeg4
let config = AVRecorderConfig(profile, "test.mp4")
Hilog.info(0, "MediaDemo", "url: ${config.url}")

```

## class AVRecorderProfile

```cangjie
public class AVRecorderProfile {}
```

**功能：** 音视频录制的配置文件。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop audioBitrate

```cangjie
public mut prop audioBitrate: ?Int32
```

**功能：** 音频编码比特率，选择音频录制时必填。单位为比特/秒（bit/s）。 取值范围： - AAC编码格式支持比特率范围[32000, 500000]。 - G711-mulaw编码格式支持比特率大小：64000。 - MP3编码格式取值范围[8000, 16000, 32000, 40000, 48000, 56000, 64000, 80000, 96000, 112000, 128000, 160000, 192000, 224000, 256000, 320000]。 当使用MP3编码格式时，采样率和比特率的映射关系： - 采样率使用16K以下时，对应比特率范围为[8000 - 64000]。 - 采样率使用16K\~32K时对应的比特率范围为[8000, 160000]。 - 采样率使用32K以上时对应的比特率范围为[32000, 320000]。 - AmrNb编码格式支持比特率范围[4750, 5150, 5900, 6700, 7400, 7950, 10200, 12200]。 - AmrWb编码格式支持比特率范围[6600, 8850, 12650, 14250, 15850, 18250, 19850, 23050, 23850]。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop audioChannels

```cangjie
public mut prop audioChannels: ?Int32
```

**功能：** 音频采集声道数，选择音频录制时必填。 - AAC编码格式取值范围[1, 2]。 - G711-mulaw编码格式支持大小：1。 - MP3编码格式取值范围[1, 2]。 - AMR-NB和AMR-WB编码格式支持大小：1。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop audioCodec

```cangjie
public mut prop audioCodec: ?CodecMimeType
```

**功能：** 音频编码格式，选择音频录制时必填。 当前支持AudioAac、AudioMp3、AudioG711mu、AudioAmrNb和AudioAmrWb。

**类型：** ?[CodecMimeType](#enum-codecmimetype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop audioSampleRate

```cangjie
public mut prop audioSampleRate: ?Int32
```

**功能：** 音频采样率，选择音频录制时必填。单位为赫兹（Hz）。 取值范围： - AAC编码支持采样率范围[8000, 11025, 12000, 16000, 22050, 24000, 32000, 44100, 48000, 64000, 88200, 96000]。 - G711-mulaw编码支持采样率大小：8000。 - MP3编码支持采样率范围[8000, 11025, 12000, 16000, 22050, 24000, 32000, 44100, 48000]。 - AmrNb编码支持采样率大小：8000。 - AmrWb编码支持采样率大小：16000。 可变比特率模式，码率仅作参考。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop enableTemporalScale

```cangjie
public mut prop enableTemporalScale: ?Bool
```

**功能：** 视频录制是否支持时域分层编码功能，选择视频录制时选填，enableTemporalScale默认为false。设置为true时，编码输出的码流中部分帧可以支持跳过不编码。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop fileFormat

```cangjie
public mut prop fileFormat: ContainerFormatType
```

**功能：** 文件的容器格式，必要参数。当前支持MP4、M4A、MP3、WAV、AMR、AAC封装格式，当前AAC音频封装默认为ADTS帧头格式。不支持在MP4封装格式下使用AudioMp3编码格式。

**类型：** [ContainerFormatType](#enum-containerformattype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop isHdr

```cangjie
public mut prop isHdr: ?Bool
```

**功能：** HDR编码，选择视频录制时选填。isHdr默认为false，对应编码格式没有要求，isHdr为true时，对应的编码格式必须为video/hevc。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop videoBitrate

```cangjie
public mut prop videoBitrate: ?Int32
```

**功能：** 视频编码比特率，选择视频录制时必填。取值范围[10000, 100000000]，单位为比特/秒（bit/s）。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop videoCodec

```cangjie
public mut prop videoCodec: ?CodecMimeType
```

**功能：** 视频编码格式，选择视频录制时必填。当前支持VideoAvc和VideoHevc。

**类型：** ?[CodecMimeType](#enum-codecmimetype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop videoFrameHeight

```cangjie
public mut prop videoFrameHeight: ?Int32
```

**功能：** 视频帧的高，选择视频录制时必填。取值范围[144, 4096]，单位为像素（px）。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop videoFrameRate

```cangjie
public mut prop videoFrameRate: ?Int32
```

**功能：** 视频帧率，选择视频录制时必填。推荐范围[1, 60]，单位为帧/秒（fps）。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop videoFrameWidth

```cangjie
public mut prop videoFrameWidth: ?Int32
```

**功能：** 视频帧的宽，选择视频录制时必填。取值范围[176, 4096]，单位为像素（px）。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

## class AVTranscoder

```cangjie
public class AVTranscoder {}
```

**功能：** 视频转码管理接口，用于视频转码。在调用AVTranscoder的方法前，需要先通过createAVTranscoder()构建一个AVTranscoder实例。
视频转码开发指导可参考：[使用AVTranscoder转码音视频](../../media/media/cj-avtranscoder.md)。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

### prop fdDst

```cangjie
public mut prop fdDst: Int32
```

**功能：** 目标媒体文件描述，通过该属性设置数据输出。在创建AVTranscoder实例后，必须设置fdSrc和fdDst属性。 - 将资源句柄（fd）传递给AVTranscoder实例之后，请不要通过该资源句柄做其他读写操作，包括但不限于将同一个资源句柄传递给多个AVPlayer/[AVMetadataExtractor](#class-avmetadataextractor)/[AVImageGenerator](#class-avimagegenerator)/[AVTranscoder](#class-avtranscoder)。 - 同一时间通过同一个资源句柄读写文件时存在竞争关系，将导致视频转码数据获取异常。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :---- |
  | 5400102 | Operation not allowed. |

### prop fdSrc

```cangjie
public mut prop fdSrc: AVFileDescriptor
```

**功能：** 源媒体文件描述，通过该属性设置数据源。 使用示例： 假设一个连续存储的媒体文件，地址偏移：0，字节长度：100。其文件描述为AVFileDescriptor{ fd = 资源句柄; offset = 0; length = 100; }。 - 将资源句柄（fd）传递给AVTranscoder实例之后，请不要通过该资源句柄做其他读写操作，包括但不限于将同一个资源句柄传递给多个AVPlayer/[AVMetadataExtractor](#class-avmetadataextractor)/[AVImageGenerator](#class-avimagegenerator)/[AVTranscoder](#class-avtranscoder)。 - 同一时间通过同一个资源句柄读写文件时存在竞争关系，将导致视频转码数据获取异常。

**类型：** [AVFileDescriptor](#class-avfiledescriptor)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :---- |
  | 5400102 | Operation not allowed. |

### func cancel(AsyncCallback\<Unit>)

```cangjie
public func cancel(callback: AsyncCallback<Unit>): Unit
```

**功能：** 取消视频转码。
需要在prepare()、start()、pause()或resume()事件成功触发后，才能调用cancel方法。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVFileDescriptor
import kit.MediaKit.createAVTranscoder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.fdSrc = AVFileDescriptor(0, offset: 0, length: -1)
        obj.fdDst = 1
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.cancel(callback)
    }
}

```

### func offComplete(?Callback0Argument)

```cangjie
public func offComplete(callback!: ?Callback0Argument = None): Unit
```

**功能：** 取消注册转码完成事件。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|否|None|**命名参数。** 完成事件回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVTranscoder

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offComplete()
    }
}

```

### func offError(?Callback0Argument)

```cangjie
public func offError(callback!: ?Callback0Argument = None): Unit
```

**功能：** 取消监听转码的错误事件。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|否|None|**命名参数。** 错误事件回调方法，转码过程中发生错误，会提供错误码ID和错误信息。如果填写该参数，仅取消注册此回调方法，否则取消注册error事件的所有回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVTranscoder

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offError()
    }
}

```

### func offProgressUpdate(?Callback1Argument\<Int32>)

```cangjie
public func offProgressUpdate(callback!: ?Callback1Argument<Int32> = None): Unit
```

**功能：** 取消注册转码进度更新事件。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32>|否|None|**命名参数。** 已注册的进度更新事件回调。由于当前回调注册时，仅会保留最后一次注册的回调，建议此参数缺省。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVTranscoder

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offProgressUpdate()
    }
}

```

### func onComplete(Callback0Argument)

```cangjie
public func onComplete(callback: Callback0Argument): Unit
```

**功能：** 注册转码完成事件，并通过注册的回调方法通知开发者。开发者只能注册一个完成事件的回调方法，当开发者重复注册同一回调时，重复注册将被忽略；注册不同的回调时，以最后一次注册的回调接口为准。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|是|-|回调函数，返回完成事件回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVTranscoder
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback0Argument {
    public init() {}
    public open func invoke(err: ?BusinessException): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onComplete(DemoCallback())
    }
}

```

### func onError(Callback0Argument)

```cangjie
public func onError(callback: Callback0Argument): Unit
```

**功能：** 监听AVTranscoder的错误事件，该事件仅用于错误提示。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|是|-|错误事件回调方法，转码过程中发生错误，会提供错误码ID和错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，以下错误码的详细介绍请参见[通用错误码说明文档](../cj-errorcode-universal.md)和[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 801 | Capability not supported. |
  | 5400101 | No memory. |
  | 5400102 | Operation not allowed. |
  | 5400103 | I/O error. |
  | 5400104 | Time out. |
  | 5400105 | Service died. |
  | 5400106 | Unsupported format. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVTranscoder
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback0Argument {
    public init() {}
    public open func invoke(err: ?BusinessException): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onError(DemoCallback())
    }
}

```

### func onProgressUpdate(Callback1Argument\<Int32>)

```cangjie
public func onProgressUpdate(callback: Callback1Argument<Int32>): Unit
```

**功能：** 注册转码进度更新事件，并通过注册的回调方法通知开发者。开发者只能注册一个进度更新事件的回调方法，当开发者重复注册同一回调时，重复注册将被忽略；注册不同的回调时，以最后一次注册的回调接口为准。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32>|是|-|回调函数，返回进度更新事件，函数中的参数number，表示当前转码百分比进度。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createAVTranscoder
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

class DemoCallback <: Callback1Argument<Int32> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onProgressUpdate(DemoCallback())
    }
}

```

### func pause(AsyncCallback\<Unit>)

```cangjie
public func pause(callback: AsyncCallback<Unit>): Unit
```

**功能：** 暂停视频转码。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVFileDescriptor
import kit.MediaKit.createAVTranscoder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.fdSrc = AVFileDescriptor(0, offset: 0, length: -1)
        obj.fdDst = 1
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.pause(callback)
    }
}

```

### func prepare(AVTranscoderConfig, AsyncCallback\<Unit>)

```cangjie
public func prepare(config: AVTranscoderConfig, callback: AsyncCallback<Unit>): Unit
```

**功能：** 进行视频转码的参数设置。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|config|[AVTranscoderConfig](#class-avtranscoderconfig)|是|-|配置视频转码的相关参数。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |
  | 5400106 | Unsupported format. Returned by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVFileDescriptor
import kit.MediaKit.AVTranscoderConfig
import kit.MediaKit.ContainerFormatType
import kit.MediaKit.createAVTranscoder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.fdSrc = AVFileDescriptor(0, offset: 0, length: -1)
        obj.fdDst = 1
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.prepare(AVTranscoderConfig(fileFormat: Some(ContainerFormatType.CftMpeg4)), callback)
    }
}

```

### func release(AsyncCallback\<Unit>)

```cangjie
public func release(callback: AsyncCallback<Unit>): Unit
```

**功能：** 释放视频转码资源。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVFileDescriptor
import kit.MediaKit.createAVTranscoder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.fdSrc = AVFileDescriptor(0, offset: 0, length: -1)
        obj.fdDst = 1
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.release(callback)
    }
}

```

### func resume(AsyncCallback\<Unit>)

```cangjie
public func resume(callback: AsyncCallback<Unit>): Unit
```

**功能：** 恢复视频转码。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVFileDescriptor
import kit.MediaKit.createAVTranscoder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.fdSrc = AVFileDescriptor(0, offset: 0, length: -1)
        obj.fdDst = 1
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.resume(callback)
    }
}

```

### func start(AsyncCallback\<Unit>)

```cangjie
public func start(callback: AsyncCallback<Unit>): Unit
```

**功能：** 开始视频转码。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|用于返回结果的回调。成功时`err`为`None`；失败时`err`包含错误信息。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVFileDescriptor
import kit.MediaKit.createAVTranscoder
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

createAVTranscoder { _, instance =>
    if (let Some(obj) <- instance) {
        obj.fdSrc = AVFileDescriptor(0, offset: 0, length: -1)
        obj.fdDst = 1
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.start(callback)
    }
}

```

## class AVTranscoderConfig

```cangjie
public class AVTranscoderConfig {
    public init(
        audioBitrate!: ?Int32 = None,
        audioCodec!: ?CodecMimeType = None,
        fileFormat!: ?ContainerFormatType,
        videoBitrate!: ?Int32 = None,
        videoCodec!: ?CodecMimeType = None,
        videoFrameWidth!: ?Int32 = None,
        videoFrameHeight!: ?Int32 = None
    )
}
```

**功能：** 表示视频转码的参数设置。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

### prop audioBitrate

```cangjie
public mut prop audioBitrate: ?Int32
```

**功能：** 输出音频的码率，单位为比特率（bps），支持范围[1, 500000]。默认设置为48Kbps。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

### prop audioCodec

```cangjie
public mut prop audioCodec: ?CodecMimeType
```

**功能：** 输出音频的编码格式，当前仅支持AAC。默认设置为AAC。

**类型：** ?[CodecMimeType](#enum-codecmimetype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

### prop fileFormat

```cangjie
public mut prop fileFormat: ContainerFormatType
```

**功能：** 输出视频文件的封装格式，当前支持MP4（视频转码）与M4A（纯音频转码）。

**类型：** [ContainerFormatType](#enum-containerformattype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

### prop videoBitrate

```cangjie
public mut prop videoBitrate: ?Int32
```

**功能：** 输出视频的码率，单位为比特率（bps）。默认码率按输出视频的分辨率设置，[240p, 480P]默认码率值为1Mbps，(480P, 720P]默认码率值为2Mbps，(720P, 1080P]默认码率值为4Mbps，1080P及以上默认值为8Mbps。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

### prop videoCodec

```cangjie
public mut prop videoCodec: ?CodecMimeType
```

**功能：** 输出视频的编码格式，当前仅支持AVC和HEVC。若源视频编码格式为HEVC，则默认设置为HEVC，否则默认设置为AVC。

**类型：** ?[CodecMimeType](#enum-codecmimetype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

### prop videoFrameHeight

```cangjie
public mut prop videoFrameHeight: ?Int32
```

**功能：** 输出视频帧的高，单位为像素（px），取值范围为[240, 2160]，且不得大于源视频帧的高，超出范围将在prepare阶段被拒绝。默认设置为源视频帧的高。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

### prop videoFrameWidth

```cangjie
public mut prop videoFrameWidth: ?Int32
```

**功能：** 输出视频帧的宽，单位为像素（px），取值范围为[240, 3840]，且不得大于源视频帧的宽，超出范围将在prepare阶段被拒绝。默认设置为源视频帧的宽。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

### init(?Int32, ?CodecMimeType, ?ContainerFormatType, ?Int32, ?CodecMimeType, ?Int32, ?Int32)

```cangjie
public init(
        audioBitrate!: ?Int32 = None,
        audioCodec!: ?CodecMimeType = None,
        fileFormat!: ?ContainerFormatType,
        videoBitrate!: ?Int32 = None,
        videoCodec!: ?CodecMimeType = None,
        videoFrameWidth!: ?Int32 = None,
        videoFrameHeight!: ?Int32 = None
    )
```

**功能：** AVTranscoderConfig的构造函数。

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|audioBitrate|?Int32|否|None|**命名参数。** 输出音频的码率，单位为比特率（bps），支持范围[1, 500000]。默认设置为48Kbps。|
|audioCodec|?[CodecMimeType](#enum-codecmimetype)|否|None|**命名参数。** 输出音频的编码格式，当前仅支持AAC。默认设置为AAC。|
|fileFormat|?[ContainerFormatType](#enum-containerformattype)|是|-|**命名参数。** 输出视频文件的封装格式，当前支持MP4（视频转码）与M4A（纯音频转码）。|
|videoBitrate|?Int32|否|None|**命名参数。** 输出视频的码率，单位为比特率（bps）。默认码率按输出视频的分辨率设置，[240p, 480P]默认码率值为1Mbps，(480P, 720P]默认码率值为2Mbps，(720P, 1080P]默认码率值为4Mbps，1080P及以上默认值为8Mbps。|
|videoCodec|?[CodecMimeType](#enum-codecmimetype)|否|None|**命名参数。** 输出视频的编码格式，当前仅支持AVC和HEVC。若源视频编码格式为HEVC，则默认设置为HEVC，否则默认设置为AVC。|
|videoFrameWidth|?Int32|否|None|**命名参数。** 输出视频帧的宽，单位为像素（px），取值范围为[240, 3840]，且不得大于源视频帧的宽，超出范围将在prepare阶段被拒绝。默认设置为源视频帧的宽。|
|videoFrameHeight|?Int32|否|None|**命名参数。** 输出视频帧的高，单位为像素（px），取值范围为[240, 2160]，且不得大于源视频帧的高，超出范围将在prepare阶段被拒绝。默认设置为源视频帧的高。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVTranscoderConfig
import kit.MediaKit.CodecMimeType
import kit.MediaKit.ContainerFormatType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

try {
    let obj = AVTranscoderConfig(audioBitrate: Some(48000), audioCodec: Some(CodecMimeType.AudioAac), fileFormat: Some(ContainerFormatType.CftMpeg4), videoBitrate: Some(1000000), videoCodec: Some(CodecMimeType.VideoAvc), videoFrameWidth: Some(320), videoFrameHeight: Some(240))
    Hilog.info(0, "MediaDemo", "created")
} catch (e: BusinessException) {
    Hilog.error(0, "MediaDemo", e.message)
}

```

## class EncoderInfo

```cangjie
public class EncoderInfo {}
```

**功能：** 编码器和规格参数。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop bitRate

```cangjie
public mut prop bitRate: ?EncoderInfoRange
```

**功能：** 比特率，包含该编码器的最大和最小值。单位为比特每秒（bit/s）。

**类型：** ?[EncoderInfoRange](#class-encoderinforange)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop channels

```cangjie
public mut prop channels: ?EncoderInfoRange
```

**功能：** 音频采集声道数，包含声道数的最大和最小值，仅音频编码器拥有。

**类型：** ?[EncoderInfoRange](#class-encoderinforange)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop encoderType

```cangjie
public mut prop encoderType: String
```

**功能：** 编码器类型。

**类型：** String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop frameRate

```cangjie
public mut prop frameRate: ?EncoderInfoRange
```

**功能：** 视频帧率，包含帧率的最大和最小值，仅视频编码器拥有。单位为帧率（FPS）。

**类型：** ?[EncoderInfoRange](#class-encoderinforange)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop height

```cangjie
public mut prop height: ?EncoderInfoRange
```

**功能：** 视频帧的高度，包含高度的最大和最小值，仅视频编码器拥有。单位为像素（px）。

**类型：** ?[EncoderInfoRange](#class-encoderinforange)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop mimeType

```cangjie
public mut prop mimeType: CodecMimeType
```

**功能：** 编码器MIME类型名称。

**类型：** [CodecMimeType](#enum-codecmimetype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop sampleRate

```cangjie
public mut prop sampleRate: ?Array<Int32>
```

**功能：** 音频采样率，包含所有可以使用的音频采样率值数组，具体数值依赖编码器类型，仅音频编码器拥有。单位为赫兹（Hz）。

**类型：** ?Array\<Int32>

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop width

```cangjie
public mut prop width: ?EncoderInfoRange
```

**功能：** 视频帧的宽度，包含宽度的最大和最小值，仅视频编码器拥有。单位为像素（px）。

**类型：** ?[EncoderInfoRange](#class-encoderinforange)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

## class Location

```cangjie
public class Location {}
```

**功能：** 视频录制的地理位置。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop latitude

```cangjie
public mut prop latitude: Float64
```

**功能：** 地理位置的纬度，取值范围为[-90, 90]。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop longitude

```cangjie
public mut prop longitude: Float64
```

**功能：** 地理位置的经度，取值范围为[-180, 180]。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## class PixelMapParams

```cangjie
public class PixelMapParams {
    public var width: Int32
    public var height: Int32
    public init(width!: Int32 = -1, height!: Int32 = -1)
}
```

**功能：** 获取视频缩略图时，输出缩略图的格式参数。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

### var height

```cangjie
public var height: Int32
```

**功能：** 输出的缩略图高度。应保证大于0且不大于原始视频高度。否则返回的缩略图不会进行缩放。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

### var width

```cangjie
public var width: Int32
```

**功能：** 输出的缩略图宽度。应保证大于0且不大于原始视频宽度。否则返回的缩略图不会进行缩放。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

### init(Int32, Int32)

```cangjie
public init(width!: Int32 = -1, height!: Int32 = -1)
```

**功能：** 构造缩略图的格式参数。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|width|Int32|否|-1|**命名参数。** 输出的缩略图宽度。应保证大于0且不大于原始视频宽度。否则返回的缩略图不会进行缩放。|
|height|Int32|否|-1|**命名参数。** 输出的缩略图高度。应保证大于0且不大于原始视频高度。否则返回的缩略图不会进行缩放。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.PixelMapParams
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

try {
    let obj = PixelMapParams(width: 300, height: 300)
    Hilog.info(0, "MediaDemo", "created")
} catch (e: BusinessException) {
    Hilog.error(0, "MediaDemo", e.message)
}

```

## class PlaybackStrategy

```cangjie
public class PlaybackStrategy {
    public init(
        preferredWidth!: ?UInt32 = None,
        preferredHeight!: ?UInt32 = None,
        preferredBufferDuration!: ?UInt32 = None,
        preferredHdr!: ?Bool = None,
        mutedMediaType!: ?MediaType = None,
        preferredAudioLanguage!: ?String = None,
        preferredSubtitleLanguage!: ?String = None
    )
}
```

**功能：** 播放策略。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop mutedMediaType

```cangjie
public mut prop mutedMediaType: ?MediaType
```

**功能：** 关闭输出的媒体类型。 对于API version 12-19，仅支持设置MediaType.MediaTypeAud。

**类型：** ?[MediaType](#enum-mediatype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop preferredAudioLanguage

```cangjie
public mut prop preferredAudioLanguage: ?String
```

**功能：** 播放策略首选音轨语言。dash场景下应用可按需设置。非dash场景暂不支持，建议缺省。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop preferredBufferDuration

```cangjie
public mut prop preferredBufferDuration: ?UInt32
```

**功能：** 播放策略首选缓冲持续时间，单位为秒（s），取值范围[1, 20]。超出范围时自动修正为边界值或使用默认值。

**类型：** ?UInt32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop preferredHdr

```cangjie
public mut prop preferredHdr: ?Bool
```

**功能：** 表示播放策略是否为hdr。true表示是，false表示不是，默认为false。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop preferredHeight

```cangjie
public mut prop preferredHeight: ?UInt32
```

**功能：** 播放策略首选高度，设置范围为大于0的整数，如1920，单位为像素（px）。

**类型：** ?UInt32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop preferredSubtitleLanguage

```cangjie
public mut prop preferredSubtitleLanguage: ?String
```

**功能：** 播放策略首选字幕语言。dash场景下应用可按需设置。非dash场景暂不支持，建议缺省。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop preferredWidth

```cangjie
public mut prop preferredWidth: ?UInt32
```

**功能：** 播放策略首选宽度，设置范围为大于0的整数，如1080，单位为像素（px）。

**类型：** ?UInt32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### init(?UInt32, ?UInt32, ?UInt32, ?Bool, ?MediaType, ?String, ?String)

```cangjie
public init(
        preferredWidth!: ?UInt32 = None,
        preferredHeight!: ?UInt32 = None,
        preferredBufferDuration!: ?UInt32 = None,
        preferredHdr!: ?Bool = None,
        mutedMediaType!: ?MediaType = None,
        preferredAudioLanguage!: ?String = None,
        preferredSubtitleLanguage!: ?String = None
    )
```

**功能：** PlaybackStrategy的构造函数。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|preferredWidth|?UInt32|否|None|**命名参数。** 播放策略首选宽度，设置范围为大于0的整数，如1080，单位为像素（px）。|
|preferredHeight|?UInt32|否|None|**命名参数。** 播放策略首选高度，设置范围为大于0的整数，如1920，单位为像素（px）。|
|preferredBufferDuration|?UInt32|否|None|**命名参数。** 播放策略首选缓冲持续时间，单位为秒（s），取值范围[1, 20]。超出范围时自动修正为边界值或使用默认值。|
|preferredHdr|?Bool|否|None|**命名参数。** 表示播放策略是否为hdr。true表示是，false表示不是，默认为false。|
|mutedMediaType|?[MediaType](#enum-mediatype)|否|None|**命名参数。** 关闭输出的媒体类型。 对于API version 12-19，仅支持设置MediaType.MediaTypeAud。|
|preferredAudioLanguage|?String|否|None|**命名参数。** 播放策略首选音轨语言。dash场景下应用可按需设置。非dash场景暂不支持，建议缺省。|
|preferredSubtitleLanguage|?String|否|None|**命名参数。** 播放策略首选字幕语言。dash场景下应用可按需设置。非dash场景暂不支持，建议缺省。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.MediaType
import kit.MediaKit.PlaybackStrategy
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

try {
    let obj = PlaybackStrategy(preferredWidth: Some(0), preferredHeight: Some(0), preferredBufferDuration: Some(0), preferredHdr: Some(true), mutedMediaType: Some(MediaType.MediaTypeUnsupported), preferredAudioLanguage: Some("test"), preferredSubtitleLanguage: Some("test"))
    Hilog.info(0, "MediaDemo", "created")
} catch (e: BusinessException) {
    Hilog.error(0, "MediaDemo", e.message)
}

```

## class PlayParameters

```cangjie
public class PlayParameters {
    public init(
        loop!: ?Int32 = None,
        rate!: ?AudioRendererRate = None,
        leftVolume!: ?Float32 = None,
        rightVolume!: ?Float32 = None,
        priority!: ?Int32 = None
    )
}
```

**功能：** 表示音频池播放参数设置。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

### prop leftVolume

```cangjie
public mut prop leftVolume: Float32
```

**功能：** 设置左声道音量。设置范围为[0.0, 1.0]，默认值为1.0。 当音量超过边界值时自动设置为边界值。

**类型：** Float32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

### prop loop

```cangjie
public mut prop loop: Int32
```

**功能：** 设置循环次数。 当loop≥0时，实际播放次数为loop+1。 当loop＜0时，表示一直循环。 默认值：0，表示仅播放一次。 当loop为浮点数时只截取整数部分。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

### prop priority

```cangjie
public mut prop priority: Int32
```

**功能：** 音频流播放的优先级。0为最低优先级，数值越大优先级越高。 通过相互比较数值大小确定播放优先级，设置范围为大于等于0的整数。默认值为0。 当优先级为负数时自动设置为0，为浮点数时只截取整数部分。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

### prop rightVolume

```cangjie
public mut prop rightVolume: Float32
```

**功能：** 设置右声道音量（当前不支持左右分别设置，将以左声道音量为准）。设置范围为[0.0, 1.0]，默认值为1.0。 当音量超过边界值时自动设置为边界值。

**类型：** Float32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

### init(?Int32, ?AudioRendererRate, ?Float32, ?Float32, ?Int32)

```cangjie
public init(
        loop!: ?Int32 = None,
        rate!: ?AudioRendererRate = None,
        leftVolume!: ?Float32 = None,
        rightVolume!: ?Float32 = None,
        priority!: ?Int32 = None
    )
```

**功能：** PlayParameters的构造函数。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|loop|?Int32|否|None|**命名参数。** 设置循环次数。 当loop≥0时，实际播放次数为loop+1。 当loop＜0时，表示一直循环。 默认值：0，表示仅播放一次。 当loop为浮点数时只截取整数部分。|
|rate|?AudioRendererRate|否|None|**命名参数。** 设置音频播放的倍速，具体倍速范围参照AudioRendererRate。默认值：RenderRateNormal，对应枚举值0。|
|leftVolume|?Float32|否|None|**命名参数。** 设置左声道音量。设置范围为[0.0, 1.0]，默认值为1.0。 当音量超过边界值时自动设置为边界值。|
|rightVolume|?Float32|否|None|**命名参数。** 设置右声道音量（当前不支持左右分别设置，将以左声道音量为准）。设置范围为[0.0, 1.0]，默认值为1.0。 当音量超过边界值时自动设置为边界值。|
|priority|?Int32|否|None|**命名参数。** 音频流播放的优先级。0为最低优先级，数值越大优先级越高。 通过相互比较数值大小确定播放优先级，设置范围为大于等于0的整数。默认值为0。 当优先级为负数时自动设置为0，为浮点数时只截取整数部分。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.AudioKit.AudioRendererRate
import kit.MediaKit.PlayParameters
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

try {
    let obj = PlayParameters(loop: Some(0), rate: Some(AudioRendererRate.RenderRateNormal), leftVolume: Some(0.8), rightVolume: Some(0.8), priority: Some(0))
    Hilog.info(0, "MediaDemo", "created")
} catch (e: BusinessException) {
    Hilog.error(0, "MediaDemo", e.message)
}

```

## class EncoderInfoRange

```cangjie
public class EncoderInfoRange {}
```

**功能：** 表示一个类型的范围。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop max

```cangjie
public mut prop max: Int32
```

**功能：** 范围的最大值。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### prop min

```cangjie
public mut prop min: Int32
```

**功能：** 范围的最小值。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

## class SoundPool

```cangjie
public class SoundPool {}
```

**功能：** 音频池提供了短音频的加载、播放、音量设置、循环设置、停止播放、资源卸载等功能。SoundPool适用于游戏音效、UI交互音效、通知音等需要快速响应和低延迟播放的场景。

- 当前页面仅包含本模块的系统接口，其他公开接口参考SoundPool（音频池）。
- 在使用SoundPool实例的方法时，建议开发者注册相关回调，主动获取当前状态变化。
- [onLoadComplete](#func-onloadcompletecallback1argumentint32)：监听资源加载完成。建议开发者监听此回调以确保音频在加载完成后进行播放。
- [onPlayFinished](#func-onplayfinishedcallback0argument)：监听播放完成。
- [onError](#func-onerrorcallback0argument)：监听错误事件。
- SoundPool目前不支持后台播放、设置音频打断等音频焦点策略和跳过音频头尾的静音帧。SoundPool低时延播放可参考[使用SoundPool播放短音频](../../media/media/cj-soundpool.md)。
SoundPool需要和本模块配合使用，需要先通过createSoundPool完成音频池实例的创建。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

### func load(String, AsyncCallback\<Int32>)

```cangjie
public func load(uri: String, callback: AsyncCallback<Int32>): Unit
```

**功能：** 加载音频资源。

- 将资源句柄（fd）或加载路径描述（uri）传递给音频池播放器之后，请不要通过该资源句柄或加载路径描述做其他读写操作，包括但不限于将同一个资源句柄或加载路径描述传递给多个音频池播放器。
- 同一时间通过同一个资源句柄或加载路径描述读写文件时存在竞争关系，将导致播放异常。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|uri|String|是|-|音频文件的加载路径描述，一般以"fd://"开头的文件描述。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Int32>|是|-|异步音频资源加载返回的资源id，有效值大于0。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Int32> = { err: Option<BusinessException>, data: Option<Int32> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.load("https://example.com/demo.mp4", callback)
    }
}

```

### func load(Int32, Int64, Int64, AsyncCallback\<Int32>)

```cangjie
public func load(fd: Int32, offset: Int64, length: Int64, callback: AsyncCallback<Int32>): Unit
```

**功能：** 加载音频资源。
通过callback异步回调获取资源ID，入参URL通过获取文件fd生成以"fd://"开头的文件描述字符串。

- 将资源句柄（fd）或加载路径描述（uri）传递给音频池播放器之后，请不要通过该资源句柄或加载路径描述做其他读写操作，包括但不限于将同一个资源句柄或加载路径描述传递给多个音频池播放器。
- 同一时间通过同一个资源句柄或加载路径描述读写文件时存在竞争关系，将导致播放异常。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|fd|Int32|是|-|资源句柄，通过resourceManager.getRawFd获取。|
|offset|Int64|是|-|资源偏移量，需要基于预置资源的信息输入，非法值会造成音视频资源解析错误。|
|length|Int64|是|-|资源长度，需要基于预置资源的信息输入，非法值会造成音视频资源解析错误。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Int32>|是|-|异步音频资源加载返回的资源id，有效值大于0。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Int32> = { err: Option<BusinessException>, data: Option<Int32> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.load(0, 0, 0, callback)
    }
}

```

### func offError()

```cangjie
public func offError(): Unit
```

**功能：** 取消监听播放的错误事件。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offError()
    }
}

```

### func offLoadComplete()

```cangjie
public func offLoadComplete(): Unit
```

**功能：** 取消监听资源的加载完成。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offLoadComplete()
    }
}

```

### func offPlayFinished()

```cangjie
public func offPlayFinished(): Unit
```

**功能：** 取消监听音频池资源播放完成。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        obj.offPlayFinished()
    }
}

```

### func onError(Callback0Argument)

```cangjie
public func onError(callback: Callback0Argument): Unit
```

**功能：** 监听SoundPool的错误事件，该事件仅用于错误提示。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|是|-|错误事件回调方法，使用播放器的过程中发生错误，会提供错误码ID和错误信息。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

class DemoCallback <: Callback0Argument {
    public init() {}
    public open func invoke(err: ?BusinessException): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onError(DemoCallback())
    }
}

```

### func onLoadComplete(Callback1Argument\<Int32>)

```cangjie
public func onLoadComplete(callback: Callback1Argument<Int32>): Unit
```

**功能：** 音频池资源加载完成监听。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32>|是|-|回调函数，返回对应资源加载完成的资源ID。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

class DemoCallback <: Callback1Argument<Int32> {
    public init() {}
    public open func invoke(err: ?BusinessException, v1: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onLoadComplete(DemoCallback())
    }
}

```

### func onPlayFinished(Callback0Argument)

```cangjie
public func onPlayFinished(callback: Callback0Argument): Unit
```

**功能：** 音频池资源播放完成监听。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument)|是|-|异步'playFinished'的回调方法。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

class DemoCallback <: Callback0Argument {
    public init() {}
    public open func invoke(err: ?BusinessException): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "callback")
        }
    }
}

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        obj.onPlayFinished(DemoCallback())
    }
}

```

### func play(Int32, AsyncCallback\<Int32>, ?PlayParameters)

```cangjie
public func play(soundID: Int32, callback: AsyncCallback<Int32>, params!: ?PlayParameters = None): Unit
```

**功能：** 播放音频资源，获取音频流streamID。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|soundID|Int32|是|-|资源ID，通过load方法获取。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Int32>|是|-|获取回调的音频流ID，有效值大于0。|
|params|?[PlayParameters](#class-playparameters)|否|None|**命名参数。** play播放相关参数的设置。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.PlayParameters
import kit.MediaKit.createSoundPool
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Int32> = { err: Option<BusinessException>, data: Option<Int32> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.play(0, callback, params: Some(PlayParameters()))
    }
}

```

### func release(AsyncCallback\<Unit>)

```cangjie
public func release(callback: AsyncCallback<Unit>): Unit
```

**功能：** 释放音频池实例。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。当音频池release方法回调成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.release(callback)
    }
}

```

### func setLoop(Int32, Int32, AsyncCallback\<Unit>)

```cangjie
public func setLoop(streamID: Int32, loop: Int32, callback: AsyncCallback<Unit>): Unit
```

**功能：** 设置循环模式。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|streamID|Int32|是|-|音频流ID，通过play方法获取。|
|loop|Int32|是|-|设置循环次数。 当loop≥0时，实际播放次数为loop+1。 当loop＜0时，表示一直循环。 当loop为浮点数时只截取整数部分。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。当setLoop的回调成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.setLoop(0, 0, callback)
    }
}

```

### func setPriority(Int32, Int32, AsyncCallback\<Unit>)

```cangjie
public func setPriority(streamID: Int32, priority: Int32, callback: AsyncCallback<Unit>): Unit
```

**功能：** 设置音频流播放的优先级。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|streamID|Int32|是|-|音频流ID，通过play方法获取。|
|priority|Int32|是|-|优先级，0表示最低优先级。设置范围为大于等于0的整数。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。当音频池setPriority方法回调成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.setPriority(0, 0, callback)
    }
}

```

### func setVolume(Int32, Float32, Float32, AsyncCallback\<Unit>)

```cangjie
public func setVolume(streamID: Int32, leftVolume: Float32, rightVolume: Float32, callback: AsyncCallback<Unit>): Unit
```

**功能：** 设置音频流播放音量。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|streamID|Int32|是|-|音频流ID，通过play方法获取。|
|leftVolume|Float32|是|-|左声道音量，设置范围为[0.0, 1.0]。|
|rightVolume|Float32|是|-|右声道音量，设置范围为[0.0, 1.0]，当前右声道设置无效，以左声道为准。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。当音频池setVolume方法回调成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.setVolume(0, 0.8, 0.8, callback)
    }
}

```

### func stop(Int32, AsyncCallback\<Unit>)

```cangjie
public func stop(streamID: Int32, callback: AsyncCallback<Unit>): Unit
```

**功能：** 停止播放音频资源。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|streamID|Int32|是|-|音频流ID，通过play方法获取。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。当音频池stop回调成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.stop(0, callback)
    }
}

```

### func unload(Int32, AsyncCallback\<Unit>)

```cangjie
public func unload(soundID: Int32, callback: AsyncCallback<Unit>): Unit
```

**功能：** 卸载音频资源。

**系统能力：** SystemCapability.Multimedia.Media.SoundPool

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|soundID|Int32|是|-|资源ID，通过load方法获取。|
|callback|[AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit>|是|-|回调函数。当音频池unload方法回调成功，err为undefined，否则为错误对象。|

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Media错误码](./cj-errorcode-multimedia-media.md)。

  | 错误码ID | 错误信息 |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.createSoundPool
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage

createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)) { _, instance =>
    if (let Some(obj) <- instance) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", e.message)
            }
        }
        obj.unload(0, callback)
    }
}

```

## class SubtitleInfo

```cangjie
public class SubtitleInfo {}
```

**功能：** 外挂字幕信息，使用场景：订阅外挂字幕事件，回调返回外挂字幕详细信息。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop duration

```cangjie
public mut prop duration: ?Int32
```

**功能：** 显示当前字幕文本的持续时间（单位：毫秒）。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop startTime

```cangjie
public mut prop startTime: ?Int32
```

**功能：** 显示当前字幕文本的开始时间（单位：毫秒）。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### prop text

```cangjie
public mut prop text: ?String
```

**功能：** 字幕文本信息。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## enum AudioSourceType

```cangjie
public enum AudioSourceType {
    | AudioSourceTypeCamcorder
    | AudioSourceTypeDefault
    | AudioSourceTypeMic
    | AudioSourceTypeVoiceCommunication
    | AudioSourceTypeVoiceMessage
    | AudioSourceTypeVoiceRecognition
    | ...
}
```

**功能：** 表示视频录制中音频源类型的枚举。

**扩展：**

- [extend AudioSourceType <: Equatable\<AudioSourceType>](#extend-audiosourcetype--equatableaudiosourcetype)
- [extend AudioSourceType <: ToString](#extend-audiosourcetype--tostring)

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### AudioSourceTypeCamcorder

```cangjie
AudioSourceTypeCamcorder
```

**功能：** 表示相机录像的音频源。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### AudioSourceTypeDefault

```cangjie
AudioSourceTypeDefault
```

**功能：** 默认的音频输入源类型。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### AudioSourceTypeMic

```cangjie
AudioSourceTypeMic
```

**功能：** 表示MIC的音频输入源。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### AudioSourceTypeVoiceCommunication

```cangjie
AudioSourceTypeVoiceCommunication
```

**功能：** 表示语音通话场景的音频源。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### AudioSourceTypeVoiceMessage

```cangjie
AudioSourceTypeVoiceMessage
```

**功能：** 表示短语音消息的音频源。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### AudioSourceTypeVoiceRecognition

```cangjie
AudioSourceTypeVoiceRecognition
```

**功能：** 表示语音识别场景的音频源。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

## enum AVImageQueryOptions

```cangjie
public enum AVImageQueryOptions
```

**功能：** 需要获取的缩略图时间点与视频帧的对应关系。

在获取视频缩略图时，传入的时间点与实际取得的视频帧所在时间点不一定相等，需要指定传入的时间点与实际取得的视频帧的时间关系。

**扩展：**

- [extend AVImageQueryOptions <: Equatable\<AVImageQueryOptions>](#extend-avimagequeryoptions--equatableavimagequeryoptions)
- [extend AVImageQueryOptions <: ToString](#extend-avimagequeryoptions--tostring)

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

### AvImageQueryClosest

```cangjie
AvImageQueryClosest
```

**功能：** 表示选取离传入时间点最近的帧，该帧不一定是关键帧。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

### AvImageQueryClosestSync

```cangjie
AvImageQueryClosestSync
```

**功能：** 表示选取离传入时间点最近的关键帧。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

### AvImageQueryNextSync

```cangjie
AvImageQueryNextSync
```

**功能：** 表示选取传入时间点或之后的关键帧。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

### AvImageQueryPreviousSync

```cangjie
AvImageQueryPreviousSync
```

**功能：** 表示选取传入时间点或之前的关键帧。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

## enum AVPlayerState

```cangjie
public enum AVPlayerState {
    | Completed
    | Error
    | Idle
    | Initialized
    | Paused
    | Playing
    | Prepared
    | Released
    | Stopped
    | ...
}
```

**功能：** [AVPlayer](#class-avplayer)的状态机，可通过state属性主动获取当前状态，也可通过监听[onStateChange](#func-onstatechangeonavplayerstatechangehandle)事件上报当前状态。

**扩展：**

- [extend AVPlayerState <: Equatable\<AVPlayerState>](#extend-avplayerstate--equatableavplayerstate)
- [extend AVPlayerState <: ToString](#extend-avplayerstate--tostring)

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### Completed

```cangjie
Completed
```

**功能：** 播放至结尾状态。媒体资源播放至结尾且未设置循环播放（loop为false）时进入completed状态；此时调用play()会重新播放，调用stop()会进入stopped状态。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### Error

```cangjie
Error
```

**功能：** 错误状态。播放引擎发生不可逆错误时进入error状态，可调用reset()重置或调用release()销毁重建。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### Idle

```cangjie
Idle
```

**功能：** 闲置状态。AVPlayer刚被创建或调用[reset()](#func-resetasynccallbackunit)方法之后进入idle状态。首次创建时所有属性都为默认值；调用reset()后，url、fdSrc或dataSrc属性及loop属性会被重置，其他用户设置的属性将被保留。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### Initialized

```cangjie
Initialized
```

**功能：** 资源初始化状态。在idle状态设置url或fdSrc属性后，AVPlayer进入initialized状态，此时可以配置窗口、音频等静态属性。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### Paused

```cangjie
Paused
```

**功能：** 暂停状态。在playing状态调用[pause()](#func-pauseasynccallbackunit)方法后进入paused状态。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### Playing

```cangjie
Playing
```

**功能：** 正在播放状态。在prepared、paused或completed状态调用[play()](#func-playasynccallbackunit)方法后进入playing状态。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### Prepared

```cangjie
Prepared
```

**功能：** 已准备状态。在initialized状态调用[prepare()](#func-prepareasynccallbackunit)方法后进入prepared状态，此时播放引擎的资源已准备就绪。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### Released

```cangjie
Released
```

**功能：** 销毁状态。调用[release()](#func-releaseasynccallbackunit)方法后进入released状态，结束播放流程，无法再进行状态转换。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

### Stopped

```cangjie
Stopped
```

**功能：** 停止状态。在prepared、playing、paused或completed状态调用[stop()](#func-stopasynccallbackunit)方法后进入stopped状态，此时播放引擎只保留属性并释放内存资源，可调用prepare()重新准备、调用reset()重置或调用release()销毁。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

## enum AVRecorderState

```cangjie
public enum AVRecorderState {
    | Error
    | Idle
    | Paused
    | Prepared
    | Released
    | Started
    | Stopped
    | ...
}
```

**功能：** 音视频录制的状态机，可通过state属性获取当前状态。

**扩展：**

- [extend AVRecorderState <: Equatable\<AVRecorderState>](#extend-avrecorderstate--equatableavrecorderstate)
- [extend AVRecorderState <: ToString](#extend-avrecorderstate--tostring)

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### Error

```cangjie
Error
```

**功能：** 错误状态。AVRecorder实例发生不可逆错误时进入该状态，同时触发[onError()](#func-onerrorcallback0argument)事件上报详细错误原因；可调用reset()方法重置或调用release()方法释放资源。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### Idle

```cangjie
Idle
```

**功能：** 闲置状态。此时可以调用[prepare()](#func-prepareavrecorderconfig-asynccallbackunit)方法设置录制参数并进入prepared状态。AVRecorder刚被创建或调用reset()方法后均进入idle状态。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### Paused

```cangjie
Paused
```

**功能：** 录制暂停状态。此时可以调用[resume()](#func-resumeasynccallbackunit)方法继续录制并进入started状态，也可以调用stop()方法结束录制并进入stopped状态。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### Prepared

```cangjie
Prepared
```

**功能：** 参数设置完成状态。此时可以调用[start()](#func-startasynccallbackunit)方法开始录制并进入started状态。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### Released

```cangjie
Released
```

**功能：** 录制资源释放状态。此时不能再进行任何操作。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### Started

```cangjie
Started
```

**功能：** 正在录制状态。此时可以调用[pause()](#func-pauseasynccallbackunit)方法暂停录制并进入paused状态，也可以调用[stop()](#func-stopasynccallbackunit)方法结束录制并进入stopped状态。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### Stopped

```cangjie
Stopped
```

**功能：** 录制停止状态。此时可以调用prepare()方法重新设置录制参数并进入prepared状态。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

## enum BufferingInfoType

```cangjie
public enum BufferingInfoType {
    | BufferingEnd
    | BufferingPercent
    | BufferingStart
    | CachedDuration
    | ...
}
```

**功能：** 缓存事件类型枚举。

**扩展：**

- [extend BufferingInfoType <: Equatable\<BufferingInfoType>](#extend-bufferinginfotype--equatablebufferinginfotype)
- [extend BufferingInfoType <: ToString](#extend-bufferinginfotype--tostring)

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### BufferingEnd

```cangjie
BufferingEnd
```

**功能：** 表示结束缓冲。当上报BufferingEnd时，播放器会恢复播放。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### BufferingPercent

```cangjie
BufferingPercent
```

**功能：** 表示缓冲百分比。可参考该事件感知缓冲进度。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### BufferingStart

```cangjie
BufferingStart
```

**功能：** 表示开始缓冲。当上报BufferingStart时，播放器会暂停播放。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### CachedDuration

```cangjie
CachedDuration
```

**功能：** 表示已缓冲数据预估可播放时长，单位为毫秒（ms）。缓冲区中的数据变化量大于500ms，上报一次。可参考该事件做进度条。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## enum CodecMimeType

```cangjie
public enum CodecMimeType {
    | AudioAac
    | AudioAmrNb
    | AudioAmrWb
    | AudioFlac
    | AudioG711mu
    | AudioMp3
    | AudioRaw
    | AudioVorbis
    | VideoAvc
    | VideoH263
    | VideoHevc
    | VideoMpeg2
    | VideoMpeg4
    | VideoVp8
    | ...
}
```

**功能：** Codec MIME类型枚举。

**扩展：**

- [extend CodecMimeType <: Equatable\<CodecMimeType>](#extend-codecmimetype--equatablecodecmimetype)
- [extend CodecMimeType <: ToString](#extend-codecmimetype--tostring)

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### AudioAac

```cangjie
AudioAac
```

**功能：** 表示音频/AAC类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### AudioAmrNb

```cangjie
AudioAmrNb
```

**功能：** 表示音频/AMR-NB类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### AudioAmrWb

```cangjie
AudioAmrWb
```

**功能：** 表示音频/AMR-WB类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### AudioFlac

```cangjie
AudioFlac
```

**功能：** 表示音频/FLAC类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### AudioG711mu

```cangjie
AudioG711mu
```

**功能：** 表示音频/G.711 μ-law类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### AudioMp3

```cangjie
AudioMp3
```

**功能：** 表示音频/MPEG类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### AudioRaw

```cangjie
AudioRaw
```

**功能：** 表示音频/RAW类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### AudioVorbis

```cangjie
AudioVorbis
```

**功能：** 表示音频/Vorbis类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### VideoAvc

```cangjie
VideoAvc
```

**功能：** 表示视频/H.264类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### VideoH263

```cangjie
VideoH263
```

**功能：** 表示视频/H.263类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### VideoHevc

```cangjie
VideoHevc
```

**功能：** 表示视频/H.265类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### VideoMpeg2

```cangjie
VideoMpeg2
```

**功能：** 表示视频/MPEG-2类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### VideoMpeg4

```cangjie
VideoMpeg4
```

**功能：** 表示视频/MPEG-4类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### VideoVp8

```cangjie
VideoVp8
```

**功能：** 表示视频/VP8类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## enum ContainerFormatType

```cangjie
public enum ContainerFormatType {
    | CftAac
    | CftAmr
    | CftMp3
    | CftMpeg4
    | CftMpeg4a
    | CftWav
    | ...
}
```

**功能：** 表示容器格式类型的枚举，缩写为CFT。

**扩展：**

- [extend ContainerFormatType <: Equatable\<ContainerFormatType>](#extend-containerformattype--equatablecontainerformattype)
- [extend ContainerFormatType <: ToString](#extend-containerformattype--tostring)

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### CftAac

```cangjie
CftAac
```

**功能：** 音频的容器格式，AAC。默认为ADTS帧头格式。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### CftAmr

```cangjie
CftAmr
```

**功能：** 音频的容器格式，AMR。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### CftMp3

```cangjie
CftMp3
```

**功能：** 音频的容器格式，MP3。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### CftMpeg4

```cangjie
CftMpeg4
```

**功能：** 视频的容器格式，MP4。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### CftMpeg4a

```cangjie
CftMpeg4a
```

**功能：** 音频的容器格式，M4A。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### CftWav

```cangjie
CftWav
```

**功能：** 音频的容器格式，WAV。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## enum FileGenerationMode

```cangjie
public enum FileGenerationMode {
    | AppCreate
    | AutoCreateCameraScene
    | ...
}
```

**功能：** 表示创建媒体文件模式的枚举。

**扩展：**

- [extend FileGenerationMode <: Equatable\<FileGenerationMode>](#extend-filegenerationmode--equatablefilegenerationmode)
- [extend FileGenerationMode <: ToString](#extend-filegenerationmode--tostring)

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### AppCreate

```cangjie
AppCreate
```

**功能：** 由应用自行在沙箱创建媒体文件。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### AutoCreateCameraScene

```cangjie
AutoCreateCameraScene
```

**功能：** 由系统创建媒体文件，会忽略应用设置的url。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

## enum HdrType

```cangjie
public enum HdrType {
    | AvHdrTypeNone
    | AvHdrTypeVivid
    | ...
}
```

**功能：** 表示视频HDR类型的枚举。

**扩展：**

- [extend HdrType <: Equatable\<HdrType>](#extend-hdrtype--equatablehdrtype)
- [extend HdrType <: ToString](#extend-hdrtype--tostring)

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### AvHdrTypeNone

```cangjie
AvHdrTypeNone
```

**功能：** 表示无HDR类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### AvHdrTypeVivid

```cangjie
AvHdrTypeVivid
```

**功能：** 表示为HDR VIVID类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## enum MediaType

```cangjie
public enum MediaType {
    | MediaTypeAttachment
    | MediaTypeAud
    | MediaTypeAuxiliary
    | MediaTypeData
    | MediaTypeSubtitle
    | MediaTypeTimedMetadata
    | MediaTypeUnsupported
    | MediaTypeVid
    | ...
}
```

**功能：** 媒体类型枚举。

**扩展：**

- [extend MediaType <: Equatable\<MediaType>](#extend-mediatype--equatablemediatype)
- [extend MediaType <: ToString](#extend-mediatype--tostring)

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### MediaTypeAttachment

```cangjie
MediaTypeAttachment
```

**功能：** 表示附件信息（如嵌入的外部文件）。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### MediaTypeAud

```cangjie
MediaTypeAud
```

**功能：** 表示音频。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### MediaTypeAuxiliary

```cangjie
MediaTypeAuxiliary
```

**功能：** 表示辅助（轨道）信息。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### MediaTypeData

```cangjie
MediaTypeData
```

**功能：** 表示数据。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### MediaTypeSubtitle

```cangjie
MediaTypeSubtitle
```

**功能：** 表示字幕。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### MediaTypeTimedMetadata

```cangjie
MediaTypeTimedMetadata
```

**功能：** 表示带时间戳的元数据。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### MediaTypeUnsupported

```cangjie
MediaTypeUnsupported
```

**功能：** 表示未支持的类型。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### MediaTypeVid

```cangjie
MediaTypeVid
```

**功能：** 表示视频。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## enum PlaybackInfoKey

```cangjie
public enum PlaybackInfoKey {
    | AvgDownloadRate
    | BufferDuration
    | DownloadRate
    | IsDownloading
    | ServerIpAddress
    | ...
}
```

**功能：** 播放信息描述枚举。

**扩展：**

- [extend PlaybackInfoKey <: Equatable\<PlaybackInfoKey>](#extend-playbackinfokey--equatableplaybackinfokey)
- [extend PlaybackInfoKey <: ToString](#extend-playbackinfokey--tostring)

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### AvgDownloadRate

```cangjie
AvgDownloadRate
```

**功能：** 表示平均下载速率，其对应键值类型为number，单位为比特率（bps）。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### BufferDuration

```cangjie
BufferDuration
```

**功能：** 表示缓存数据的可播放时长，其对应键值类型为number，单位为秒（s）。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### DownloadRate

```cangjie
DownloadRate
```

**功能：** 表示1s的下载速率，其对应键值类型为number，单位为比特率（bps）。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### IsDownloading

```cangjie
IsDownloading
```

**功能：** 表示下载状态，1表示在下载状态，0表示非下载状态（下载完成），其对应键值类型为number。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### ServerIpAddress

```cangjie
ServerIpAddress
```

**功能：** 表示服务器IP地址，其对应键值类型为string。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## enum SeekMode

```cangjie
public enum SeekMode {
    | SeekClosest
    | SeekContinuous
    | SeekNextSync
    | SeekPrevSync
    | ...
}
```

**功能：** 视频播放的Seek模式枚举，可通过seek方法作为参数传递下去。

**扩展：**

- [extend SeekMode <: Equatable\<SeekMode>](#extend-seekmode--equatableseekmode)
- [extend SeekMode <: ToString](#extend-seekmode--tostring)

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### SeekClosest

```cangjie
SeekClosest
```

**功能：** 表示跳转到距离指定时间点最近的帧，建议精准跳转进度的时候用这个枚举值。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### SeekContinuous

```cangjie
SeekContinuous
```

**功能：** 该模式提供了一种画面平滑流畅变化的Seek体验，应用可以结合进度条控件持续调用Seek方法，AVPlayer根据Seek调用持续流畅地更新画面。 应用可以调用isSeekContinuousSupported方法根据返回结果感知视频源是否支持该模式Seek。 对于不支持该Seek模式的视频源调用该模式Seek时，会上报AverrSeekContinuousUnsupported错误（参考AVErrorCode），同时画面更新的流畅性会降低。 该Seek模式不会触发[onSeekDone](#func-onseekdonecallback1argumentint32)事件。 当应用需要退出该模式下的Seek时，需要调用`seek(-1, [SeekMode](#enum-seekmode).SeekContinuous)`来结束该模式下的Seek。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### SeekNextSync

```cangjie
SeekNextSync
```

**功能：** 表示跳转到指定时间点的下一个关键帧，建议向后快进的时候用这个枚举值。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### SeekPrevSync

```cangjie
SeekPrevSync
```

**功能：** 表示跳转到指定时间点的上一个关键帧，建议向前快进的时候用这个枚举值。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## enum StateChangeReason

```cangjie
public enum StateChangeReason {
    | Background
    | User
    | ...
}
```

**功能：** 表示播放或录制实例状态机切换原因的枚举，伴随state一起上报。

**扩展：**

- [extend StateChangeReason <: Equatable\<StateChangeReason>](#extend-statechangereason--equatablestatechangereason)
- [extend StateChangeReason <: ToString](#extend-statechangereason--tostring)

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### Background

```cangjie
Background
```

**功能：** 表示后台系统行为造成的状态切换，比如应用未注册播控中心权限，退到后台时被系统强制暂停或停止。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### User

```cangjie
User
```

**功能：** 表示用户行为造成的状态切换，由用户或客户端主动调用接口产生。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## enum SwitchMode

```cangjie
public enum SwitchMode {
    | Closest
    | Segment
    | Smooth
    | ...
}
```

**功能：** 可通过selectTrack方法作为参数传递下去，当前DASH/HLS协议视频轨均支持该扩展参数（参见[SwitchMode](#enum-switchmode)）。

**扩展：**

- [extend SwitchMode <: Equatable\<SwitchMode>](#extend-switchmode--equatableswitchmode)
- [extend SwitchMode <: ToString](#extend-switchmode--tostring)

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### Closest

```cangjie
Closest
```

**功能：** 表示从距离当前播放时间点最近的帧开始播放，该模式立即切换，切换后会卡住3到5s，然后恢复播放。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### Segment

```cangjie
Segment
```

**功能：** 表示切换后从当前分片开始位置播放，该模式立即切换，会有重复播放。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### Smooth

```cangjie
Smooth
```

**功能：** 表示切换后视频平滑播放，该模式切换存在延迟，不会立即生效。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## enum ValueType

```cangjie
public enum ValueType {
    | DOUBLE(Float64)
    | INT(Int32)
    | INT64(Int64)
    | STRING(String)
    | ...
}
```

**功能：** 表示媒体描述或播放信息中键值对的值的类型。

**扩展：**

- [extend ValueType <: Equatable\<ValueType>](#extend-valuetype--equatablevaluetype)
- [extend ValueType <: ToString](#extend-valuetype--tostring)

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### DOUBLE(Float64)

```cangjie
DOUBLE(Float64)
```

**功能：** 表示值为双精度浮点数。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### INT(Int32)

```cangjie
INT(Int32)
```

**功能：** 表示值为32位整数。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### INT64(Int64)

```cangjie
INT64(Int64)
```

**功能：** 表示值为64位整数。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

### STRING(String)

```cangjie
STRING(String)
```

**功能：** 表示值为字符串。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

## enum VideoScaleType

```cangjie
public enum VideoScaleType {
    | VideoScaleTypeFit
    | VideoScaleTypeFitCrop
    | VideoScaleTypeScaledAspect
    | ...
}
```

**功能：** 枚举，视频缩放模式。

**扩展：**

- [extend VideoScaleType <: Equatable\<VideoScaleType>](#extend-videoscaletype--equatablevideoscaletype)
- [extend VideoScaleType <: ToString](#extend-videoscaletype--tostring)

**系统能力：** SystemCapability.Multimedia.Media.VideoPlayer

**起始版本：** 26.1.0

### VideoScaleTypeFit

```cangjie
VideoScaleTypeFit
```

**功能：** 默认比例类型，视频拉伸至与窗口等大。

**系统能力：** SystemCapability.Multimedia.Media.VideoPlayer

**起始版本：** 26.1.0

### VideoScaleTypeFitCrop

```cangjie
VideoScaleTypeFitCrop
```

**功能：** 保持视频宽高比缩放至最短边填满窗口，长边超出窗口部分被裁剪。

**系统能力：** SystemCapability.Multimedia.Media.VideoPlayer

**起始版本：** 26.1.0

### VideoScaleTypeScaledAspect

```cangjie
VideoScaleTypeScaledAspect
```

**功能：** 保持视频宽高比缩放至长边填满窗口，短边居中对齐，未填满部分留黑。

**系统能力：** SystemCapability.Multimedia.Media.VideoPlayer

**起始版本：** 26.1.0

## enum VideoSourceType

```cangjie
public enum VideoSourceType {
    | VideoSourceTypeSurfaceEs
    | VideoSourceTypeSurfaceYuv
    | ...
}
```

**功能：** 表示视频录制中视频源类型的枚举。

**扩展：**

- [extend VideoSourceType <: Equatable\<VideoSourceType>](#extend-videosourcetype--equatablevideosourcetype)
- [extend VideoSourceType <: ToString](#extend-videosourcetype--tostring)

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### VideoSourceTypeSurfaceEs

```cangjie
VideoSourceTypeSurfaceEs
```

**功能：** 输入surface中携带的是ES data。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

### VideoSourceTypeSurfaceYuv

```cangjie
VideoSourceTypeSurfaceYuv
```

**功能：** 输入surface中携带的是raw data。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

## type MediaDescription

```cangjie
public type MediaDescription = HashMap<String, ValueType>
```

**功能：** 通过key-value方式获取媒体信息。

**类型：** HashMap\<String, [ValueType](#enum-valuetype)>

**起始版本：** 26.1.0

## type OnAVPlayerStateChangeHandle

```cangjie
public type OnAVPlayerStateChangeHandle = Callback2Argument<AVPlayerState, StateChangeReason>
```

**功能：** 播放状态机切换事件回调方法。

**类型：** [Callback2Argument](../arkinterop/cj-api-callback_invoke.md#class-callback2argumenta-b)\<[AVPlayerState](#enum-avplayerstate), [StateChangeReason](#enum-statechangereason)>

**起始版本：** 26.1.0

## type OnAVRecorderStateChangeHandler

```cangjie
public type OnAVRecorderStateChangeHandler = Callback2Argument<AVRecorderState, StateChangeReason>
```

**功能：** 录制状态机切换事件回调方法。

**类型：** [Callback2Argument](../arkinterop/cj-api-callback_invoke.md#class-callback2argumenta-b)\<[AVRecorderState](#enum-avrecorderstate), [StateChangeReason](#enum-statechangereason)>

**起始版本：** 26.1.0

## type OnBufferingUpdateHandler

```cangjie
public type OnBufferingUpdateHandler = Callback2Argument<BufferingInfoType, Int32>
```

**功能：** 播放缓存事件回调方法。

**类型：** [Callback2Argument](../arkinterop/cj-api-callback_invoke.md#class-callback2argumenta-b)\<[BufferingInfoType](#enum-bufferinginfotype), Int32>

**起始版本：** 26.1.0

## type OnPlaybackRateDone

```cangjie
public type OnPlaybackRateDone = Callback1Argument<Float64>
```

**功能：** 播放速率设置完成事件回调方法。

**类型：** [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Float64>

**起始版本：** 26.1.0

## type OnTrackChangeHandler

```cangjie
public type OnTrackChangeHandler = Callback2Argument<Int32, Bool>
```

**功能：** track变更事件回调方法。

**类型：** [Callback2Argument](../arkinterop/cj-api-callback_invoke.md#class-callback2argumenta-b)\<Int32, Bool>

**起始版本：** 26.1.0

## type OnVideoSizeChangeHandler

```cangjie
public type OnVideoSizeChangeHandler = Callback2Argument<Int32, Int32>
```

**功能：** 视频播放宽高变化事件回调方法。

**类型：** [Callback2Argument](../arkinterop/cj-api-callback_invoke.md#class-callback2argumenta-b)\<Int32, Int32>

**起始版本：** 26.1.0

## type PlaybackInfo

```cangjie
public type PlaybackInfo = HashMap<PlaybackInfoKey, ValueType>
```

**功能：** 通过key-value方式获取播放信息。

**类型：** HashMap\<[PlaybackInfoKey](#enum-playbackinfokey), [ValueType](#enum-valuetype)>

**起始版本：** 26.1.0

## extend AudioSourceType <: Equatable\<AudioSourceType>

```cangjie
extend AudioSourceType <: Equatable<AudioSourceType>
```

**功能：** 为AudioSourceType类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [AudioSourceType](#enum-audiosourcetype)

**扩展接口：**

- Equatable\<[AudioSourceType](#enum-audiosourcetype)>

### func !=(AudioSourceType)

```cangjie
public operator func !=(other: AudioSourceType): Bool
```

**功能：** 比较两个AudioSourceType是否不等。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AudioSourceType](#enum-audiosourcetype)|是|-|另一AudioSourceType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个AudioSourceType不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AudioSourceType
import kit.PerformanceAnalysisKit.Hilog

let a = AudioSourceType.AudioSourceTypeDefault
let b = AudioSourceType.AudioSourceTypeMic
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(AudioSourceType)

```cangjie
public operator func ==(other: AudioSourceType): Bool
```

**功能：** 比较两个AudioSourceType是否相等。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AudioSourceType](#enum-audiosourcetype)|是|-|另一AudioSourceType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个AudioSourceType相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AudioSourceType
import kit.PerformanceAnalysisKit.Hilog

let a = AudioSourceType.AudioSourceTypeDefault
let b = AudioSourceType.AudioSourceTypeMic
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend AudioSourceType <: ToString

```cangjie
extend AudioSourceType <: ToString
```

**功能：** 为AudioSourceType类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [AudioSourceType](#enum-audiosourcetype)

**扩展接口：**

- [ToString](#extend-audiosourcetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AudioSourceType
import kit.PerformanceAnalysisKit.Hilog

let value = AudioSourceType.AudioSourceTypeDefault
Hilog.info(0, "MediaDemo", value.toString())

```

## extend AVImageQueryOptions <: Equatable\<AVImageQueryOptions>

```cangjie
extend AVImageQueryOptions <: Equatable<AVImageQueryOptions>
```

**功能：** 为AVImageQueryOptions类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [AVImageQueryOptions](#enum-avimagequeryoptions)

**扩展接口：**

- Equatable\<[AVImageQueryOptions](#enum-avimagequeryoptions)>

### func !=(AVImageQueryOptions)

```cangjie
public operator func !=(other: AVImageQueryOptions): Bool
```

**功能：** 比较两个AVImageQueryOptions是否不等。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AVImageQueryOptions](#enum-avimagequeryoptions)|是|-|另一AVImageQueryOptions实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个AVImageQueryOptions不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVImageQueryOptions
import kit.PerformanceAnalysisKit.Hilog

let a = AVImageQueryOptions.AvImageQueryNextSync
let b = AVImageQueryOptions.AvImageQueryPreviousSync
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(AVImageQueryOptions)

```cangjie
public operator func ==(other: AVImageQueryOptions): Bool
```

**功能：** 比较两个AVImageQueryOptions是否相等。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AVImageQueryOptions](#enum-avimagequeryoptions)|是|-|另一AVImageQueryOptions实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个AVImageQueryOptions相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVImageQueryOptions
import kit.PerformanceAnalysisKit.Hilog

let a = AVImageQueryOptions.AvImageQueryNextSync
let b = AVImageQueryOptions.AvImageQueryPreviousSync
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend AVImageQueryOptions <: ToString

```cangjie
extend AVImageQueryOptions <: ToString
```

**功能：** 为AVImageQueryOptions类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [AVImageQueryOptions](#enum-avimagequeryoptions)

**扩展接口：**

- [ToString](#extend-avimagequeryoptions--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 22

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVImageQueryOptions
import kit.PerformanceAnalysisKit.Hilog

let value = AVImageQueryOptions.AvImageQueryNextSync
Hilog.info(0, "MediaDemo", value.toString())

```

## extend AVPlayerState <: Equatable\<AVPlayerState>

```cangjie
extend AVPlayerState <: Equatable<AVPlayerState>
```

**功能：** 为AVPlayerState类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [AVPlayerState](#enum-avplayerstate)

**扩展接口：**

- Equatable\<[AVPlayerState](#enum-avplayerstate)>

### func !=(AVPlayerState)

```cangjie
public operator func !=(other: AVPlayerState): Bool
```

**功能：** 比较两个AVPlayerState是否不等。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AVPlayerState](#enum-avplayerstate)|是|-|另一AVPlayerState实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个AVPlayerState不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVPlayerState
import kit.PerformanceAnalysisKit.Hilog

let a = AVPlayerState.Idle
let b = AVPlayerState.Initialized
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(AVPlayerState)

```cangjie
public operator func ==(other: AVPlayerState): Bool
```

**功能：** 比较两个AVPlayerState是否相等。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AVPlayerState](#enum-avplayerstate)|是|-|另一AVPlayerState实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个AVPlayerState相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVPlayerState
import kit.PerformanceAnalysisKit.Hilog

let a = AVPlayerState.Idle
let b = AVPlayerState.Initialized
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend AVPlayerState <: ToString

```cangjie
extend AVPlayerState <: ToString
```

**功能：** 为AVPlayerState类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [AVPlayerState](#enum-avplayerstate)

**扩展接口：**

- [ToString](#extend-avplayerstate--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVPlayerState
import kit.PerformanceAnalysisKit.Hilog

let value = AVPlayerState.Idle
Hilog.info(0, "MediaDemo", value.toString())

```

## extend AVRecorderState <: Equatable\<AVRecorderState>

```cangjie
extend AVRecorderState <: Equatable<AVRecorderState>
```

**功能：** 为AVRecorderState类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [AVRecorderState](#enum-avrecorderstate)

**扩展接口：**

- Equatable\<[AVRecorderState](#enum-avrecorderstate)>

### func !=(AVRecorderState)

```cangjie
public operator func !=(other: AVRecorderState): Bool
```

**功能：** 比较两个AVRecorderState是否不等。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AVRecorderState](#enum-avrecorderstate)|是|-|另一AVRecorderState实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个AVRecorderState不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVRecorderState
import kit.PerformanceAnalysisKit.Hilog

let a = AVRecorderState.Idle
let b = AVRecorderState.Prepared
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(AVRecorderState)

```cangjie
public operator func ==(other: AVRecorderState): Bool
```

**功能：** 比较两个AVRecorderState是否相等。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AVRecorderState](#enum-avrecorderstate)|是|-|另一AVRecorderState实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个AVRecorderState相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVRecorderState
import kit.PerformanceAnalysisKit.Hilog

let a = AVRecorderState.Idle
let b = AVRecorderState.Prepared
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend AVRecorderState <: ToString

```cangjie
extend AVRecorderState <: ToString
```

**功能：** 为AVRecorderState类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [AVRecorderState](#enum-avrecorderstate)

**扩展接口：**

- [ToString](#extend-avrecorderstate--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.AVRecorderState
import kit.PerformanceAnalysisKit.Hilog

let value = AVRecorderState.Idle
Hilog.info(0, "MediaDemo", value.toString())

```

## extend BufferingInfoType <: Equatable\<BufferingInfoType>

```cangjie
extend BufferingInfoType <: Equatable<BufferingInfoType>
```

**功能：** 为BufferingInfoType类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [BufferingInfoType](#enum-bufferinginfotype)

**扩展接口：**

- Equatable\<[BufferingInfoType](#enum-bufferinginfotype)>

### func !=(BufferingInfoType)

```cangjie
public operator func !=(other: BufferingInfoType): Bool
```

**功能：** 比较两个BufferingInfoType是否不等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BufferingInfoType](#enum-bufferinginfotype)|是|-|另一BufferingInfoType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个BufferingInfoType不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.BufferingInfoType
import kit.PerformanceAnalysisKit.Hilog

let a = BufferingInfoType.BufferingStart
let b = BufferingInfoType.BufferingEnd
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(BufferingInfoType)

```cangjie
public operator func ==(other: BufferingInfoType): Bool
```

**功能：** 比较两个BufferingInfoType是否相等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BufferingInfoType](#enum-bufferinginfotype)|是|-|另一BufferingInfoType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个BufferingInfoType相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.BufferingInfoType
import kit.PerformanceAnalysisKit.Hilog

let a = BufferingInfoType.BufferingStart
let b = BufferingInfoType.BufferingEnd
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend BufferingInfoType <: ToString

```cangjie
extend BufferingInfoType <: ToString
```

**功能：** 为BufferingInfoType类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [BufferingInfoType](#enum-bufferinginfotype)

**扩展接口：**

- [ToString](#extend-bufferinginfotype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.BufferingInfoType
import kit.PerformanceAnalysisKit.Hilog

let value = BufferingInfoType.BufferingStart
Hilog.info(0, "MediaDemo", value.toString())

```

## extend CodecMimeType <: Equatable\<CodecMimeType>

```cangjie
extend CodecMimeType <: Equatable<CodecMimeType>
```

**功能：** 为CodecMimeType类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [CodecMimeType](#enum-codecmimetype)

**扩展接口：**

- Equatable\<[CodecMimeType](#enum-codecmimetype)>

### func !=(CodecMimeType)

```cangjie
public operator func !=(other: CodecMimeType): Bool
```

**功能：** 比较两个CodecMimeType是否不等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[CodecMimeType](#enum-codecmimetype)|是|-|另一CodecMimeType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个CodecMimeType不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.CodecMimeType
import kit.PerformanceAnalysisKit.Hilog

let a = CodecMimeType.VideoH263
let b = CodecMimeType.VideoAvc
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(CodecMimeType)

```cangjie
public operator func ==(other: CodecMimeType): Bool
```

**功能：** 比较两个CodecMimeType是否相等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[CodecMimeType](#enum-codecmimetype)|是|-|另一CodecMimeType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个CodecMimeType相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.CodecMimeType
import kit.PerformanceAnalysisKit.Hilog

let a = CodecMimeType.VideoH263
let b = CodecMimeType.VideoAvc
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend CodecMimeType <: ToString

```cangjie
extend CodecMimeType <: ToString
```

**功能：** 为CodecMimeType类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [CodecMimeType](#enum-codecmimetype)

**扩展接口：**

- [ToString](#extend-codecmimetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.CodecMimeType
import kit.PerformanceAnalysisKit.Hilog

let value = CodecMimeType.VideoH263
Hilog.info(0, "MediaDemo", value.toString())

```

## extend ContainerFormatType <: Equatable\<ContainerFormatType>

```cangjie
extend ContainerFormatType <: Equatable<ContainerFormatType>
```

**功能：** 为ContainerFormatType类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [ContainerFormatType](#enum-containerformattype)

**扩展接口：**

- Equatable\<[ContainerFormatType](#enum-containerformattype)>

### func !=(ContainerFormatType)

```cangjie
public operator func !=(other: ContainerFormatType): Bool
```

**功能：** 比较两个ContainerFormatType是否不等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ContainerFormatType](#enum-containerformattype)|是|-|另一ContainerFormatType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个ContainerFormatType不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.ContainerFormatType
import kit.PerformanceAnalysisKit.Hilog

let a = ContainerFormatType.CftMpeg4
let b = ContainerFormatType.CftMpeg4a
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(ContainerFormatType)

```cangjie
public operator func ==(other: ContainerFormatType): Bool
```

**功能：** 比较两个ContainerFormatType是否相等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ContainerFormatType](#enum-containerformattype)|是|-|另一ContainerFormatType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个ContainerFormatType相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.ContainerFormatType
import kit.PerformanceAnalysisKit.Hilog

let a = ContainerFormatType.CftMpeg4
let b = ContainerFormatType.CftMpeg4a
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend ContainerFormatType <: ToString

```cangjie
extend ContainerFormatType <: ToString
```

**功能：** 为ContainerFormatType类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [ContainerFormatType](#enum-containerformattype)

**扩展接口：**

- [ToString](#extend-containerformattype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.ContainerFormatType
import kit.PerformanceAnalysisKit.Hilog

let value = ContainerFormatType.CftMpeg4
Hilog.info(0, "MediaDemo", value.toString())

```

## extend FileGenerationMode <: Equatable\<FileGenerationMode>

```cangjie
extend FileGenerationMode <: Equatable<FileGenerationMode>
```

**功能：** 为FileGenerationMode类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [FileGenerationMode](#enum-filegenerationmode)

**扩展接口：**

- Equatable\<[FileGenerationMode](#enum-filegenerationmode)>

### func !=(FileGenerationMode)

```cangjie
public operator func !=(other: FileGenerationMode): Bool
```

**功能：** 比较两个FileGenerationMode是否不等。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FileGenerationMode](#enum-filegenerationmode)|是|-|另一FileGenerationMode实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个FileGenerationMode不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.FileGenerationMode
import kit.PerformanceAnalysisKit.Hilog

let a = FileGenerationMode.AppCreate
let b = FileGenerationMode.AutoCreateCameraScene
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(FileGenerationMode)

```cangjie
public operator func ==(other: FileGenerationMode): Bool
```

**功能：** 比较两个FileGenerationMode是否相等。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FileGenerationMode](#enum-filegenerationmode)|是|-|另一FileGenerationMode实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个FileGenerationMode相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.FileGenerationMode
import kit.PerformanceAnalysisKit.Hilog

let a = FileGenerationMode.AppCreate
let b = FileGenerationMode.AutoCreateCameraScene
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend FileGenerationMode <: ToString

```cangjie
extend FileGenerationMode <: ToString
```

**功能：** 为FileGenerationMode类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [FileGenerationMode](#enum-filegenerationmode)

**扩展接口：**

- [ToString](#extend-filegenerationmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.FileGenerationMode
import kit.PerformanceAnalysisKit.Hilog

let value = FileGenerationMode.AppCreate
Hilog.info(0, "MediaDemo", value.toString())

```

## extend HdrType <: Equatable\<HdrType>

```cangjie
extend HdrType <: Equatable<HdrType>
```

**功能：** 为HdrType类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [HdrType](#enum-hdrtype)

**扩展接口：**

- Equatable\<[HdrType](#enum-hdrtype)>

### func !=(HdrType)

```cangjie
public operator func !=(other: HdrType): Bool
```

**功能：** 比较两个HdrType是否不等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[HdrType](#enum-hdrtype)|是|-|另一HdrType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个HdrType不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.HdrType
import kit.PerformanceAnalysisKit.Hilog

let a = HdrType.AvHdrTypeNone
let b = HdrType.AvHdrTypeVivid
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(HdrType)

```cangjie
public operator func ==(other: HdrType): Bool
```

**功能：** 比较两个HdrType是否相等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[HdrType](#enum-hdrtype)|是|-|另一HdrType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个HdrType相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.HdrType
import kit.PerformanceAnalysisKit.Hilog

let a = HdrType.AvHdrTypeNone
let b = HdrType.AvHdrTypeVivid
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend HdrType <: ToString

```cangjie
extend HdrType <: ToString
```

**功能：** 为HdrType类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [HdrType](#enum-hdrtype)

**扩展接口：**

- [ToString](#extend-hdrtype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.HdrType
import kit.PerformanceAnalysisKit.Hilog

let value = HdrType.AvHdrTypeNone
Hilog.info(0, "MediaDemo", value.toString())

```

## extend MediaType <: Equatable\<MediaType>

```cangjie
extend MediaType <: Equatable<MediaType>
```

**功能：** 为MediaType类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [MediaType](#enum-mediatype)

**扩展接口：**

- Equatable\<[MediaType](#enum-mediatype)>

### func !=(MediaType)

```cangjie
public operator func !=(other: MediaType): Bool
```

**功能：** 比较两个MediaType是否不等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MediaType](#enum-mediatype)|是|-|另一MediaType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个MediaType不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.MediaType
import kit.PerformanceAnalysisKit.Hilog

let a = MediaType.MediaTypeUnsupported
let b = MediaType.MediaTypeAud
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(MediaType)

```cangjie
public operator func ==(other: MediaType): Bool
```

**功能：** 比较两个MediaType是否相等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MediaType](#enum-mediatype)|是|-|另一MediaType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个MediaType相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.MediaType
import kit.PerformanceAnalysisKit.Hilog

let a = MediaType.MediaTypeUnsupported
let b = MediaType.MediaTypeAud
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend MediaType <: ToString

```cangjie
extend MediaType <: ToString
```

**功能：** 为MediaType类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [MediaType](#enum-mediatype)

**扩展接口：**

- [ToString](#extend-mediatype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.MediaType
import kit.PerformanceAnalysisKit.Hilog

let value = MediaType.MediaTypeUnsupported
Hilog.info(0, "MediaDemo", value.toString())

```

## extend PlaybackInfoKey <: Equatable\<PlaybackInfoKey>

```cangjie
extend PlaybackInfoKey <: Equatable<PlaybackInfoKey>
```

**功能：** 为PlaybackInfoKey类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [PlaybackInfoKey](#enum-playbackinfokey)

**扩展接口：**

- Equatable\<[PlaybackInfoKey](#enum-playbackinfokey)>

### func !=(PlaybackInfoKey)

```cangjie
public operator func !=(other: PlaybackInfoKey): Bool
```

**功能：** 比较两个PlaybackInfoKey是否不等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[PlaybackInfoKey](#enum-playbackinfokey)|是|-|另一PlaybackInfoKey实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个PlaybackInfoKey不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.PlaybackInfoKey
import kit.PerformanceAnalysisKit.Hilog

let a = PlaybackInfoKey.ServerIpAddress
let b = PlaybackInfoKey.AvgDownloadRate
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(PlaybackInfoKey)

```cangjie
public operator func ==(other: PlaybackInfoKey): Bool
```

**功能：** 比较两个PlaybackInfoKey是否相等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[PlaybackInfoKey](#enum-playbackinfokey)|是|-|另一PlaybackInfoKey实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个PlaybackInfoKey相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.PlaybackInfoKey
import kit.PerformanceAnalysisKit.Hilog

let a = PlaybackInfoKey.ServerIpAddress
let b = PlaybackInfoKey.AvgDownloadRate
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend PlaybackInfoKey <: ToString

```cangjie
extend PlaybackInfoKey <: ToString
```

**功能：** 为PlaybackInfoKey类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [PlaybackInfoKey](#enum-playbackinfokey)

**扩展接口：**

- [ToString](#extend-playbackinfokey--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.PlaybackInfoKey
import kit.PerformanceAnalysisKit.Hilog

let value = PlaybackInfoKey.ServerIpAddress
Hilog.info(0, "MediaDemo", value.toString())

```

## extend SeekMode <: Equatable\<SeekMode>

```cangjie
extend SeekMode <: Equatable<SeekMode>
```

**功能：** 为SeekMode类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [SeekMode](#enum-seekmode)

**扩展接口：**

- Equatable\<[SeekMode](#enum-seekmode)>

### func !=(SeekMode)

```cangjie
public operator func !=(other: SeekMode): Bool
```

**功能：** 比较两个SeekMode是否不等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SeekMode](#enum-seekmode)|是|-|另一SeekMode实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个SeekMode不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.SeekMode
import kit.PerformanceAnalysisKit.Hilog

let a = SeekMode.SeekNextSync
let b = SeekMode.SeekPrevSync
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(SeekMode)

```cangjie
public operator func ==(other: SeekMode): Bool
```

**功能：** 比较两个SeekMode是否相等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SeekMode](#enum-seekmode)|是|-|另一SeekMode实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个SeekMode相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.SeekMode
import kit.PerformanceAnalysisKit.Hilog

let a = SeekMode.SeekNextSync
let b = SeekMode.SeekPrevSync
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend SeekMode <: ToString

```cangjie
extend SeekMode <: ToString
```

**功能：** 为SeekMode类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [SeekMode](#enum-seekmode)

**扩展接口：**

- [ToString](#extend-seekmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.SeekMode
import kit.PerformanceAnalysisKit.Hilog

let value = SeekMode.SeekNextSync
Hilog.info(0, "MediaDemo", value.toString())

```

## extend StateChangeReason <: Equatable\<StateChangeReason>

```cangjie
extend StateChangeReason <: Equatable<StateChangeReason>
```

**功能：** 为StateChangeReason类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [StateChangeReason](#enum-statechangereason)

**扩展接口：**

- Equatable\<[StateChangeReason](#enum-statechangereason)>

### func !=(StateChangeReason)

```cangjie
public operator func !=(other: StateChangeReason): Bool
```

**功能：** 比较两个StateChangeReason是否不等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[StateChangeReason](#enum-statechangereason)|是|-|另一StateChangeReason实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个StateChangeReason不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.StateChangeReason
import kit.PerformanceAnalysisKit.Hilog

let a = StateChangeReason.User
let b = StateChangeReason.Background
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(StateChangeReason)

```cangjie
public operator func ==(other: StateChangeReason): Bool
```

**功能：** 比较两个StateChangeReason是否相等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[StateChangeReason](#enum-statechangereason)|是|-|另一StateChangeReason实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个StateChangeReason相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.StateChangeReason
import kit.PerformanceAnalysisKit.Hilog

let a = StateChangeReason.User
let b = StateChangeReason.Background
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend StateChangeReason <: ToString

```cangjie
extend StateChangeReason <: ToString
```

**功能：** 为StateChangeReason类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [StateChangeReason](#enum-statechangereason)

**扩展接口：**

- [ToString](#extend-statechangereason--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.StateChangeReason
import kit.PerformanceAnalysisKit.Hilog

let value = StateChangeReason.User
Hilog.info(0, "MediaDemo", value.toString())

```

## extend SwitchMode <: Equatable\<SwitchMode>

```cangjie
extend SwitchMode <: Equatable<SwitchMode>
```

**功能：** 为SwitchMode类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [SwitchMode](#enum-switchmode)

**扩展接口：**

- Equatable\<[SwitchMode](#enum-switchmode)>

### func !=(SwitchMode)

```cangjie
public operator func !=(other: SwitchMode): Bool
```

**功能：** 比较两个SwitchMode是否不等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SwitchMode](#enum-switchmode)|是|-|另一SwitchMode实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个SwitchMode不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.SwitchMode
import kit.PerformanceAnalysisKit.Hilog

let a = SwitchMode.Smooth
let b = SwitchMode.Segment
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(SwitchMode)

```cangjie
public operator func ==(other: SwitchMode): Bool
```

**功能：** 比较两个SwitchMode是否相等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SwitchMode](#enum-switchmode)|是|-|另一SwitchMode实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个SwitchMode相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.SwitchMode
import kit.PerformanceAnalysisKit.Hilog

let a = SwitchMode.Smooth
let b = SwitchMode.Segment
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend SwitchMode <: ToString

```cangjie
extend SwitchMode <: ToString
```

**功能：** 为SwitchMode类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [SwitchMode](#enum-switchmode)

**扩展接口：**

- [ToString](#extend-switchmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.SwitchMode
import kit.PerformanceAnalysisKit.Hilog

let value = SwitchMode.Smooth
Hilog.info(0, "MediaDemo", value.toString())

```

## extend ValueType <: Equatable\<ValueType>

```cangjie
extend ValueType <: Equatable<ValueType>
```

**功能：** 为ValueType类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [ValueType](#enum-valuetype)

**扩展接口：**

- Equatable\<[ValueType](#enum-valuetype)>

### func !=(ValueType)

```cangjie
public operator func !=(other: ValueType): Bool
```

**功能：** 比较两个ValueType是否不等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ValueType](#enum-valuetype)|是|-|另一ValueType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个ValueType不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.ValueType
import kit.PerformanceAnalysisKit.Hilog

let a = ValueType.INT(12)
let b = ValueType.INT64(12)
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(ValueType)

```cangjie
public operator func ==(other: ValueType): Bool
```

**功能：** 比较两个ValueType是否相等。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ValueType](#enum-valuetype)|是|-|另一ValueType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个ValueType相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.ValueType
import kit.PerformanceAnalysisKit.Hilog

let a = ValueType.INT(12)
let b = ValueType.INT64(12)
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend ValueType <: ToString

```cangjie
extend ValueType <: ToString
```

**功能：** 为ValueType类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [ValueType](#enum-valuetype)

**扩展接口：**

- [ToString](#extend-valuetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.ValueType
import kit.PerformanceAnalysisKit.Hilog

let value = ValueType.INT(12)
Hilog.info(0, "MediaDemo", value.toString())

```

## extend VideoScaleType <: Equatable\<VideoScaleType>

```cangjie
extend VideoScaleType <: Equatable<VideoScaleType>
```

**功能：** 为VideoScaleType类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [VideoScaleType](#enum-videoscaletype)

**扩展接口：**

- Equatable\<[VideoScaleType](#enum-videoscaletype)>

### func !=(VideoScaleType)

```cangjie
public operator func !=(other: VideoScaleType): Bool
```

**功能：** 比较两个VideoScaleType是否不等。

**系统能力：** SystemCapability.Multimedia.Media.VideoPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[VideoScaleType](#enum-videoscaletype)|是|-|另一VideoScaleType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个VideoScaleType不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.VideoScaleType
import kit.PerformanceAnalysisKit.Hilog

let a = VideoScaleType.VideoScaleTypeFit
let b = VideoScaleType.VideoScaleTypeFitCrop
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(VideoScaleType)

```cangjie
public operator func ==(other: VideoScaleType): Bool
```

**功能：** 比较两个VideoScaleType是否相等。

**系统能力：** SystemCapability.Multimedia.Media.VideoPlayer

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[VideoScaleType](#enum-videoscaletype)|是|-|另一VideoScaleType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个VideoScaleType相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.VideoScaleType
import kit.PerformanceAnalysisKit.Hilog

let a = VideoScaleType.VideoScaleTypeFit
let b = VideoScaleType.VideoScaleTypeFitCrop
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend VideoScaleType <: ToString

```cangjie
extend VideoScaleType <: ToString
```

**功能：** 为VideoScaleType类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [VideoScaleType](#enum-videoscaletype)

**扩展接口：**

- [ToString](#extend-videoscaletype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.VideoPlayer

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.VideoScaleType
import kit.PerformanceAnalysisKit.Hilog

let value = VideoScaleType.VideoScaleTypeFit
Hilog.info(0, "MediaDemo", value.toString())

```

## extend VideoSourceType <: Equatable\<VideoSourceType>

```cangjie
extend VideoSourceType <: Equatable<VideoSourceType>
```

**功能：** 为VideoSourceType类型扩展Equatable接口，支持相等比较。

**被扩展类型：**

- [VideoSourceType](#enum-videosourcetype)

**扩展接口：**

- Equatable\<[VideoSourceType](#enum-videosourcetype)>

### func !=(VideoSourceType)

```cangjie
public operator func !=(other: VideoSourceType): Bool
```

**功能：** 比较两个VideoSourceType是否不等。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[VideoSourceType](#enum-videosourcetype)|是|-|另一VideoSourceType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个VideoSourceType不等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.VideoSourceType
import kit.PerformanceAnalysisKit.Hilog

let a = VideoSourceType.VideoSourceTypeSurfaceYuv
let b = VideoSourceType.VideoSourceTypeSurfaceEs
let result = a != b
Hilog.info(0, "MediaDemo", "${result}")

```

### func ==(VideoSourceType)

```cangjie
public operator func ==(other: VideoSourceType): Bool
```

**功能：** 比较两个VideoSourceType是否相等。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[VideoSourceType](#enum-videosourcetype)|是|-|另一VideoSourceType实例。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|两个VideoSourceType相等返回true，否则返回false。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.VideoSourceType
import kit.PerformanceAnalysisKit.Hilog

let a = VideoSourceType.VideoSourceTypeSurfaceYuv
let b = VideoSourceType.VideoSourceTypeSurfaceEs
let result = a == b
Hilog.info(0, "MediaDemo", "${result}")

```

## extend VideoSourceType <: ToString

```cangjie
extend VideoSourceType <: ToString
```

**功能：** 为VideoSourceType类型扩展ToString接口，支持字符串转换。

**被扩展类型：**

- [VideoSourceType](#enum-videosourcetype)

**扩展接口：**

- [ToString](#extend-videosourcetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 返回当前枚举值的字符串表示。

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**起始版本：** 26.1.0

**返回值：**

|类型|说明|
|:----|:----|
|String|当前枚举值的字符串表示。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.VideoSourceType
import kit.PerformanceAnalysisKit.Hilog

let value = VideoSourceType.VideoSourceTypeSurfaceYuv
Hilog.info(0, "MediaDemo", value.toString())

```
