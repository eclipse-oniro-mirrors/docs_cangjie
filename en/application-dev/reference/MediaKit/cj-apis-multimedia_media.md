# ohos.multimedia.media (Media Services)

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

The media module provides developers with a set of simple and easy-to-understand interfaces, enabling them to conveniently access and use system media resources.

The media subsystem covers audio and video-related media services, and mainly provides capabilities such as audio and video playback ([AVPlayer](#class-avplayer)), audio and video recording ([AVRecorder](#class-avrecorder)), video transcoding ([AVTranscoder](#class-avtranscoder)), audio and video metadata extraction ([AVMetadataExtractor](#class-avmetadataextractor)), video thumbnail extraction ([AVImageGenerator](#class-avimagegenerator)), and audio pool ([SoundPool](#class-soundpool)).

## Importing the Module

```cangjie
import kit.MediaKit.*
```

## Permission List

ohos.permission.MICROPHONE

## Usage Instructions

API sample code usage instructions:

- If the first line of the sample code contains a "// index.cj" comment, it indicates that the sample can be compiled and run in the "index.cj" file of a Cangjie template project.
- If the sample needs to obtain the [Context](../AbilityKit/cj-apis-app-ability-ui_ability.md#class-context) application context, the configuration must be performed in the "main_ability.cj" file of the Cangjie template project.
- The current application sandbox path can be obtained through UIAbilityContext.[filesDir](../AbilityKit/cj-apis-app-ability-ui_ability.md#prop-filesdir).

For details about the preceding sample project and configuration template, see [Cangjie Sample Code Instructions](../cj-development-intro.md#cangjie-sample-code-notes).

## func createAVImageGenerator()

```cangjie
public func createAVImageGenerator(): AVImageGenerator
```

**Function:** Creates an AVImageGenerator instance.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

**Return Value:**

| Type | Description |
| :---- | :---- |
| [AVImageGenerator](#class-avimagegenerator) | Returns an AVImageGenerator instance. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400101 | No memory. |

**Example:**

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

**Function:** Creates an AVMetadataExtractor instance.

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVMetadataExtractor](#class-avmetadataextractor)> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400101 | No memory. Returned by callback. |

**Example:**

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

**Function:** Creates an audio/video playback instance asynchronously.
- It is recommended that a single application create no more than 16 audio/video playback instances (that is, the total number of audio, video, and audio/video instances).
- The number of audio/video playback instances that can be created depends on the support of the device chip. If the number supported by the chip is less than the preceding value, the chip specifications prevail. For example, RK3568 recommends that a single application create no more than 6 audio/video playback instances.
- Applications should use AVPlayer objects properly based on actual service requirements, create them on demand, and release them in a timely manner, so as to avoid excessive memory consumption caused by holding too many AVPlayer instances, which may cause the system to terminate the application in certain cases.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVPlayer](#class-avplayer)> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400101 | No memory. Return by callback. |

**Example:**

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

**Function:** Creates an audio/video recording instance.
An application can create multiple audio/video recording instances. However, because the device shares the audio channel, only one instance can record audio on a device. When a second instance is created to record audio, the creation fails due to an audio channel conflict.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVRecorder](#class-avrecorder)> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400101 | No memory. Return by callback. |

**Example:**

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

**Function:** Creates a video transcoding instance.
No more than two video transcoding instances can be created.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVTranscoder](#class-avtranscoder)> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400101 | No memory. Return by callback. |

**Example:**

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

**Function:** Creates an audio pool instance.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| maxStreams | Int32 | Yes | - | Maximum number of streams that can be played at the same time. The value range is 1 to 32. |
| audioRenderInfo | AudioRendererInfo | Yes | - | Audio renderer information. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[SoundPool](#class-soundpool)> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400101 | No memory. Return by callback. |

**Example:**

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

**Function:** Describes an audio/video file resource. It is used for the DataSource playback mode. Usage scenario: when the application has not obtained the complete audio/video resource, the user is allowed to create a playback instance and start playback, so as to implement early playback.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop callback

```cangjie
public mut prop callback: Callback3ArgumentWithReturn<Array<UInt8>, UInt32, Int64, Int32>
```

**Function:** User-defined callback function used to fill in data. - buffer: the memory to be filled, mandatory. - length: the maximum length of the memory to be filled, mandatory. - pos: the position of the filled data in the resource file, optional. When fileSize is set to -1, this parameter is not allowed. - Return value, a number, indicating the length of the filled data. Returning -1 indicates the end of the stream, and returning -2 indicates an unrecoverable error.

**Type:** [Callback3ArgumentWithReturn](../arkinterop/cj-api-callback_invoke.md#class-callback3argumentwithreturna-b-c-d)\<Array<UInt8>, UInt32, Int64, Int32>

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop fileSize

```cangjie
public mut prop fileSize: Int64
```

**Function:** Size of the file to be played, in bytes. -1 indicates that the size is unknown. If fileSize is set to -1, the playback mode is similar to live streaming, seek and setSpeed operations cannot be performed, and the loop attribute cannot be set, so playback cannot be restarted.

**Type:** Int64

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### init(Int64, Callback3ArgumentWithReturn\<Array<UInt8>, UInt32, Int64, Int32>)

```cangjie
public init(
        fileSize: Int64,
        callback: Callback3ArgumentWithReturn<Array<UInt8>, UInt32, Int64, Int32>
    )
```

**Function:** Constructor of AVDataSrcDescriptor.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| fileSize | Int64 | Yes | - | Size of the file to be played, in bytes. -1 indicates that the size is unknown. If fileSize is set to -1, the playback mode is similar to live streaming, seek and setSpeed operations cannot be performed, and the loop attribute cannot be set, so playback cannot be restarted. |
| callback | [Callback3ArgumentWithReturn](../arkinterop/cj-api-callback_invoke.md#class-callback3argumentwithreturna-b-c-d)\<Array<UInt8>, UInt32, Int64, Int32> | Yes | - | User-defined callback function used to fill in data. - buffer: the memory to be filled, mandatory. - length: the maximum length of the memory to be filled, mandatory. - pos: the position of the filled data in the resource file, optional. When fileSize is set to -1, this parameter is not allowed. - Return value, a number, indicating the length of the filled data. Returning -1 indicates the end of the stream, and returning -2 indicates an unrecoverable error. |

**Example:**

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

**Function:** Describes an audio/video file resource, which is a special resource playback method. Usage scenario: audio resources in an application are stored contiguously in the same file and need to be played based on the offset and length.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 22

### var fd

```cangjie
public var fd: Int32
```

**Function:** Resource handle.

**Type:** Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 22

### var length

```cangjie
public var length: Int64
```

**Function:** Resource length. Default value is the remaining bytes from the offset in the file. Must be input based on preset resource information. Invalid values will cause audio/video resource parsing errors.

**Type:** Int64

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 22

### var offset

```cangjie
public var offset: Int64
```

**Function:** Resource offset. Default value is 0. Must be input based on preset resource information. Invalid values will cause audio/video resource parsing errors.

**Type:** Int64

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 22

### init(Int32, Int64, Int64)

```cangjie
public init(
        fd: Int32,
        offset!: Int64 = 0,
        length!: Int64 = -1
    )
```

**Function:** Constructs an audio/video file resource descriptor.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 22

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| fd | Int32 | Yes | - | Resource handle, obtained through [getRawFd](../LocalizationKit/cj-apis-resource_manager.md#func-getrawfdstring), or through [open](../CoreFileKit/cj-apis-file_fs.md#static-func-openstring-int64). |
| offset | Int64 | No | 0 | **Named parameter.** Resource offset. The default value is 0. It must be entered based on the preset resource information. An invalid value will cause audio/video resource parsing errors. |
| length | Int64 | No | -1 | **Named parameter.** Resource length. The default value is -1. It must be entered based on the preset resource information. An invalid value will cause audio/video resource parsing errors. |

**Example:**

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

**Function:** Video thumbnail extraction class, used to obtain thumbnails from video resources. Before calling AVImageGenerator methods, an AVImageGenerator instance must first be created through [createAVImageGenerator()](#func-createavimagegenerator).

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

### prop fdSrc

```cangjie
public mut prop fdSrc: AVFileDescriptor
```

**Function:** Media file descriptor. The data source is set through this property.

Usage example:

Assume a contiguously stored media file with an address offset of 0 and a byte length of 100. Its file descriptor is AVFileDescriptor { fd = resource handle; offset = 0; length = 100; }.

> **Note:**
>
> After the resource handle (fd) is passed to an AVImageGenerator instance, other read/write operations are not allowed through this handle, including but not limited to passing the same resource handle to multiple AVPlayer/AVImageGenerator/AVTranscoder instances. Concurrent read/write of a file through the same resource handle causes contention, which will lead to video thumbnail data extraction errors.

**Type:** [AVFileDescriptor](#class-avfiledescriptor)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 22

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400101 | No memory. |
  | 5400102 | Operation not allowed. |

### func fetchFrameByTime(Int64, AVImageQueryOptions, PixelMapParams)

```cangjie
public func fetchFrameByTime(timeUs: Int64, options: AVImageQueryOptions, param: PixelMapParams): PixelMap
```

**Function:** Obtains a video thumbnail.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| timeUs | Int64 | Yes | - | Timestamp in the video of the thumbnail to be obtained, in microseconds (μs). |
| options | [AVImageQueryOptions](#enum-avimagequeryoptions) | Yes | - | Relationship between the timestamp of the thumbnail to be obtained and the video frame. |
| param | [PixelMapParams](#class-pixelmapparams) | Yes | - | Format parameters of the thumbnail to be obtained. |

**Return Value:**

| Type | Description |
|:----|:----|
| [PixelMap](../ImageKit/cj-apis-image.md#class-pixelmap) | Video thumbnail. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400101 | No memory. |
  | 5400102 | Operation not allowed. |
  | 5400106 | Unsupported format. |

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.*
import kit.LocalizationKit.*
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

try {
    let timeUs = 0
    let queryOption = AVImageQueryOptions.AvImageQueryNextSync
    let param = PixelMapParams(width: 300, height: 300)
    let generator = createAVImageGenerator()
    let abilityContext = Global.getAbilityContext() // Application context must be obtained. See usage instructions above.
    let rawFd = Global.getResourceManager().getRawFd("trailer.mp4")    // Replace with your resource path. For file path acquisition, see usage instructions above.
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

**Function:** Releases resources.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400101 | No memory. |

**Example:**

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

**Function:** Audio/video metadata, including various metadata fields.

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop album

```cangjie
public mut prop album: ?String
```

**Function:** Title of the album.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop albumArtist

```cangjie
public mut prop albumArtist: ?String
```

**Function:** Artist of the album.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop artist

```cangjie
public mut prop artist: ?String
```

**Function:** Artist of the media resource.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop author

```cangjie
public mut prop author: ?String
```

**Function:** Author of the media resource.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop composer

```cangjie
public mut prop composer: ?String
```

**Function:** Composer of the media resource.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop customInfo

```cangjie
public mut prop customInfo: ?HashMap<String, String>
```

**Function:** Key-value mapping of custom parameters obtained from moov.meta.list.

**Type:** ?HashMap\<String, String>

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop dateTime

```cangjie
public mut prop dateTime: ?String
```

**Function:** Creation time of the media resource.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop dateTimeFormat

```cangjie
public mut prop dateTimeFormat: ?String
```

**Function:** Creation time of the media resource, output in the format YYYY-MM-DD HH:mm:ss.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop duration

```cangjie
public mut prop duration: ?String
```

**Function:** Duration of the media resource.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop genre

```cangjie
public mut prop genre: ?String
```

**Function:** Type or genre of the media resource.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop hasAudio

```cangjie
public mut prop hasAudio: ?String
```

**Function:** Whether the media resource contains audio.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop hasVideo

```cangjie
public mut prop hasVideo: ?String
```

**Function:** Whether the media resource contains video.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop hdrType

```cangjie
public mut prop hdrType: ?HdrType
```

**Function:** HDR type of the media resource.

**Type:** ?[HdrType](#enum-hdrtype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop location

```cangjie
public mut prop location: ?Location
```

**Function:** Geographic location information of the video.

**Type:** ?[Location](#class-location)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop mimeType

```cangjie
public mut prop mimeType: ?String
```

**Function:** MIME type of the media resource.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop sampleRate

```cangjie
public mut prop sampleRate: ?String
```

**Function:** Audio sampling rate, in hertz (Hz).

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop title

```cangjie
public mut prop title: ?String
```

**Function:** Title of the media resource. In the current version, this is a read-only parameter.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop trackCount

```cangjie
public mut prop trackCount: ?String
```

**Function:** Number of tracks in the media resource.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop videoHeight

```cangjie
public mut prop videoHeight: ?String
```

**Function:** Video height, in pixels (px).

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop videoOrientation

```cangjie
public mut prop videoOrientation: ?String
```

**Function:** Rotation direction of the video, in degrees (°).

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop videoWidth

```cangjie
public mut prop videoWidth: ?String
```

**Function:** Video width, in pixels (px).

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

## class AVMetadataExtractor

```cangjie
public class AVMetadataExtractor {}
```

**Function:** Metadata extraction class, used to obtain metadata from media resources. Before calling AVMetadataExtractor methods, an AVMetadataExtractor instance must first be created through createAVMetadataExtractor().
For a demo of obtaining audio or video metadata, see: [Obtaining Media Metadata with AVMetadataExtractor (Cangjie)](../../media/media/cj-avmetadataextractor.md).

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### prop fdSrc

```cangjie
public mut prop fdSrc: ?AVFileDescriptor
```

**Function:** Media file descriptor. The data source is set through this property. Before obtaining metadata, the data source property must be set. Usage example: Assume a contiguously stored media file with an address offset of 0 and a byte length of 100. Its file descriptor is AVFileDescriptor { fd = resource handle; offset = 0; length = 100; }. After the resource handle (fd) is passed to an AVMetadataExtractor instance, other read/write operations are not allowed through this handle, including but not limited to passing the same resource handle to multiple AVPlayer/[AVMetadataExtractor](#class-avmetadataextractor)/[AVImageGenerator](#class-avimagegenerator)/[AVTranscoder](#class-avtranscoder) instances. Concurrent read/write of a file through the same resource handle causes contention, which will lead to audio/video metadata extraction errors.

**Type:** ?[AVFileDescriptor](#class-avfiledescriptor)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

### func fetchMetadata(AsyncCallback\<AVMetadata>)

```cangjie
public func fetchMetadata(callback: AsyncCallback<AVMetadata>): Unit
```

**Function:** Obtains media metadata.

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVMetadata](#class-avmetadata)> | Yes | - | Callback function. Returns the audio/video metadata object ([AVMetadata](#class-avmetadata)) asynchronously. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Returned by callback. |
  | 5400106 | Unsupported format. Returned by callback. |
  | 5411012 | Http cleartext traffic is not permitted. |

**Example:**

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

**Function:** Releases resources.

**System Capability:** SystemCapability.Multimedia.Media.AVMetadataExtractor

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. When resources are released successfully, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Returned by callback. |

**Example:**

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

**Function:** Playback management API, used to manage and play media resources. It supports audio/video playback, playback control (play, pause, stop, seek, speed change, and so on), state management, and event listening, and is applicable to various scenarios such as local audio/video playback, network streaming playback, and live streaming. Using AVPlayer, playback capabilities can be implemented quickly, the development process is simplified, and application performance and user experience are improved. Before calling AVPlayer methods, an AVPlayer instance must first be created through createAVPlayer().

When using AVPlayer instance methods, developers are advised to register related callbacks to proactively obtain the current state changes. onStateChange(...): listens for the AVPlayerState state machine switching. onError(...): listens for error events.
The application needs to control the number of AVPlayer instances and should call release() in a timely manner after playback ends to release resources. It is recommended that the number of simultaneously held AVPlayer instances be within a reasonable range, so as to avoid excessive memory consumption that triggers the system protection mechanism to terminate the application.
For the audio/video playback development guide, see: [Playing Audio Using AVPlayer](../../media/media/cj-avplayer-playback.md).

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop audioInterruptMode

```cangjie
public mut prop audioInterruptMode: ?InterruptMode
```

**Function:** Audio focus model. The default value is ShareMode. This is a dynamic property. It can be set only in the prepared, playing, paused, or completed state. Set it before calling play() for the first time so that the interrupt mode takes effect from then on. Audio focus event: after audioInterruptMode is set, when multiple audio/video resources are played at the same time, the audioInterrupt event is triggered based on the audio focus model.

**Type:** ?InterruptMode

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop audioRendererInfo

```cangjie
public mut prop audioRendererInfo: ?AudioRendererInfo
```

**Function:** Sets the audio renderer information. If the media source contains video, the default usage is StreamUsageMovie; otherwise, the default usage is StreamUsageMusic, and the default value of rendererFlags is 0. If the default usage does not meet the requirements, AudioRendererInfo must be configured proactively. It can be set only in the initialized state, and should be set before calling prepare() for the first time so that the audio renderer information takes effect later. Constraints: When the usage of audioRendererInfo changes, audioEffectMode is restored to the default value; before calling setLoudnessGain, audioRendererInfo must be set, and the usage parameter must be StreamUsageMusic, StreamUsageMovie, or StreamUsageAudiobook.

**Type:** ?AudioRendererInfo

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop currentTime

```cangjie
public prop currentTime: Int32
```

**Function:** Current playback position, in milliseconds (ms). This is a queryable parameter. A return value of (-1) indicates an invalid value. It is valid in the prepared, playing, paused, or completed state. In live streaming scenarios, (-1) is returned by default.

**Type:** Int32

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop dataSrc

```cangjie
public mut prop dataSrc: ?AVDataSrcDescriptor
```

**Function:** Streaming media resource descriptor. It can be set only in the idle state. If it is not set, the player has no playback source and cannot play. Usage scenario: the application plays a file downloaded from the remote end to the local end, and plays the obtained resource data in advance when the complete audio/video resource has not been downloaded. If the obtained resource data is written to a local file and read from the local file at the same time, the capability of playing while caching can be implemented. Supported video formats (mp4, mpeg-ts, mkv). Supported audio formats (m4a, aac, mp3, ogg, wav, flac, amr, ape). Usage example: assume that the user is obtaining an audio/video media file from a remote server and wants to play the downloaded part while downloading to the local end: 1. The user needs to obtain the total size of the media file (in bytes) and set it to -1 if the size cannot be obtained. 2. The user needs to implement the callback function func for filling data. If size = -1, the form of func is: func(buffer: Array<UInt8>, length: number), and the player obtains data only in order; otherwise, the form of func is: func(buffer: Array<UInt8>, length: number, pos: number), and the player seeks and obtains data as required. 3. The user sets AVDataSrcDescriptor {fileSize = size, callback = func}. Precautions: if the mp4/m4a format is played, the user must ensure that the moov field (media information field) is before the mdat field (media data field), or that the fields before moov are less than 10 MB; otherwise, parsing fails and playback cannot be performed.

**Type:** ?[AVDataSrcDescriptor](#class-avdatasrcdescriptor)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop duration

```cangjie
public prop duration: Int32
```

**Function:** Audio/video duration, in milliseconds (ms). This is a queryable parameter. A return value of (-1) indicates an invalid value. It is valid in the prepared, playing, paused, or completed state. In live streaming scenarios, (-1) is returned by default.

**Type:** Int32

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop fdSrc

```cangjie
public mut prop fdSrc: ?AVFileDescriptor
```

**Function:** Media file descriptor. It can be set only in the idle state. If it is not set, the player has no playback source and cannot play. Usage scenario: media resources in the application are stored contiguously in the same file. Supported video formats (mp4, mpeg-ts, mkv). Supported audio formats (m4a, aac, mp3, ogg, wav, flac, amr, ape). Usage example: assume a contiguously stored media file: video 1 (address offset: 0, byte length: 100); video 2 (address offset: 101, byte length: 50); video 3 (address offset: 151, byte length: 150); 1. Play video 1: [AVFileDescriptor](#class-avfiledescriptor) { fd = resource handle; offset = 0; length = 100; }. 2. Play video 2: AVFileDescriptor { fd = resource handle; offset = 101; length = 50; }. 3. Play video 3: AVFileDescriptor { fd = resource handle; offset = 151; length = 150; }. If it is an independent media file: use src=fd://xx.

**Type:** ?[AVFileDescriptor](#class-avfiledescriptor)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop height

```cangjie
public prop height: Int32
```

**Function:** Video height, in pixels (px). This is a queryable parameter. A return value of (0) indicates an invalid value. It is valid in the prepared, playing, paused, or completed state.

**Type:** Int32

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop loop

```cangjie
public mut prop loop: Bool
```

**Function:** Loop playback property. The default value is false. If it is set to true, loop playback is enabled. This is a dynamic property. It can be set only in the prepared, playing, or paused state. This property cannot be set in the live streaming state. Loop playback behavior: when loop is set to true, playback jumps to the beginning and restarts after reaching the end, and the endOfStream event is triggered; when loop is not set or loop is set to false, the stateChange event is triggered to report the completed state after playback reaches the end.

**Type:** Bool

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop state

```cangjie
public prop state: AVPlayerState
```

**Function:** Audio/video playback state. It is valid in all states and is a queryable parameter.

**Type:** [AVPlayerState](#enum-avplayerstate)

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop surfaceId

```cangjie
public mut prop surfaceId: ?String
```

**Function:** Video window ID. It can be initialized only in the initialized state. After initialization, it can be set again in the prepared, playing, paused, or completed/stopped state. After it is set again, video playback is rendered in the new window. Usage scenario: window rendering during video playback (not involved in pure audio playback). Usage example: create a surfaceId through the getXComponentSurfaceId API.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop url

```cangjie
public mut prop url: ?String
```

**Function:** Media URL. It can be set only in the idle state. If it is not set, the player has no playback source and cannot play. Supported video formats: mp4, mpeg-ts, mkv. Supported audio formats: m4a, aac, mp3, ogg, wav, flac, amr, ape. Supported path examples: 1. fd type playback: fd://xx. 2. HTTP network playback: `http://xx`. 3. HTTPS network playback: `https://xx`. 4. HLS network playback path: `http://xx` or `https://xx`. - To set a network playback path, the permission ohos.permission.INTERNET must be declared. Related error code: 201 Permission verification failed. - After the resource handle is passed to an AVPlayer instance, do not perform other read/write operations through this handle, including but not limited to passing the same resource handle to multiple AVPlayer / [AVMetadataExtractor](#class-avmetadataextractor) / [AVImageGenerator](#class-avimagegenerator) / [AVTranscoder](#class-avtranscoder) instances. Concurrent read/write of a file through the same resource handle causes contention, which will lead to media player data acquisition errors.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop videoScaleType

```cangjie
public mut prop videoScaleType: ?VideoScaleType
```

**Function:** Video scaling mode. The default value is VideoScaleTypeFit. This is a dynamic property. It can be set only in the prepared, playing, paused, or completed state.

**Type:** ?[VideoScaleType](#enum-videoscaletype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### prop width

```cangjie
public prop width: Int32
```

**Function:** Video width, in pixels (px). This is a queryable parameter. A return value of (0) indicates an invalid value. It is valid in the prepared, playing, paused, or completed state.

**Type:** Int32

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### func addSubtitleFromUrl(String, AsyncCallback\<Unit>)

```cangjie
public func addSubtitleFromUrl(url: String, callback: AsyncCallback<Unit>): Unit
```

**Function:** Adds an external subtitle to the video based on the URL. Currently, this is supported only when it is set together with the video resource (the external subtitle is set after fdSrc is set for the AVPlayer video resource).

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| url | String | Yes | - | Address of the external subtitle file. HTTP/HTTPS network addresses and local file paths are supported. Currently supported subtitle file formats include common formats such as srt and vtt. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** Cancels the playback of a specified audio/video track when AVPlayer is used to play a multi-audio-track video. It can be called in the prepared/playing/paused state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int32 | Yes | - | Track index of the multi-audio/video resource, which comes from the track information MediaDescription obtained by the getTrackDescription API. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** Obtains playback process information. It can be called in the prepared/playing/paused state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[PlaybackInfo](#type-playbackinfo)> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** Obtains the indices of the selected audio/video tracks. It can be called in the prepared/playing/paused state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Array\<Int32>> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |

**Example:**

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

**Function:** Obtains audio/video track information. It can be called in the prepared/playing/paused state. To obtain information about all audio/video tracks, call this API after the data loading callback.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Array\<[MediaDescription](#type-mediadescription)>> | Yes | - | Callback function. When audio/video track information is obtained successfully, err is undefined and data is the obtained MediaDescription array; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** Unsubscribes from the event for obtaining the maximum audio level value.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<Float32>> | No | None | **Named parameter.** Callback method for the maximum audio level value update event. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the amplitudeUpdate event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the audio focus change event.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<InterruptEvent> | No | None | **Named parameter.** Callback method for the audio focus change event. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the audioInterrupt event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the event for listening to audio stream output device changes and reasons.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<AudioStreamDeviceChangeInfo> | No | None | **Named parameter.** Callback function that returns the output device description information and change reason of the current audio stream. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the audioOutputDeviceChangeWithInfo event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the event for the list of bitrates available for an HLS/DASH network stream. This event is reported after prepare is called.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<Int32>> | No | None | **Named parameter.** Callback method for the event reporting the bitrates available for an HLS/DASH network stream. An array is used to store the supported bitrates. If the array length is 0, the specified bitrate is not supported. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the availableBitrates event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the event indicating that setBitrate takes effect.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32> | No | None | **Named parameter.** Callback method for the event indicating that setBitrate takes effect, reporting the effective bitrate. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the bitrateDone event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the audio/video buffering update event.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[OnBufferingUpdateHandler](#type-onbufferingupdatehandler) | No | None | **Named parameter.** Playback buffering event callback method. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the bufferingUpdate event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the event reporting the duration of the playback resource.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32> | No | None | **Named parameter.** Callback function. Returns the resource duration. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the durationUpdate event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the event indicating that the resource has been played to the end.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | No | None | **Named parameter.** Callback method for the event indicating that the resource has been played to the end. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the endOfStream event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the playback error event.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | No | None | **Named parameter.** Error event callback method. When an error occurs during use of the player, the error code ID and error information are provided. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the error event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the playback rate setting completion event.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[OnPlaybackRateDone](#type-onplaybackratedone) | No | None | **Named parameter.** Callback method for the playback rate setting completion event. If this parameter is specified, only this callback is unregistered; otherwise, all callbacks are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the event indicating that seek takes effect.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32> | No | None | **Named parameter.** Callback function. Callback method for the event indicating that seek takes effect. Only the time position requested by the user is reported. Video playback: SeekMode may cause the actual seek position to deviate from the user setting. The precise position must be obtained through currentTime. The time reported by the event callback only represents the completion of a user request. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the seekDone event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the update event indicating that the first frame of video playback starts to be rendered.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | No | None | **Named parameter.** Callback method for the event indicating that the first frame of video playback starts to be rendered. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the startRenderFrame event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the event of AVPlayerState state machine switching.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[OnAVPlayerStateChangeHandle](#type-onavplayerstatechangehandle) | No | None | **Named parameter.** State machine switching event callback method. All callback methods registered for the stateChange event are unregistered. Unregistering a single listener is not supported. |

**Example:**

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

**Function:** Unsubscribes from the event for obtaining external subtitles.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[SubtitleInfo](#class-subtitleinfo)> | No | None | **Named parameter.** Callback method for the external subtitle event. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the subtitleUpdate event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the event reporting the current playback time of the resource.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32> | No | None | **Named parameter.** Callback function. Returns the current time. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the timeUpdate event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the track change event.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[OnTrackChangeHandler](#type-ontrackchangehandler) | No | None | **Named parameter.** Callback method for the track change event. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the trackChange event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the track information update event.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<[MediaDescription](#type-mediadescription)>> | No | None | **Named parameter.** Callback method for the track information update event. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the trackInfoUpdate event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the video playback width and height change event.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[OnVideoSizeChangeHandler](#type-onvideosizechangehandler) | No | None | **Named parameter.** Callback method for the video playback width and height change event. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the videoSizeChange event are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the event indicating that setVolume takes effect.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Float32> | No | None | **Named parameter.** Callback method for the event indicating that setVolume takes effect, reporting the effective media volume. If this parameter is specified, only this callback method is unregistered; otherwise, all callback methods of the volumeChange event are unregistered. |

**Example:**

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

**Function:** Subscribes to the maximum audio level value (amplitude intensity), which is used in scenarios such as audio visualization. It is reported periodically during audio resource playback. The level value indicates the instantaneous amplitude of the audio signal.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<Float32>> | Yes | - | Callback method for the maximum audio level value update event. |

**Example:**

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

**Function:** Listens for the audio focus change event. When multiple audio/video resources are played at the same time, this event is triggered based on the audio focus model InterruptMode. The application needs to handle different focus change events accordingly. For details, see Handling Audio Focus Events.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<InterruptEvent> | Yes | - | Callback method for the audio focus change event. |

**Example:**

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

**Function:** Subscribes to changes of the audio stream output device and the reason.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<AudioStreamDeviceChangeInfo> | Yes | - | Callback function that returns the output device description information and change reason of the current audio stream. |

**Example:**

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

**Function:** Listens for the list of bitrates available for an HLS/DASH network stream. This event is reported only after the prepared state is switched to.
Usage scenario: after the available bitrate list is obtained through this event, the setBitrate API can be called to specify the playback bitrate. If the array length is 0, the specified bitrate is not supported.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<Int32>> | Yes | - | Callback method for the event reporting the bitrates available for an HLS/DASH network stream. An array is used to store the supported bitrates. If the array length is 0, the specified bitrate is not supported. |

**Example:**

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

**Function:** Listens for the event indicating that setBitrate takes effect.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32> | Yes | - | Callback method for the event indicating that setBitrate takes effect, reporting the effective bitrate. |

**Example:**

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

**Function:** Subscribes to the audio/video buffering update event. Only network playback supports this subscription event.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [OnBufferingUpdateHandler](#type-onbufferingupdatehandler) | Yes | - | Playback buffering event callback method. |

**Example:**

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

**Function:** Listens for the duration of the playback resource, in milliseconds (ms), which is used to refresh the length of the progress bar. By default, it is reported only once in the prepared state, and some special streams are allowed to refresh the duration multiple times.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32> | Yes | - | Callback function. Returns the resource duration. |

**Example:**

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

**Function:** Listens for the event indicating that the resource has been played to the end. If the user sets loop to true, playback jumps to the beginning and restarts; if the user does not set loop, the completed state is reported through stateChange.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | Yes | - | Callback method for the event indicating that the resource has been played to the end. |

**Example:**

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

**Function:** Listens for AVPlayer error events. This event is used only to indicate errors and does not require the user to stop playback control actions. If AVPlayerState also switches to the error state at this time, the user needs to exit the playback operation through reset() or release(). If the playback state is still the error state after the reset() method is called, it is recommended to directly call the release() method to exit the playback operation.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | Yes | - | Error event callback method. When an error occurs during use of the player, the error code ID and error information are provided. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details about the following error codes, see [Universal Error Codes](../cj-errorcode-universal.md) and [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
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

**Example:**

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

**Function:** Subscribes to the playback rate setting completion event. The callback returns the playback rate after setting.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [OnPlaybackRateDone](#type-onplaybackratedone) | Yes | - | Callback method for the playback rate setting completion event, reporting the playback rate after setting. |

**Example:**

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

**Function:** Listens for the event indicating that the seek method takes effect. After the seek method is called, this event confirms whether it takes effect.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32> | Yes | - | Callback function. Callback method for the event indicating that seek takes effect. Only the time position requested by the user is reported. Video playback: SeekMode may cause the actual seek position to deviate from the user setting. The precise position must be obtained through currentTime. The time reported by the event callback only represents the completion of a user request. |

**Example:**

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

**Function:** Subscribes to the update event indicating that the first frame of video playback starts to be rendered. Only video playback supports this subscription event. This event only indicates that the playback service sends the first frame to the display module; the actual effect depends on the rendering performance of the display service.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | Yes | - | Callback method for the event indicating that the first frame of video playback starts to be rendered. |

**Example:**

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

**Function:** Registers a listener for AVPlayerState state machine switching.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [OnAVPlayerStateChangeHandle](#type-onavplayerstatechangehandle) | Yes | - | State machine switching event callback method. If multiple listeners are registered, the last registration takes effect. |

**Example:**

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

**Function:** Subscribes to the external subtitle event. When an external subtitle exists, the user is notified through the subscribed callback method. The user can subscribe to only one callback method for the external subtitle event. If the user subscribes repeatedly, the callback interface of the last subscription prevails.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[SubtitleInfo](#class-subtitleinfo)> | Yes | - | Callback method for the external subtitle event. |

**Example:**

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

**Function:** Listens for the current resource playback time, in milliseconds (ms), which is used to refresh the current position of the progress bar. By default, it is reported once every 100 ms, and time changes caused by user operations (seek) are reported immediately.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32> | Yes | - | Callback function. Returns the current playback time, in milliseconds (ms). |

**Example:**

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

**Function:** Subscribes to the track change event. When the played track changes, the user is notified through the subscribed callback method. The user can subscribe to only one callback method for the track change event. If the user subscribes repeatedly, the callback interface of the last subscription prevails.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [OnTrackChangeHandler](#type-ontrackchangehandler) | Yes | - | Callback method for the track change event. |

**Example:**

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

**Function:** Subscribes to the track information update event. When the played track is updated, the user is notified through the subscribed callback method. The user can subscribe to only one callback method for the track change event. If the user subscribes repeatedly, the callback interface of the last subscription prevails.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Array\<[MediaDescription](#type-mediadescription)>> | Yes | - | Callback method for the track information update event. |

**Example:**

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

**Function:** Listens for the video playback width and height change event. Only video playback supports this subscription event. By default, it is reported only once in the prepared state, but HLS streams report it when the resolution is switched.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [OnVideoSizeChangeHandler](#type-onvideosizechangehandler) | Yes | - | Callback method for the video playback width and height change event. |

**Example:**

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

**Function:** Listens for the event indicating that the setVolume method takes effect. After the setVolume method is called, this event confirms whether it takes effect.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Float32> | Yes | - | Callback method for the event indicating that setVolume takes effect, reporting the effective media volume. |

**Example:**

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

**Function:** Pauses audio/video playback. It can be called only in the playing state.
It must be called after play. After the call is successful, the player enters the paused state, and playback can be resumed by calling the play API.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback method for pausing playback. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** Starts audio/video playback. It can be called only in the prepared/paused/completed state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback method for starting playback. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details about the following error codes, see [Universal Error Codes](../cj-errorcode-universal.md) and [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :---- |
  | 801 | Capability not supported. Return by callback. |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** Prepares for audio/video playback. This method initializes the decoder, parses media resource information, and prepares audio/video output devices for playback. It can be called only after the stateChange event is successfully triggered to the initialized state.
It must be called before play. After the call is successful, the player enters the prepared state, and the play API can then be called to start playback.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback method for preparing playback. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400106 | Unsupported format. Return by callback. |

**Example:**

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

**Function:** The application needs to create AVPlayer objects based on actual service requirements and call the release() method in a timely manner after playback ends to release resources, so as to avoid holding too many instances at the same time and causing excessive memory consumption, which may cause the system to terminate the application.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback method for destroying playback. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** Resets playback, restores the player to the idle state, and clears the configured media resource. It can be called only in the initialized/prepared/playing/paused/completed/stopped/error state.
It must be called in a state other than released. After the call is successful, the player enters the idle state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback method for resetting playback. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** Seeks to a specified playback position. It can be called only in the prepared/playing/paused/completed state. Whether the seek takes effect can be confirmed through the [onSeekDone](#func-onseekdonecallback1argumentint32) event.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| timeMs | Int32 | Yes | - | Specified seek time point, in milliseconds (ms). The value range is 0, [duration]. When the mode is SeekContinuous, the value can be -1, indicating the end of SeekContinuous mode. The value must be an integer. |
| mode | ?[SeekMode](#enum-seekmode) | No | None | **Named parameter.** Seek mode based on video I-frames. The default value is SeekPrevSync mode. It is set only during video resource playback. |

**Example:**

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

**Function:** When AVPlayer is used to play a resource with multiple audio/video tracks, the user is allowed to switch to a specified track in a specified mode to continue playback. It can be called in the prepared/playing/paused state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| index | Int32 | Yes | - | Track index of the multi-audio/video resource. The value must be an integer. It can be read from the value corresponding to MdKeyTrackIndex in the audio/video track information MediaDescription returned by the getTrackDescription API. For the Object type and range of each key value, see the description of the corresponding key value in MediaDescriptionKey. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |
| mode | ?[SwitchMode](#enum-switchmode) | No | None | **Named parameter.** Track switching mode. It takes effect only when the video track of a DASH or HLS network stream is switched. Smooth indicates smooth switching (switching at the end of a segment), and IMMEDIATE indicates immediate switching. The default value is Smooth. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** Sets the bitrate to play the streaming media resource at the specified bitrate. Currently, this is valid only for HLS/DASH network streams. By default, AVPlayer selects an appropriate bitrate based on the network connection speed. It can be called only in the prepared/playing/paused/completed state. Whether it takes effect can be confirmed through the bitrateDone event.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| bitrate | Int32 | Yes | - | Specified bitrate, in bits per second (bps). The list of bitrates available for the current HLS/DASH network stream must be obtained through the availableBitrates event. If the bitrate specified by the user is not in the list, the player selects the closest bitrate from the available bitrate list. If the length of the bitrate list obtained through the availableBitrates event is 0, specifying a bitrate is not supported, and no bitrateDone callback is generated. |

**Example:**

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

**Function:** Sets audio mute or cancels audio mute.
It can be called only in the prepared/playing/paused/completed state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| mediaType | [MediaType](#enum-mediatype) | Yes | - | Media type enum, which determines the control range of muting or screen display. API version 12-19: only MediaTypeAud is supported, which affects audio muting. API version 20 and later: MediaTypeVid is supported, which affects video screen display. |
| muted | Bool | Yes | - | API version 12-19: only the audio playback strategy can be set, indicating whether audio is played muted. true indicates muted playback, and false indicates unmuted playback. API version 20 and later: the video playback strategy can also be set, indicating whether the video screen is turned off. true indicates that the screen is turned off, and false indicates that the screen is restored. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** Sets the playback strategy. It can be called only in the initialized state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| strategy | [PlaybackStrategy](#class-playbackstrategy) | Yes | - | Playback strategy configuration object, used to set various player parameters, such as preferredWidth, preferredHeight, preferredBufferDuration, preferredHdr, and mutedMediaType, to optimize the playback experience. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** Sets the media playback volume. It can be called only in the prepared/playing/paused/completed state. Whether it takes effect can be confirmed through the [onVolumeChange](#func-onvolumechangecallback1argumentfloat32) event.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| volume | Float32 | Yes | - | Specified relative volume. The value range is [0.00, 1.00]. 1 indicates the maximum volume, that is, 100%. |

**Example:**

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

**Function:** Stops audio/video playback. It can be called only in the prepared, playing, paused, or completed state. After the call is successful, the player enters the stopped state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |

**Example:**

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

**Function:** AVRecorder is an audio/video recording management class used for full-process management of audio/video recording. It supports audio recording, video recording, and mixed audio/video recording, and can flexibly configure encoding parameters, add watermarks, set metadata, and listen for recording states and error events. It is applicable to scenarios such as recording audio and video to a file, including scenarios where recording continuity must be maintained during audio stream interruption and audio amplitude must be monitored in real time. Before calling AVRecorder methods, an AVRecorder instance must first be created through the createAVRecorder API. Typical recording process: [createAVRecorder](#func-createavrecorderasynccallbackavrecorder) → prepare → getInputSurface (for pure video/audio/video recording) → start → pause/resume → stop → release.
- The camera video recording function must be used together with the camera module. For details about how to use the camera module APIs, see Camera Management.
- When a camera is used for video recording, it must work with the camera module. For details about how to use the camera module APIs, see Camera Management.
For audio/video recording examples, see: Audio Recording Development Guide and Video Recording Development Guide.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop state

```cangjie
public prop state: AVRecorderState
```

**Function:** Audio/video recording state.

**Type:** [AVRecorderState](#enum-avrecorderstate)

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### func getAudioCapturerMaxAmplitude(AsyncCallback\<Int32>)

```cangjie
public func getAudioCapturerMaxAmplitude(callback: AsyncCallback<Int32>): Unit
```

**Function:** Obtains the current maximum audio amplitude. It is applicable to scenarios where audio amplitude needs to be monitored in real time, such as recording volume visualization and audio quality detection.
It must be called between prepare and stop.
When this API is called, the obtained return value is the maximum audio amplitude in the period from the last time the maximum amplitude was obtained to the current time. For example, if the maximum amplitude is obtained at 1s, the maximum amplitude obtained at 2s is the maximum value in the period from 1s to 2s.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Int32> | Yes | - | Callback function. When the current maximum audio amplitude is obtained successfully, err is undefined and data is the obtained maximum amplitude; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Obtains available encoder parameters. It is applicable to scenarios where an appropriate encoder needs to be selected based on device capabilities.
It must be called in a state other than released/error.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Array\<[EncoderInfo](#class-encoderinfo)>> | Yes | - | Callback function. When available encoder parameters are obtained successfully, err is undefined and data is the obtained encoder parameters; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Obtains the real-time configuration parameters. It is applicable to scenarios where it is necessary to confirm whether the recording configuration is correctly applied, such as debugging recording parameters and verifying whether the configuration takes effect.
It must be called after prepare.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AVRecorderConfig](#class-avrecorderconfig)> | Yes | - | Callback function. When the real-time configuration parameters are obtained successfully, err is undefined and data is the obtained configuration parameters; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Obtains the current audio capture parameters. It is applicable to scenarios where it is necessary to confirm the current audio capture device type or verify the audio configuration.
It must be called between prepare and stop.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<AudioCapturerChangeInfo> | Yes | - | Callback function. When audio capture parameters are obtained successfully, err is undefined and data is the obtained audio.AudioCapturerChangeInfo; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Obtains the surface required for recording. It is applicable to scenarios where the surface needs to be obtained to pass video data during pure video or audio/video recording. The camera video recording function must be used together with the camera module. For details, see Camera Management.
Developers obtain a surfaceBuffer from this surface and fill in the video data to be recorded. The filled video data must carry a timestamp (in ns) and buffer size, and the start time of the timestamp is based on the system startup time.
It must be called between prepare and start.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<String> | Yes | - | Callback function. When the surface is obtained successfully, err is undefined and data is the obtained surfaceId; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Unsubscribes from the callback event of recording configuration changes.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<AudioCapturerChangeInfo> | No | None | **Named parameter.** Callback function used to receive the complete information of the changed recording configuration. If a parameter is specified, the corresponding callback is removed (the callback object cannot be an anonymous function); otherwise, all callbacks are removed. |

**Example:**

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

**Function:** Unsubscribes from the recording error event.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | No | None | **Named parameter.** Callback method for the recording error event. If this parameter is specified, only this callback is unregistered; otherwise, all callbacks are unregistered. |

**Example:**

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

**Function:** Unsubscribes from the recording state machine switching event.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[OnAVRecorderStateChangeHandler](#type-onavrecorderstatechangehandler) | No | None | **Named parameter.** Callback method for the recording state change event. If this parameter is specified, only this callback is unregistered; otherwise, all callbacks are unregistered. |

**Example:**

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

**Function:** Subscribes to the callback event of audio recording configuration changes. When the recording configuration changes, the callback is triggered to return the complete information of the changed recording configuration.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<AudioCapturerChangeInfo> | Yes | - | Callback function, used to receive the complete information of the changed recording configuration. The callback parameter is audioCapturerChangeInfo (the changed recording configuration information, of the type audio.AudioCapturerChangeInfo). |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details about the following error codes, see [Universal Error Codes](../cj-errorcode-universal.md) and [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |
  | 5400105 | Service died. |

**Example:**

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

**Function:** Subscribes to recording error events. It is used only for error notifications and does not change the recording state.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | Yes | - | Callback function, used to receive event notifications. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details about the following error codes, see [Universal Error Codes](../cj-errorcode-universal.md) and [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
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

**Example:**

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

**Function:** Subscribes to recording state machine switching events. The callback returns the new recording state and the reason for the state switch.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [OnAVRecorderStateChangeHandler](#type-onavrecorderstatechangehandler) | Yes | - | Callback method of the recording state change event. It returns the new recording state and the reason for the state change. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details about the following error codes, see [Universal Error Codes](../cj-errorcode-universal.md) and [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |

**Example:**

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

**Function:** Pauses recording.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If the recording is paused successfully, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Prepares for recording. It sets the audio and video recording parameters and initializes the recording context.

**Permission:** ohos.permission.MICROPHONE

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| config | [AVRecorderConfig](#class-avrecorderconfig) | Yes | - | Parameters related to audio and video recording configuration. Set audioSourceType for audio recording and videoSourceType for video recording. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If prepare is successful, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details about the following error codes, see [Universal Error Codes](../cj-errorcode-universal.md) and [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 201 | Permission denied. Return by callback. |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400106 | Unsupported format. Return by callback. |

**Example:**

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

**Function:** Releases audio and video recording resources.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If the audio and video recording resources are released successfully, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Resets audio and video recording and restores the recorder to the initial state so that parameters can be reconfigured.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If audio and video recording is reset successfully, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Resumes recording.
It must be called after pause. After the call is successful, the recorder enters the started state. You can then call pause again to pause recording or call stop to stop recording.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If recording is resumed successfully, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Starts recording.
It must be called after prepare. After the call is successful, the recorder enters the started state. When recording a video, you can call this API only after the getInputSurface API is called successfully.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If recording starts successfully, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Stops recording.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If recording stops successfully, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operate not permit. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Updates the video rotation angle. It is applicable to scenarios where the video rotation angle needs to be dynamically adjusted when the device orientation changes (for example, switching between landscape and portrait).
It must be called between prepare and start.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| rotation | Int32 | Yes | - | Rotation angle, in degrees (°). Only 0°, 90°, 180°, and 270° are supported. If an unsupported angle is passed, error code 401 is returned. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Distinguishes audio-only recording, video-only recording, and audio/video recording by using audioSourceType and videoSourceType. For audio-only recording, only audioSourceType needs to be set. For video-only recording, only videoSourceType needs to be set. For audio/video recording, both audioSourceType and videoSourceType need to be set.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop audioSourceType

```cangjie
public mut prop audioSourceType: ?AudioSourceType
```

**Function:** Selects the audio source type for recording. This parameter is mandatory for audio recording.

**Type:** ?[AudioSourceType](#enum-audiosourcetype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop fileGenerationMode

```cangjie
public mut prop fileGenerationMode: ?FileGenerationMode
```

**Function:** Mode for creating a media file.

**Type:** ?[FileGenerationMode](#enum-filegenerationmode)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop maxDuration

```cangjie
public mut prop maxDuration: ?Int32
```

**Function:** Sets the maximum recording duration, in seconds. The valid value range is [1, 2^31-1]. Invalid input is reset to the maximum value. When the recording reaches the specified duration, it automatically stops and the recording state is reported through the stateChange callback, with [AVRecorderState](#enum-avrecorderstate) = 'stopped' and [StateChangeReason](#enum-statechangereason) = Background.

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop metadata

```cangjie
public mut prop metadata: ?AVMetadata
```

**Function:** Sets metadata information. For details, see [AVMetadata](#class-avmetadata).

**Type:** ?[AVMetadata](#class-avmetadata)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop profile

```cangjie
public mut prop profile: AVRecorderProfile
```

**Function:** Recording profile. This is a mandatory parameter.

**Type:** [AVRecorderProfile](#class-avrecorderprofile)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop rotation

```cangjie
public mut prop rotation: ?Int32
```

**Function:** Video rotation angle for recording, in degrees (°). The MP4 format supports 0°, 90°, 180°, and 270°, and the default value is 0°.

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop url

```cangjie
public mut prop url: String
```

**Function:** Recording output URL: fd://xx (fd number). This is a mandatory parameter.

**Type:** String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop videoSourceType

```cangjie
public mut prop videoSourceType: ?VideoSourceType
```

**Function:** Selects the video source type for recording. This parameter is mandatory for video recording.

**Type:** ?[VideoSourceType](#enum-videosourcetype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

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

**Function:** Constructor of AVRecorderConfig.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| profile | [AVRecorderProfile](#class-avrecorderprofile) | Yes | - | Recording profile. This is a mandatory parameter. |
| url | String | Yes | - | Recording output URL: fd://xx (fd number). This is a mandatory parameter. |
| audioSourceType | ?[AudioSourceType](#enum-audiosourcetype) | No | None | **Named parameter.** Selects the audio source type for recording. This parameter is mandatory for audio recording. |
| videoSourceType | ?[VideoSourceType](#enum-videosourcetype) | No | None | **Named parameter.** Selects the video source type for recording. This parameter is mandatory for video recording. |
| fileGenerationMode | ?[FileGenerationMode](#enum-filegenerationmode) | No | None | **Named parameter.** Mode for creating a media file. |
| metadata | ?[AVMetadata](#class-avmetadata) | No | None | **Named parameter.** Sets metadata information. For details, see [AVMetadata](#class-avmetadata). |
| maxDuration | ?Int32 | No | None | **Named parameter.** Sets the maximum recording duration, in seconds. The valid value range is [1, 2^31-1]. Invalid input is reset to the maximum value. When the recording reaches the specified duration, it automatically stops and the recording state is reported through the stateChange callback, with [AVRecorderState](#enum-avrecorderstate) = 'stopped' and [StateChangeReason](#enum-statechangereason) = Background. |

**Example:**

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

**Function:** Profile for audio and video recording.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop audioBitrate

```cangjie
public mut prop audioBitrate: ?Int32
```

**Function:** Audio encoding bit rate. This parameter is mandatory for audio recording. The unit is bit/s. Value range: - The AAC encoding format supports a bit rate range of [32000, 500000]. - The G711-mulaw encoding format supports a bit rate of 64000. - The MP3 encoding format supports the following bit rates: [8000, 16000, 32000, 40000, 48000, 56000, 64000, 80000, 96000, 112000, 128000, 160000, 192000, 224000, 256000, 320000]. When the MP3 encoding format is used, the mapping between the sampling rate and the bit rate is as follows: - When the sampling rate is lower than 16K, the corresponding bit rate range is [8000, 64000]. - When the sampling rate is 16K\~32K, the corresponding bit rate range is [8000, 160000]. - When the sampling rate is higher than 32K, the corresponding bit rate range is [32000, 320000]. - The AmrNb encoding format supports a bit rate range of [4750, 5150, 5900, 6700, 7400, 7950, 10200, 12200]. - The AmrWb encoding format supports a bit rate range of [6600, 8850, 12650, 14250, 15850, 18250, 19850, 23050, 23850].

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop audioChannels

```cangjie
public mut prop audioChannels: ?Int32
```

**Function:** Number of audio collection channels. This parameter is mandatory for audio recording. - The AAC encoding format supports a value range of [1, 2]. - The G711-mulaw encoding format supports a value of 1. - The MP3 encoding format supports a value range of [1, 2]. - The AMR-NB and AMR-WB encoding formats support a value of 1.

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop audioCodec

```cangjie
public mut prop audioCodec: ?CodecMimeType
```

**Function:** Audio encoding format. This parameter is mandatory for audio recording. AudioAac, AudioMp3, AudioG711mu, AudioAmrNb, and AudioAmrWb are currently supported.

**Type:** ?[CodecMimeType](#enum-codecmimetype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop audioSampleRate

```cangjie
public mut prop audioSampleRate: ?Int32
```

**Function:** Audio sampling rate. This parameter is mandatory for audio recording. The unit is Hz. Value range: - AAC encoding supports the following sampling rates: [8000, 11025, 12000, 16000, 22050, 24000, 32000, 44100, 48000, 64000, 88200, 96000]. - G711-mulaw encoding supports a sampling rate of 8000. - MP3 encoding supports the following sampling rates: [8000, 11025, 12000, 16000, 22050, 24000, 32000, 44100, 48000]. - AmrNb encoding supports a sampling rate of 8000. - AmrWb encoding supports a sampling rate of 16000. In variable bit rate mode, the bit rate is for reference only.

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop enableTemporalScale

```cangjie
public mut prop enableTemporalScale: ?Bool
```

**Function:** Whether video recording supports temporal layer encoding. This parameter is optional for video recording. The default value of enableTemporalScale is false. When it is set to true, some frames in the encoded output bitstream can be skipped.

**Type:** ?Bool

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop fileFormat

```cangjie
public mut prop fileFormat: ContainerFormatType
```

**Function:** Container format of the file. This is a mandatory parameter. MP4, M4A, MP3, WAV, AMR, and AAC container formats are currently supported. The AAC audio container format is ADTS frame header by default. The AudioMp3 encoding format cannot be used in the MP4 container format.

**Type:** [ContainerFormatType](#enum-containerformattype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop isHdr

```cangjie
public mut prop isHdr: ?Bool
```

**Function:** HDR encoding. This parameter is optional for video recording. The default value of isHdr is false, which has no requirement on the encoding format. When isHdr is true, the corresponding encoding format must be video/hevc.

**Type:** ?Bool

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop videoBitrate

```cangjie
public mut prop videoBitrate: ?Int32
```

**Function:** Video encoding bit rate. This parameter is mandatory for video recording. The value range is [10000, 100000000], in bit/s.

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop videoCodec

```cangjie
public mut prop videoCodec: ?CodecMimeType
```

**Function:** Video encoding format. This parameter is mandatory for video recording. VideoAvc and VideoHevc are currently supported.

**Type:** ?[CodecMimeType](#enum-codecmimetype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop videoFrameHeight

```cangjie
public mut prop videoFrameHeight: ?Int32
```

**Function:** Video frame height. This parameter is mandatory for video recording. The value range is [144, 4096], in pixels (px).

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop videoFrameRate

```cangjie
public mut prop videoFrameRate: ?Int32
```

**Function:** Video frame rate. This parameter is mandatory for video recording. The recommended range is [1, 60], in frames per second (fps).

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop videoFrameWidth

```cangjie
public mut prop videoFrameWidth: ?Int32
```

**Function:** Video frame width. This parameter is mandatory for video recording. The value range is [176, 4096], in pixels (px).

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

## class AVTranscoder

```cangjie
public class AVTranscoder {}
```

**Function:** Video transcoding management API, used for video transcoding. Before calling methods of AVTranscoder, you need to create an AVTranscoder instance through createAVTranscoder().
For the video transcoding development guide, see [Transcoding Audio and Video with AVTranscoder (Cangjie)](../../media/media/cj-avtranscoder.md).

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

### prop fdDst

```cangjie
public mut prop fdDst: Int32
```

**Function:** Target media file descriptor. The data output is set through this property. After an AVTranscoder instance is created, the fdSrc and fdDst properties must be set. - After the resource handle (fd) is passed to the AVTranscoder instance, do not perform other read/write operations through the handle, including but not limited to passing the same resource handle to multiple AVPlayer/[AVMetadataExtractor](#class-avmetadataextractor)/[AVImageGenerator](#class-avimagegenerator)/[AVTranscoder](#class-avtranscoder) instances. - Concurrent read/write of a file through the same resource handle causes contention, which will lead to video transcoding data acquisition errors.

**Type:** Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :---- |
  | 5400102 | Operation not allowed. |

### prop fdSrc

```cangjie
public mut prop fdSrc: AVFileDescriptor
```

**Function:** Source media file descriptor. The data source is set through this property. Usage example: Assume a contiguously stored media file with an address offset of 0 and a byte length of 100. Its file descriptor is AVFileDescriptor { fd = resource handle; offset = 0; length = 100; }. - After the resource handle (fd) is passed to the AVTranscoder instance, do not perform other read/write operations through the handle, including but not limited to passing the same resource handle to multiple AVPlayer/[AVMetadataExtractor](#class-avmetadataextractor)/[AVImageGenerator](#class-avimagegenerator)/[AVTranscoder](#class-avtranscoder) instances. - Concurrent read/write of a file through the same resource handle causes contention, which will lead to video transcoding data acquisition errors.

**Type:** [AVFileDescriptor](#class-avfiledescriptor)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :---- |
  | 5400102 | Operation not allowed. |

### func cancel(AsyncCallback\<Unit>)

```cangjie
public func cancel(callback: AsyncCallback<Unit>): Unit
```

**Function:** Cancels video transcoding.
The cancel method can be called only after the prepare(), start(), pause(), or resume() event is successfully triggered.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Unregisters the transcoding complete event.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | No | None | **Named parameter.** Callback method of the complete event. |

**Example:**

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

**Function:** Unregisters the listener for transcoding error events.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | No | None | **Named parameter.** Callback method of the error event. When an error occurs during transcoding, the error code ID and error information are provided. If this parameter is specified, only this callback method is unregistered. Otherwise, all callback methods of the error event are unregistered. |

**Example:**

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

**Function:** Unregisters the transcoding progress update event.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32> | No | None | **Named parameter.** Registered callback of the progress update event. Because only the last registered callback is retained when a callback is registered, you are advised to leave this parameter unspecified. |

**Example:**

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

**Function:** Registers the transcoding complete event and notifies the developer through the registered callback method. A developer can register only one callback method for the complete event. When the same callback is registered repeatedly, the repeated registration is ignored; when different callbacks are registered, the last registered callback is used.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | Yes | - | Callback function. It returns the callback method of the complete event. |

**Example:**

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

**Function:** Listens for AVTranscoder error events. This event is only used for error notifications.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | Yes | - | Callback method of the error event. When an error occurs during transcoding, the error code ID and error information are provided. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details about the following error codes, see [Universal Error Codes](../cj-errorcode-universal.md) and [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 801 | Capability not supported. |
  | 5400101 | No memory. |
  | 5400102 | Operation not allowed. |
  | 5400103 | I/O error. |
  | 5400104 | Time out. |
  | 5400105 | Service died. |
  | 5400106 | Unsupported format. |

**Example:**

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

**Function:** Registers the transcoding progress update event and notifies the developer through the registered callback method. A developer can register only one callback method for the progress update event. When the same callback is registered repeatedly, the repeated registration is ignored; when different callbacks are registered, the last registered callback is used.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32> | Yes | - | Callback function. It returns the progress update event. The parameter number in the function indicates the current transcoding percentage progress. |

**Example:**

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

**Function:** Pauses video transcoding.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Sets video transcoding parameters.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| config | [AVTranscoderConfig](#class-avtranscoderconfig) | Yes | - | Parameters related to video transcoding configuration. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |
  | 5400106 | Unsupported format. Returned by callback. |

**Example:**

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

**Function:** Releases video transcoding resources.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Resumes video transcoding.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Starts video transcoding.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback used to return the result. On success, `err` is `None`; on failure, `err` contains the error information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Represents the parameter settings for video transcoding.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

### prop audioBitrate

```cangjie
public mut prop audioBitrate: ?Int32
```

**Function:** Bit rate of the output audio, in bit rate (bps). The supported range is [1, 500000]. The default value is 48 Kbps.

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

### prop audioCodec

```cangjie
public mut prop audioCodec: ?CodecMimeType
```

**Function:** Encoding format of the output audio. Currently, only AAC is supported. The default value is AAC.

**Type:** ?[CodecMimeType](#enum-codecmimetype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

### prop fileFormat

```cangjie
public mut prop fileFormat: ContainerFormatType
```

**Function:** Container format of the output video file. Currently, MP4 (video transcoding) and M4A (audio-only transcoding) are supported.

**Type:** [ContainerFormatType](#enum-containerformattype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

### prop videoBitrate

```cangjie
public mut prop videoBitrate: ?Int32
```

**Function:** Bit rate of the output video, in bit rate (bps). The default bit rate is set based on the resolution of the output video. The default bit rate is 1 Mbps for [240p, 480P], 2 Mbps for (480P, 720P], 4 Mbps for (720P, 1080P], and 8 Mbps for 1080P and above.

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

### prop videoCodec

```cangjie
public mut prop videoCodec: ?CodecMimeType
```

**Function:** Encoding format of the output video. Currently, only AVC and HEVC are supported. If the source video encoding format is HEVC, the default value is HEVC; otherwise, the default value is AVC.

**Type:** ?[CodecMimeType](#enum-codecmimetype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

### prop videoFrameHeight

```cangjie
public mut prop videoFrameHeight: ?Int32
```

**Function:** Height of the output video frame, in pixels (px). The value range is [240, 2160], and the value cannot exceed the height of the source video frame; values out of range are rejected in the prepare phase. The default value is the height of the source video frame.

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

### prop videoFrameWidth

```cangjie
public mut prop videoFrameWidth: ?Int32
```

**Function:** Width of the output video frame, in pixels (px). The value range is [240, 3840], and the value cannot exceed the width of the source video frame; values out of range are rejected in the prepare phase. The default value is the width of the source video frame.

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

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

**Function:** Constructor of AVTranscoderConfig.

**System Capability:** SystemCapability.Multimedia.Media.AVTranscoder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| audioBitrate | ?Int32 | No | None | **Named parameter.** Bit rate of the output audio, in bit rate (bps). The supported range is [1, 500000]. The default value is 48 Kbps. |
| audioCodec | ?[CodecMimeType](#enum-codecmimetype) | No | None | **Named parameter.** Encoding format of the output audio. Currently, only AAC is supported. The default value is AAC. |
| fileFormat | ?[ContainerFormatType](#enum-containerformattype) | Yes | - | **Named parameter.** Container format of the output video file. Currently, MP4 (video transcoding) and M4A (audio-only transcoding) are supported. |
| videoBitrate | ?Int32 | No | None | **Named parameter.** Bit rate of the output video, in bit rate (bps). The default bit rate is set based on the resolution of the output video. The default bit rate is 1 Mbps for [240p, 480P], 2 Mbps for (480P, 720P], 4 Mbps for (720P, 1080P], and 8 Mbps for 1080P and above. |
| videoCodec | ?[CodecMimeType](#enum-codecmimetype) | No | None | **Named parameter.** Encoding format of the output video. Currently, only AVC and HEVC are supported. If the source video encoding format is HEVC, the default value is HEVC; otherwise, the default value is AVC. |
| videoFrameWidth | ?Int32 | No | None | **Named parameter.** Width of the output video frame, in pixels (px). The value range is [240, 3840], and the value cannot exceed the width of the source video frame; values out of range are rejected in the prepare phase. The default value is the width of the source video frame. |
| videoFrameHeight | ?Int32 | No | None | **Named parameter.** Height of the output video frame, in pixels (px). The value range is [240, 2160], and the value cannot exceed the height of the source video frame; values out of range are rejected in the prepare phase. The default value is the height of the source video frame. |

**Example:**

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

**Function:** Encoder and specification parameters.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop bitRate

```cangjie
public mut prop bitRate: ?EncoderInfoRange
```

**Function:** Bit rate, including the maximum and minimum values of the encoder. The unit is bit/s.

**Type:** ?[EncoderInfoRange](#class-encoderinforange)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop channels

```cangjie
public mut prop channels: ?EncoderInfoRange
```

**Function:** Number of audio collection channels, including the maximum and minimum values of the number of channels. Only audio encoders have this property.

**Type:** ?[EncoderInfoRange](#class-encoderinforange)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop encoderType

```cangjie
public mut prop encoderType: String
```

**Function:** Encoder type.

**Type:** String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop frameRate

```cangjie
public mut prop frameRate: ?EncoderInfoRange
```

**Function:** Video frame rate, including the maximum and minimum values of the frame rate. Only video encoders have this property. The unit is frames per second (FPS).

**Type:** ?[EncoderInfoRange](#class-encoderinforange)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop height

```cangjie
public mut prop height: ?EncoderInfoRange
```

**Function:** Video frame height, including the maximum and minimum values of the height. Only video encoders have this property. The unit is pixels (px).

**Type:** ?[EncoderInfoRange](#class-encoderinforange)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop mimeType

```cangjie
public mut prop mimeType: CodecMimeType
```

**Function:** MIME type name of the encoder.

**Type:** [CodecMimeType](#enum-codecmimetype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop sampleRate

```cangjie
public mut prop sampleRate: ?Array<Int32>
```

**Function:** Audio sampling rate, including an array of all available audio sampling rates. The specific values depend on the encoder type. Only audio encoders have this property. The unit is Hz.

**Type:** ?Array\<Int32>

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop width

```cangjie
public mut prop width: ?EncoderInfoRange
```

**Function:** Video frame width, including the maximum and minimum values of the width. Only video encoders have this property. The unit is pixels (px).

**Type:** ?[EncoderInfoRange](#class-encoderinforange)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

## class Location

```cangjie
public class Location {}
```

**Function:** Geographic location for video recording.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop latitude

```cangjie
public mut prop latitude: Float64
```

**Function:** Latitude of the geographic location. The value range is [-90, 90].

**Type:** Float64

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop longitude

```cangjie
public mut prop longitude: Float64
```

**Function:** Longitude of the geographic location. The value range is [-180, 180].

**Type:** Float64

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

## class PixelMapParams

```cangjie
public class PixelMapParams {
    public var width: Int32
    public var height: Int32
    public init(width!: Int32 = -1, height!: Int32 = -1)
}
```

**Function:** Format parameters of the output thumbnail when a video thumbnail is obtained.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

### var height

```cangjie
public var height: Int32
```

**Function:** Height of the output thumbnail.

**Type:** Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

### var width

```cangjie
public var width: Int32
```

**Function:** Width of the output thumbnail.

**Type:** Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

### init(Int32, Int32)

```cangjie
public init(width!: Int32 = -1, height!: Int32 = -1)
```

**Function:** Constructs the format parameters of a thumbnail.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| width | Int32 | No | -1 | **Named parameter.** Width of the output thumbnail. It must be greater than 0 and not greater than the original video width. Otherwise, the returned thumbnail is not scaled. |
| height | Int32 | No | -1 | **Named parameter.** Height of the output thumbnail. It must be greater than 0 and not greater than the original video height. Otherwise, the returned thumbnail is not scaled. |

**Example:**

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

**Function:** Playback strategy.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop mutedMediaType

```cangjie
public mut prop mutedMediaType: ?MediaType
```

**Function:** Media type to be muted. For API version 12 to 19, only MediaType.MediaTypeAud can be set.

**Type:** ?[MediaType](#enum-mediatype)

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop preferredAudioLanguage

```cangjie
public mut prop preferredAudioLanguage: ?String
```

**Function:** Preferred audio track language of the playback strategy. In DASH scenarios, applications can set this parameter as required. This parameter is not supported in non-DASH scenarios and you are advised to leave it unspecified.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop preferredBufferDuration

```cangjie
public mut prop preferredBufferDuration: ?UInt32
```

**Function:** Preferred buffer duration of the playback strategy, in seconds (s). The value range is [1, 20]. If the value is out of range, it is automatically corrected to the boundary value or the default value is used.

**Type:** ?UInt32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop preferredHdr

```cangjie
public mut prop preferredHdr: ?Bool
```

**Function:** Whether the playback strategy is HDR. true indicates yes, and false indicates no. The default value is false.

**Type:** ?Bool

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop preferredHeight

```cangjie
public mut prop preferredHeight: ?UInt32
```

**Function:** Preferred height of the playback strategy. The value must be an integer greater than 0, for example, 1920. The unit is pixels (px).

**Type:** ?UInt32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop preferredSubtitleLanguage

```cangjie
public mut prop preferredSubtitleLanguage: ?String
```

**Function:** Preferred subtitle language of the playback strategy. In DASH scenarios, applications can set this parameter as required. This parameter is not supported in non-DASH scenarios and you are advised to leave it unspecified.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop preferredWidth

```cangjie
public mut prop preferredWidth: ?UInt32
```

**Function:** Preferred width of the playback strategy. The value must be an integer greater than 0, for example, 1080. The unit is pixels (px).

**Type:** ?UInt32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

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

**Function:** Constructor of PlaybackStrategy.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| preferredWidth | ?UInt32 | No | None | **Named parameter.** Preferred width of the playback strategy. The value must be an integer greater than 0, for example, 1080. The unit is pixels (px). |
| preferredHeight | ?UInt32 | No | None | **Named parameter.** Preferred height of the playback strategy. The value must be an integer greater than 0, for example, 1920. The unit is pixels (px). |
| preferredBufferDuration | ?UInt32 | No | None | **Named parameter.** Preferred buffer duration of the playback strategy, in seconds (s). The value range is [1, 20]. If the value is out of range, it is automatically corrected to the boundary value or the default value is used. |
| preferredHdr | ?Bool | No | None | **Named parameter.** Whether the playback strategy is HDR. true indicates yes, and false indicates no. The default value is false. |
| mutedMediaType | ?[MediaType](#enum-mediatype) | No | None | **Named parameter.** Media type to be muted. For API version 12 to 19, only MediaType.MediaTypeAud can be set. |
| preferredAudioLanguage | ?String | No | None | **Named parameter.** Preferred audio track language of the playback strategy. In DASH scenarios, applications can set this parameter as required. This parameter is not supported in non-DASH scenarios and you are advised to leave it unspecified. |
| preferredSubtitleLanguage | ?String | No | None | **Named parameter.** Preferred subtitle language of the playback strategy. In DASH scenarios, applications can set this parameter as required. This parameter is not supported in non-DASH scenarios and you are advised to leave it unspecified. |

**Example:**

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

**Function:** Represents audio pool playback parameter settings.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

### prop leftVolume

```cangjie
public mut prop leftVolume: Float32
```

**Function:** Sets the left channel volume. The value range is [0.0, 1.0], and the default value is 1.0. When the volume exceeds the boundary value, it is automatically set to the boundary value.

**Type:** Float32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

### prop loop

```cangjie
public mut prop loop: Int32
```

**Function:** Sets the number of loops. When loop ≥ 0, the actual number of playback times is loop+1. When loop < 0, the audio is played in a loop. Default value: 0, which indicates that the audio is played only once. When loop is a floating-point number, only the integer part is used.

**Type:** Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

### prop priority

```cangjie
public mut prop priority: Int32
```

**Function:** Priority of audio stream playback. 0 is the lowest priority, and a larger value indicates a higher priority. The playback priority is determined by comparing values. The value must be an integer greater than or equal to 0. The default value is 0. When the priority is a negative number, it is automatically set to 0. When it is a floating-point number, only the integer part is used.

**Type:** Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

### prop rightVolume

```cangjie
public mut prop rightVolume: Float32
```

**Function:** Sets the right channel volume (currently, the left and right channels cannot be set separately, and the left channel volume is used). The value range is [0.0, 1.0], and the default value is 1.0. When the volume exceeds the boundary value, it is automatically set to the boundary value.

**Type:** Float32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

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

**Function:** Constructor of PlayParameters.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| loop | ?Int32 | No | None | **Named parameter.** Sets the number of loops. When loop ≥ 0, the actual number of playback times is loop+1. When loop < 0, the audio is played in a loop. Default value: 0, which indicates that the audio is played only once. When loop is a floating-point number, only the integer part is used. |
| rate | ?AudioRendererRate | No | None | **Named parameter.** Sets the audio playback rate. For the specific rate range, see AudioRendererRate. Default value: RenderRateNormal, corresponding to the enumerated value 0. |
| leftVolume | ?Float32 | No | None | **Named parameter.** Sets the left channel volume. The value range is [0.0, 1.0], and the default value is 1.0. When the volume exceeds the boundary value, it is automatically set to the boundary value. |
| rightVolume | ?Float32 | No | None | **Named parameter.** Sets the right channel volume (currently, the left and right channels cannot be set separately, and the left channel volume is used). The value range is [0.0, 1.0], and the default value is 1.0. When the volume exceeds the boundary value, it is automatically set to the boundary value. |
| priority | ?Int32 | No | None | **Named parameter.** Priority of audio stream playback. 0 is the lowest priority, and a larger value indicates a higher priority. The playback priority is determined by comparing values. The value must be an integer greater than or equal to 0. The default value is 0. When the priority is a negative number, it is automatically set to 0. When it is a floating-point number, only the integer part is used. |

**Example:**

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

**Function:** Represents the range of a type.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop max

```cangjie
public mut prop max: Int32
```

**Function:** Maximum value of the range.

**Type:** Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### prop min

```cangjie
public mut prop min: Int32
```

**Function:** Minimum value of the range.

**Type:** Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

## class SoundPool

```cangjie
public class SoundPool {}
```

**Function:** The audio pool provides functions such as loading, playing, volume setting, loop setting, stop playing, and resource unloading of short audio. SoundPool is applicable to scenarios that require quick response and low-latency playback, such as game sound effects, UI interaction sound effects, and notification sounds.
- This page contains only the system APIs of this module. For other public APIs, see SoundPool (Audio Pool).
- When using methods of a SoundPool instance, developers are advised to register related callbacks and proactively obtain the current state changes.
- [onLoadComplete](#func-onloadcompletecallback1argumentint32): listens for resource loading completion. Developers are advised to listen for this callback to ensure that audio is played after loading is complete.
- [onPlayFinished](#func-onplayfinishedcallback0argument): listens for playback completion.
- [onError](#func-onerrorcallback0argument): listens for error events.
- SoundPool currently does not support background playback, audio interruption setting, or other audio focus policies, and cannot skip silent frames at the beginning or end of audio. For low-latency playback with SoundPool, see [Playing Short Audio with SoundPool](../../media/media/cj-soundpool.md).
SoundPool must be used together with this module. You need to create an audio pool instance through createSoundPool first.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

### func load(String, AsyncCallback\<Int32>)

```cangjie
public func load(uri: String, callback: AsyncCallback<Int32>): Unit
```

**Function:** Loads an audio resource.
- After the resource handle (fd) or load path description (uri) is passed to the audio pool player, do not perform other read/write operations through the handle or load path description, including but not limited to passing the same resource handle or load path description to multiple audio pool players.
- Concurrent read/write of a file through the same resource handle or load path description causes contention, which will lead to playback errors.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| uri | String | Yes | - | Load path description of the audio file, generally a file descriptor starting with "fd://". |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Int32> | Yes | - | Resource ID returned by asynchronous audio resource loading. The valid value is greater than 0. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Loads an audio resource.
Obtains the resource ID through an asynchronous callback. The input URL is a file descriptor string starting with "fd://" generated from the file fd.
- After the resource handle (fd) or load path description (uri) is passed to the audio pool player, do not perform other read/write operations through the handle or load path description, including but not limited to passing the same resource handle or load path description to multiple audio pool players.
- Concurrent read/write of a file through the same resource handle or load path description causes contention, which will lead to playback errors.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| fd | Int32 | Yes | - | Resource handle, obtained through resourceManager.getRawFd. |
| offset | Int64 | Yes | - | Resource offset. It must be entered based on the preset resource information. Invalid values will cause audio and video resource parsing errors. |
| length | Int64 | Yes | - | Resource length. It must be entered based on the preset resource information. Invalid values will cause audio and video resource parsing errors. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Int32> | Yes | - | Resource ID returned by asynchronous audio resource loading. The valid value is greater than 0. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Unregisters the listener for playback error events.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Example:**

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

**Function:** Unregisters the listener for resource loading completion.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Example:**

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

**Function:** Unregisters the listener for audio pool resource playback completion.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Example:**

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

**Function:** Subscribes to SoundPool errors. This event is used only for error prompt.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | Yes | - | Callback method of the error event. When an error occurs during use of the player, the error code ID and error information are provided. |

**Example:**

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

**Function:** Listens for audio pool resource loading completion.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Int32> | Yes | - | Callback function. It returns the ID of the resource whose loading is complete. |

**Example:**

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

**Function:** Listens for audio pool resource playback completion.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [Callback0Argument](../arkinterop/cj-api-callback_invoke.md#class-callback0argument) | Yes | - | Asynchronous callback method of 'playFinished'. |

**Example:**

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

**Function:** Plays an audio resource and obtains the audio stream ID.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| soundID | Int32 | Yes | - | Resource ID, obtained through the load method. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Int32> | Yes | - | Audio stream ID returned by the callback. The valid value is greater than 0. |
| params | ?[PlayParameters](#class-playparameters) | No | None | **Named parameter.** Settings of play-related parameters. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Releases an audio pool instance.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If the audio pool release method is successfully called back, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Sets the loop mode.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| streamID | Int32 | Yes | - | Audio stream ID, obtained through the play method. |
| loop | Int32 | Yes | - | Sets the number of loops. When loop ≥ 0, the actual number of playback times is loop+1. When loop < 0, the audio is played in a loop. When loop is a floating-point number, only the integer part is used. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If the setLoop callback is successful, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Sets the priority of audio stream playback.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| streamID | Int32 | Yes | - | Audio stream ID, obtained through the play method. |
| priority | Int32 | Yes | - | Priority. 0 indicates the lowest priority. The value must be an integer greater than or equal to 0. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If the audio pool setPriority method is successfully called back, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Sets the audio stream playback volume.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| streamID | Int32 | Yes | - | Audio stream ID, obtained through the play method. |
| leftVolume | Float32 | Yes | - | Left channel volume. The value range is [0.0, 1.0]. |
| rightVolume | Float32 | Yes | - | Right channel volume. The value range is [0.0, 1.0]. Currently, the right channel setting does not take effect, and the left channel setting is used. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If the audio pool setVolume method is successfully called back, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Stops playing an audio resource.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| streamID | Int32 | Yes | - | Audio stream ID, obtained through the play method. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If the audio pool stop callback is successful, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** Unloads an audio resource.

**System Capability:** SystemCapability.Multimedia.Media.SoundPool

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| soundID | Int32 | Yes | - | Resource ID, obtained through the load method. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | - | Callback function. If the audio pool unload method is successfully called back, err is undefined; otherwise, err is an error object. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed in the table below. For details, see [Media Error Codes](./cj-errorcode-multimedia-media.md).

  | Error Code ID | Error Message |
  | :---- | :--- |
  | 5400102 | Operation not allowed. Return by callback. |
  | 5400103 | IO error. Return by callback. |
  | 5400105 | Service died. Return by callback. |

**Example:**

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

**Function:** External subtitle information. Usage scenario: Subscribe to the external subtitle event, and the callback returns the detailed external subtitle information.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop duration

```cangjie
public mut prop duration: ?Int32
```

**Function:** Duration for which the current subtitle text is displayed (in ms).

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop startTime

```cangjie
public mut prop startTime: ?Int32
```

**Function:** Start time of the current subtitle text (in ms).

**Type:** ?Int32

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### prop text

```cangjie
public mut prop text: ?String
```

**Function:** Subtitle text information.

**Type:** ?String

**Read/Write Capability:** Readable and Writable

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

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

**Function:** Enumerates the audio source types for video recording.

**Parent Types:**

- [extend AudioSourceType <: Equatable\<AudioSourceType>](#extend-audiosourcetype--equatableaudiosourcetype)
- [extend AudioSourceType <: ToString](#extend-audiosourcetype--tostring)

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### AudioSourceTypeCamcorder

```cangjie
AudioSourceTypeCamcorder
```

**Function:** Audio source for camera recording.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### AudioSourceTypeDefault

```cangjie
AudioSourceTypeDefault
```

**Function:** Default audio input source type.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### AudioSourceTypeMic

```cangjie
AudioSourceTypeMic
```

**Function:** MIC audio input source.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### AudioSourceTypeVoiceCommunication

```cangjie
AudioSourceTypeVoiceCommunication
```

**Function:** Audio source for voice calls.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### AudioSourceTypeVoiceMessage

```cangjie
AudioSourceTypeVoiceMessage
```

**Function:** Audio source for short voice messages.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### AudioSourceTypeVoiceRecognition

```cangjie
AudioSourceTypeVoiceRecognition
```

**Function:** Audio source for voice recognition.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

## enum AVImageQueryOptions

```cangjie
public enum AVImageQueryOptions
```

**Function:** Correspondence between the time point of the thumbnail to be obtained and the video frame.

When a video thumbnail is obtained, the specified time point may not be equal to the time point of the actually obtained video frame. You need to specify the time relationship between the specified time point and the actually obtained video frame.

**Parent Types:**

- [extend AVImageQueryOptions <: Equatable\<AVImageQueryOptions>](#extend-avimagequeryoptions--equatableavimagequeryoptions)
- [extend AVImageQueryOptions <: ToString](#extend-avimagequeryoptions--tostring)

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

### AvImageQueryClosest

```cangjie
AvImageQueryClosest
```

**Function:** Selects the frame closest to the specified time point. The frame is not necessarily a key frame.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

### AvImageQueryClosestSync

```cangjie
AvImageQueryClosestSync
```

**Function:** Selects the key frame closest to the specified time point.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

### AvImageQueryNextSync

```cangjie
AvImageQueryNextSync
```

**Function:** Selects the key frame at or after the specified time point.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

### AvImageQueryPreviousSync

```cangjie
AvImageQueryPreviousSync
```

**Function:** Selects the key frame at or before the specified time point.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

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

**Function:** State machine of [AVPlayer](#class-avplayer). You can proactively obtain the current state through the state property or report the current state through the [onStateChange](#func-onstatechangeonavplayerstatechangehandle) event.

**Parent Types:**

- [extend AVPlayerState <: Equatable\<AVPlayerState>](#extend-avplayerstate--equatableavplayerstate)
- [extend AVPlayerState <: ToString](#extend-avplayerstate--tostring)

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### Completed

```cangjie
Completed
```

**Function:** Playback completed state. When the media resource is played to the end and loop playback is not set (loop is false), the player enters the completed state. In this state, calling play() replays the media resource, and calling stop() enters the stopped state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### Error

```cangjie
Error
```

**Function:** Error state. When an irreversible error occurs in the playback engine, the player enters the error state. You can call reset() to reset the player or call release() to destroy and rebuild it.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### Idle

```cangjie
Idle
```

**Function:** Idle state. An AVPlayer enters the idle state immediately after being created or after the [reset()](#func-resetasynccallbackunit) method is called. When the AVPlayer is created for the first time, all properties are set to default values. After reset() is called, the url, fdSrc, or dataSrc property and the loop property are reset, and other properties set by the user are retained.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### Initialized

```cangjie
Initialized
```

**Function:** Resource initialized state. After the url or fdSrc property is set in the idle state, the AVPlayer enters the initialized state. In this state, static properties such as the window and audio can be configured.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### Paused

```cangjie
Paused
```

**Function:** Paused state. After the [pause()](#func-pauseasynccallbackunit) method is called in the playing state, the player enters the paused state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### Playing

```cangjie
Playing
```

**Function:** Playing state. After the [play()](#func-playasynccallbackunit) method is called in the prepared, paused, or completed state, the player enters the playing state.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### Prepared

```cangjie
Prepared
```

**Function:** Prepared state. After the [prepare()](#func-prepareasynccallbackunit) method is called in the initialized state, the player enters the prepared state. In this state, the playback engine resources are ready.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### Released

```cangjie
Released
```

**Function:** Destroyed state. After the [release()](#func-releaseasynccallbackunit) method is called, the player enters the released state, the playback process ends, and no further state transition can be performed.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

### Stopped

```cangjie
Stopped
```

**Function:** Stopped state. After the [stop()](#func-stopasynccallbackunit) method is called in the prepared, playing, paused, or completed state, the player enters the stopped state. In this state, the playback engine retains only properties and releases memory resources. You can call prepare() to prepare again, call reset() to reset, or call release() to destroy the player.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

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

**Function:** State machine of audio and video recording. The current state can be obtained through the state property.

**Parent Types:**

- [extend AVRecorderState <: Equatable\<AVRecorderState>](#extend-avrecorderstate--equatableavrecorderstate)
- [extend AVRecorderState <: ToString](#extend-avrecorderstate--tostring)

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### Error

```cangjie
Error
```

**Function:** Error state. When an irreversible error occurs in the AVRecorder instance, the recorder enters this state and triggers the [onError()](#func-onerrorcallback0argument) event to report the detailed error cause. You can call reset() to reset the recorder or call release() to release resources.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### Idle

```cangjie
Idle
```

**Function:** Idle state. In this state, you can call the [prepare()](#func-prepareavrecorderconfig-asynccallbackunit) method to set recording parameters and enter the prepared state. An AVRecorder enters the idle state immediately after being created or after the reset() method is called.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### Paused

```cangjie
Paused
```

**Function:** Recording paused state. In this state, you can call the [resume()](#func-resumeasynccallbackunit) method to continue recording and enter the started state, or call the stop() method to end recording and enter the stopped state.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### Prepared

```cangjie
Prepared
```

**Function:** Parameters set state. In this state, you can call the [start()](#func-startasynccallbackunit) method to start recording and enter the started state.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### Released

```cangjie
Released
```

**Function:** Recording resources released state. No operation can be performed in this state.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### Started

```cangjie
Started
```

**Function:** Recording state. In this state, you can call the [pause()](#func-pauseasynccallbackunit) method to pause recording and enter the paused state, or call the [stop()](#func-stopasynccallbackunit) method to end recording and enter the stopped state.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### Stopped

```cangjie
Stopped
```

**Function:** Recording stopped state. In this state, you can call the prepare() method to reset recording parameters and enter the prepared state.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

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

**Function:** Enumerates the buffering event types.

**Parent Types:**

- [extend BufferingInfoType <: Equatable\<BufferingInfoType>](#extend-bufferinginfotype--equatablebufferinginfotype)
- [extend BufferingInfoType <: ToString](#extend-bufferinginfotype--tostring)

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### BufferingEnd

```cangjie
BufferingEnd
```

**Function:** Buffering ends. When BufferingEnd is reported, the player resumes playback.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### BufferingPercent

```cangjie
BufferingPercent
```

**Function:** Buffering percentage. You can use this event to learn the buffering progress.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### BufferingStart

```cangjie
BufferingStart
```

**Function:** Buffering starts. When BufferingStart is reported, the player pauses playback.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### CachedDuration

```cangjie
CachedDuration
```

**Function:** Estimated playable duration of the buffered data, in milliseconds (ms). It is reported once when the amount of data in the buffer changes by more than 500 ms. You can use this event to implement a progress bar.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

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

**Function:** Enumerates the codec MIME types.

**Parent Types:**

- [extend CodecMimeType <: Equatable\<CodecMimeType>](#extend-codecmimetype--equatablecodecmimetype)
- [extend CodecMimeType <: ToString](#extend-codecmimetype--tostring)

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### AudioAac

```cangjie
AudioAac
```

**Function:** Audio/AAC type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### AudioAmrNb

```cangjie
AudioAmrNb
```

**Function:** Audio/AMR-NB type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### AudioAmrWb

```cangjie
AudioAmrWb
```

**Function:** Audio/AMR-WB type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### AudioFlac

```cangjie
AudioFlac
```

**Function:** Audio/FLAC type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### AudioG711mu

```cangjie
AudioG711mu
```

**Function:** Audio/G.711 μ-law type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### AudioMp3

```cangjie
AudioMp3
```

**Function:** Audio/MPEG type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### AudioRaw

```cangjie
AudioRaw
```

**Function:** Audio/RAW type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### AudioVorbis

```cangjie
AudioVorbis
```

**Function:** Audio/Vorbis type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### VideoAvc

```cangjie
VideoAvc
```

**Function:** Video/H.264 type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### VideoH263

```cangjie
VideoH263
```

**Function:** Video/H.263 type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### VideoHevc

```cangjie
VideoHevc
```

**Function:** Video/H.265 type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### VideoMpeg2

```cangjie
VideoMpeg2
```

**Function:** Video/MPEG-2 type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### VideoMpeg4

```cangjie
VideoMpeg4
```

**Function:** Video/MPEG-4 type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### VideoVp8

```cangjie
VideoVp8
```

**Function:** Video/VP8 type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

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

**Function:** Enumerates the container format types. The abbreviation is CFT.

**Parent Types:**

- [extend ContainerFormatType <: Equatable\<ContainerFormatType>](#extend-containerformattype--equatablecontainerformattype)
- [extend ContainerFormatType <: ToString](#extend-containerformattype--tostring)

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### CftAac

```cangjie
CftAac
```

**Function:** Audio container format, AAC. The default is the ADTS frame header format.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### CftAmr

```cangjie
CftAmr
```

**Function:** Audio container format, AMR.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### CftMp3

```cangjie
CftMp3
```

**Function:** Audio container format, MP3.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### CftMpeg4

```cangjie
CftMpeg4
```

**Function:** Video container format, MP4.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### CftMpeg4a

```cangjie
CftMpeg4a
```

**Function:** Audio container format, M4A.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### CftWav

```cangjie
CftWav
```

**Function:** Audio container format, WAV.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

## enum FileGenerationMode

```cangjie
public enum FileGenerationMode {
    | AppCreate
    | AutoCreateCameraScene
    | ...
}
```

**Function:** Enumerates the media file creation modes.

**Parent Types:**

- [extend FileGenerationMode <: Equatable\<FileGenerationMode>](#extend-filegenerationmode--equatablefilegenerationmode)
- [extend FileGenerationMode <: ToString](#extend-filegenerationmode--tostring)

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### AppCreate

```cangjie
AppCreate
```

**Function:** The application creates the media file in the sandbox.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### AutoCreateCameraScene

```cangjie
AutoCreateCameraScene
```

**Function:** The system creates the media file and ignores the URL set by the application.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

## enum HdrType

```cangjie
public enum HdrType {
    | AvHdrTypeNone
    | AvHdrTypeVivid
    | ...
}
```

**Function:** Enumerates the video HDR types.

**Parent Types:**

- [extend HdrType <: Equatable\<HdrType>](#extend-hdrtype--equatablehdrtype)
- [extend HdrType <: ToString](#extend-hdrtype--tostring)

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### AvHdrTypeNone

```cangjie
AvHdrTypeNone
```

**Function:** No HDR type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### AvHdrTypeVivid

```cangjie
AvHdrTypeVivid
```

**Function:** HDR VIVID type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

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

**Function:** Enumerates the media types.

**Parent Types:**

- [extend MediaType <: Equatable\<MediaType>](#extend-mediatype--equatablemediatype)
- [extend MediaType <: ToString](#extend-mediatype--tostring)

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### MediaTypeAttachment

```cangjie
MediaTypeAttachment
```

**Function:** Attachment information (for example, an embedded external file).

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### MediaTypeAud

```cangjie
MediaTypeAud
```

**Function:** Audio.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### MediaTypeAuxiliary

```cangjie
MediaTypeAuxiliary
```

**Function:** Auxiliary (track) information.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### MediaTypeData

```cangjie
MediaTypeData
```

**Function:** Data.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### MediaTypeSubtitle

```cangjie
MediaTypeSubtitle
```

**Function:** Subtitle.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### MediaTypeTimedMetadata

```cangjie
MediaTypeTimedMetadata
```

**Function:** Timed metadata.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### MediaTypeUnsupported

```cangjie
MediaTypeUnsupported
```

**Function:** Unsupported type.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### MediaTypeVid

```cangjie
MediaTypeVid
```

**Function:** Video.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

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

**Function:** Enumerates the playback information descriptions.

**Parent Types:**

- [extend PlaybackInfoKey <: Equatable\<PlaybackInfoKey>](#extend-playbackinfokey--equatableplaybackinfokey)
- [extend PlaybackInfoKey <: ToString](#extend-playbackinfokey--tostring)

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### AvgDownloadRate

```cangjie
AvgDownloadRate
```

**Function:** Average download rate. The corresponding key value type is number, and the unit is bit rate (bps).

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### BufferDuration

```cangjie
BufferDuration
```

**Function:** Playable duration of the cached data. The corresponding key value type is number, and the unit is seconds (s).

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### DownloadRate

```cangjie
DownloadRate
```

**Function:** Download rate within 1s. The corresponding key value type is number, and the unit is bit rate (bps).

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### IsDownloading

```cangjie
IsDownloading
```

**Function:** Download status. 1 indicates that the download is in progress, and 0 indicates that the download is not in progress (download completed). The corresponding key value type is number.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### ServerIpAddress

```cangjie
ServerIpAddress
```

**Function:** Server IP address. The corresponding key value type is string.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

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

**Function:** Enumerates the seek modes for video playback. It can be passed as a parameter to the seek method.

**Parent Types:**

- [extend SeekMode <: Equatable\<SeekMode>](#extend-seekmode--equatableseekmode)
- [extend SeekMode <: ToString](#extend-seekmode--tostring)

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### SeekClosest

```cangjie
SeekClosest
```

**Function:** Seeks to the frame closest to the specified time point. You are advised to use this enumerated value for precise seek.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### SeekContinuous

```cangjie
SeekContinuous
```

**Function:** This mode provides a seek experience with smooth and continuous picture changes. Applications can call the seek method continuously together with a progress bar control, and AVPlayer continuously updates the picture smoothly based on the seek calls. Applications can call the isSeekContinuousSupported method to learn from the return result whether the video source supports this seek mode. If this seek mode is used for a video source that does not support it, the AverrSeekContinuousUnsupported error is reported (see AVErrorCode), and the smoothness of picture updates is reduced. This seek mode does not trigger the [onSeekDone](#func-onseekdonecallback1argumentint32) event. When an application needs to exit the seek in this mode, it must call `seek(-1, [SeekMode](#enum-seekmode).SeekContinuous)` to end the seek in this mode.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### SeekNextSync

```cangjie
SeekNextSync
```

**Function:** Seeks to the next key frame after the specified time point. You are advised to use this enumerated value for fast forward.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### SeekPrevSync

```cangjie
SeekPrevSync
```

**Function:** Seeks to the previous key frame before the specified time point. You are advised to use this enumerated value for fast backward.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

## enum StateChangeReason

```cangjie
public enum StateChangeReason {
    | Background
    | User
    | ...
}
```

**Function:** Enumerates the reasons for state machine switching of a playback or recording instance. It is reported together with state.

**Parent Types:**

- [extend StateChangeReason <: Equatable\<StateChangeReason>](#extend-statechangereason--equatablestatechangereason)
- [extend StateChangeReason <: ToString](#extend-statechangereason--tostring)

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### Background

```cangjie
Background
```

**Function:** State switch caused by background system behavior. For example, if the application has not registered for the playback control center permission, it is forcibly paused or stopped by the system when it switches to the background.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### User

```cangjie
User
```

**Function:** State switch caused by user behavior. It is proactively triggered by the user or the client calling an API.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

## enum SwitchMode

```cangjie
public enum SwitchMode {
    | Closest
    | Segment
    | Smooth
    | ...
}
```

**Function:** It can be passed as a parameter to the selectTrack method. Currently, both DASH and HLS protocol video tracks support this extended parameter (see [SwitchMode](#enum-switchmode)).

**Parent Types:**

- [extend SwitchMode <: Equatable\<SwitchMode>](#extend-switchmode--equatableswitchmode)
- [extend SwitchMode <: ToString](#extend-switchmode--tostring)

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### Closest

```cangjie
Closest
```

**Function:** Playback starts from the frame closest to the current playback time point. This mode takes effect immediately. After the switch, playback may freeze for 3 to 5 seconds and then resume.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### Segment

```cangjie
Segment
```

**Function:** Playback starts from the start position of the current segment after the switch. This mode takes effect immediately, and playback may repeat.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### Smooth

```cangjie
Smooth
```

**Function:** Smooth video playback after the switch. The switch in this mode has a delay and does not take effect immediately.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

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

**Function:** Represents the value type of a key-value pair in a media description or playback information.

**Parent Types:**

- [extend ValueType <: Equatable\<ValueType>](#extend-valuetype--equatablevaluetype)
- [extend ValueType <: ToString](#extend-valuetype--tostring)

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### DOUBLE(Float64)

```cangjie
DOUBLE(Float64)
```

**Function:** The value is a double-precision floating-point number.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### INT(Int32)

```cangjie
INT(Int32)
```

**Function:** The value is a 32-bit integer.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### INT64(Int64)

```cangjie
INT64(Int64)
```

**Function:** The value is a 64-bit integer.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

### STRING(String)

```cangjie
STRING(String)
```

**Function:** The value is a string.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

## enum VideoScaleType

```cangjie
public enum VideoScaleType {
    | VideoScaleTypeFit
    | VideoScaleTypeFitCrop
    | VideoScaleTypeScaledAspect
    | ...
}
```

**Function:** Enumerates the video scale modes.

**Parent Types:**

- [extend VideoScaleType <: Equatable\<VideoScaleType>](#extend-videoscaletype--equatablevideoscaletype)
- [extend VideoScaleType <: ToString](#extend-videoscaletype--tostring)

**System Capability:** SystemCapability.Multimedia.Media.VideoPlayer

**Since:** 26.1.0

### VideoScaleTypeFit

```cangjie
VideoScaleTypeFit
```

**Function:** Default scale type. The video is stretched to the same size as the window.

**System Capability:** SystemCapability.Multimedia.Media.VideoPlayer

**Since:** 26.1.0

### VideoScaleTypeFitCrop

```cangjie
VideoScaleTypeFitCrop
```

**Function:** The video is scaled with its aspect ratio maintained until the shorter side fills the window, and the part of the longer side that exceeds the window is cropped.

**System Capability:** SystemCapability.Multimedia.Media.VideoPlayer

**Since:** 26.1.0

### VideoScaleTypeScaledAspect

```cangjie
VideoScaleTypeScaledAspect
```

**Function:** The video is scaled with its aspect ratio maintained until the longer side fills the window, the shorter side is centered, and the unfilled part is black.

**System Capability:** SystemCapability.Multimedia.Media.VideoPlayer

**Since:** 26.1.0

## enum VideoSourceType

```cangjie
public enum VideoSourceType {
    | VideoSourceTypeSurfaceEs
    | VideoSourceTypeSurfaceYuv
    | ...
}
```

**Function:** Enumerates the video source types for video recording.

**Parent Types:**

- [extend VideoSourceType <: Equatable\<VideoSourceType>](#extend-videosourcetype--equatablevideosourcetype)
- [extend VideoSourceType <: ToString](#extend-videosourcetype--tostring)

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### VideoSourceTypeSurfaceEs

```cangjie
VideoSourceTypeSurfaceEs
```

**Function:** The input surface carries ES data.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

### VideoSourceTypeSurfaceYuv

```cangjie
VideoSourceTypeSurfaceYuv
```

**Function:** The input surface carries raw data.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

## type MediaDescription

```cangjie
public type MediaDescription = HashMap<String, ValueType>
```

**Function:** Obtains media information in key-value mode.

**Type:** HashMap\<String, [ValueType](#enum-valuetype)>

**Since:** 26.1.0

## type OnAVPlayerStateChangeHandle

```cangjie
public type OnAVPlayerStateChangeHandle = Callback2Argument<AVPlayerState, StateChangeReason>
```

**Function:** Callback method of the playback state machine switching event.

**Type:** [Callback2Argument](../arkinterop/cj-api-callback_invoke.md#class-callback2argumenta-b)\<[AVPlayerState](#enum-avplayerstate), [StateChangeReason](#enum-statechangereason)>

**Since:** 26.1.0

## type OnAVRecorderStateChangeHandler

```cangjie
public type OnAVRecorderStateChangeHandler = Callback2Argument<AVRecorderState, StateChangeReason>
```

**Function:** Callback method of the recording state machine switching event.

**Type:** [Callback2Argument](../arkinterop/cj-api-callback_invoke.md#class-callback2argumenta-b)\<[AVRecorderState](#enum-avrecorderstate), [StateChangeReason](#enum-statechangereason)>

**Since:** 26.1.0

## type OnBufferingUpdateHandler

```cangjie
public type OnBufferingUpdateHandler = Callback2Argument<BufferingInfoType, Int32>
```

**Function:** Callback method of the playback buffering event.

**Type:** [Callback2Argument](../arkinterop/cj-api-callback_invoke.md#class-callback2argumenta-b)\<[BufferingInfoType](#enum-bufferinginfotype), Int32>

**Since:** 26.1.0

## type OnPlaybackRateDone

```cangjie
public type OnPlaybackRateDone = Callback1Argument<Float64>
```

**Function:** Callback method of the playback rate setting completion event.

**Type:** [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<Float64>

**Since:** 26.1.0

## type OnTrackChangeHandler

```cangjie
public type OnTrackChangeHandler = Callback2Argument<Int32, Bool>
```

**Function:** Callback method of the track change event.

**Type:** [Callback2Argument](../arkinterop/cj-api-callback_invoke.md#class-callback2argumenta-b)\<Int32, Bool>

**Since:** 26.1.0

## type OnVideoSizeChangeHandler

```cangjie
public type OnVideoSizeChangeHandler = Callback2Argument<Int32, Int32>
```

**Function:** Callback method of the video playback width and height change event.

**Type:** [Callback2Argument](../arkinterop/cj-api-callback_invoke.md#class-callback2argumenta-b)\<Int32, Int32>

**Since:** 26.1.0

## type PlaybackInfo

```cangjie
public type PlaybackInfo = HashMap<PlaybackInfoKey, ValueType>
```

**Function:** Obtains playback information in key-value mode.

**Type:** HashMap\<[PlaybackInfoKey](#enum-playbackinfokey), [ValueType](#enum-valuetype)>

**Since:** 26.1.0

## extend AudioSourceType <: Equatable\<AudioSourceType>

```cangjie
extend AudioSourceType <: Equatable<AudioSourceType>
```

**Function:** Extends the Equatable interface for type AudioSourceType to support equality comparison.

**Extended Type:**

- [AudioSourceType](#enum-audiosourcetype)

**Extended Interfaces:**

- Equatable\<[AudioSourceType](#enum-audiosourcetype)>

### func !=(AudioSourceType)

```cangjie
public operator func !=(other: AudioSourceType): Bool
```

**Function:** Compares whether two AudioSourceType instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [AudioSourceType](#enum-audiosourcetype) | Yes | - | Another AudioSourceType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two AudioSourceType instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two AudioSourceType instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [AudioSourceType](#enum-audiosourcetype) | Yes | - | Another AudioSourceType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two AudioSourceType instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type AudioSourceType to support string conversion.

**Extended Type:**

- [AudioSourceType](#enum-audiosourcetype)

**Extended Interfaces:**

- [ToString](#extend-audiosourcetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type AVImageQueryOptions to support equality comparison.

**Extended Type:**

- [AVImageQueryOptions](#enum-avimagequeryoptions)

**Extended Interfaces:**

- Equatable\<[AVImageQueryOptions](#enum-avimagequeryoptions)>

### func !=(AVImageQueryOptions)

```cangjie
public operator func !=(other: AVImageQueryOptions): Bool
```

**Function:** Compares whether two AVImageQueryOptions instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [AVImageQueryOptions](#enum-avimagequeryoptions) | Yes | - | Another AVImageQueryOptions instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two AVImageQueryOptions instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two AVImageQueryOptions instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [AVImageQueryOptions](#enum-avimagequeryoptions) | Yes | - | Another AVImageQueryOptions instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two AVImageQueryOptions instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type AVImageQueryOptions to support string conversion.

**Extended Type:**

- [AVImageQueryOptions](#enum-avimagequeryoptions)

**Extended Interfaces:**

- [ToString](#extend-avimagequeryoptions--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.AVImageGenerator

**Since:** 22

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type AVPlayerState to support equality comparison.

**Extended Type:**

- [AVPlayerState](#enum-avplayerstate)

**Extended Interfaces:**

- Equatable\<[AVPlayerState](#enum-avplayerstate)>

### func !=(AVPlayerState)

```cangjie
public operator func !=(other: AVPlayerState): Bool
```

**Function:** Compares whether two AVPlayerState instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [AVPlayerState](#enum-avplayerstate) | Yes | - | Another AVPlayerState instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two AVPlayerState instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two AVPlayerState instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [AVPlayerState](#enum-avplayerstate) | Yes | - | Another AVPlayerState instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two AVPlayerState instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type AVPlayerState to support string conversion.

**Extended Type:**

- [AVPlayerState](#enum-avplayerstate)

**Extended Interfaces:**

- [ToString](#extend-avplayerstate--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.AVPlayer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type AVRecorderState to support equality comparison.

**Extended Type:**

- [AVRecorderState](#enum-avrecorderstate)

**Extended Interfaces:**

- Equatable\<[AVRecorderState](#enum-avrecorderstate)>

### func !=(AVRecorderState)

```cangjie
public operator func !=(other: AVRecorderState): Bool
```

**Function:** Compares whether two AVRecorderState instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [AVRecorderState](#enum-avrecorderstate) | Yes | - | Another AVRecorderState instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two AVRecorderState instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two AVRecorderState instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [AVRecorderState](#enum-avrecorderstate) | Yes | - | Another AVRecorderState instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two AVRecorderState instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type AVRecorderState to support string conversion.

**Extended Type:**

- [AVRecorderState](#enum-avrecorderstate)

**Extended Interfaces:**

- [ToString](#extend-avrecorderstate--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type BufferingInfoType to support equality comparison.

**Extended Type:**

- [BufferingInfoType](#enum-bufferinginfotype)

**Extended Interfaces:**

- Equatable\<[BufferingInfoType](#enum-bufferinginfotype)>

### func !=(BufferingInfoType)

```cangjie
public operator func !=(other: BufferingInfoType): Bool
```

**Function:** Compares whether two BufferingInfoType instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [BufferingInfoType](#enum-bufferinginfotype) | Yes | - | Another BufferingInfoType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two BufferingInfoType instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two BufferingInfoType instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [BufferingInfoType](#enum-bufferinginfotype) | Yes | - | Another BufferingInfoType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two BufferingInfoType instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type BufferingInfoType to support string conversion.

**Extended Type:**

- [BufferingInfoType](#enum-bufferinginfotype)

**Extended Interfaces:**

- [ToString](#extend-bufferinginfotype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type CodecMimeType to support equality comparison.

**Extended Type:**

- [CodecMimeType](#enum-codecmimetype)

**Extended Interfaces:**

- Equatable\<[CodecMimeType](#enum-codecmimetype)>

### func !=(CodecMimeType)

```cangjie
public operator func !=(other: CodecMimeType): Bool
```

**Function:** Compares whether two CodecMimeType instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [CodecMimeType](#enum-codecmimetype) | Yes | - | Another CodecMimeType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two CodecMimeType instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two CodecMimeType instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [CodecMimeType](#enum-codecmimetype) | Yes | - | Another CodecMimeType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two CodecMimeType instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type CodecMimeType to support string conversion.

**Extended Type:**

- [CodecMimeType](#enum-codecmimetype)

**Extended Interfaces:**

- [ToString](#extend-codecmimetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type ContainerFormatType to support equality comparison.

**Extended Type:**

- [ContainerFormatType](#enum-containerformattype)

**Extended Interfaces:**

- Equatable\<[ContainerFormatType](#enum-containerformattype)>

### func !=(ContainerFormatType)

```cangjie
public operator func !=(other: ContainerFormatType): Bool
```

**Function:** Compares whether two ContainerFormatType instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [ContainerFormatType](#enum-containerformattype) | Yes | - | Another ContainerFormatType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two ContainerFormatType instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two ContainerFormatType instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [ContainerFormatType](#enum-containerformattype) | Yes | - | Another ContainerFormatType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two ContainerFormatType instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type ContainerFormatType to support string conversion.

**Extended Type:**

- [ContainerFormatType](#enum-containerformattype)

**Extended Interfaces:**

- [ToString](#extend-containerformattype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type FileGenerationMode to support equality comparison.

**Extended Type:**

- [FileGenerationMode](#enum-filegenerationmode)

**Extended Interfaces:**

- Equatable\<[FileGenerationMode](#enum-filegenerationmode)>

### func !=(FileGenerationMode)

```cangjie
public operator func !=(other: FileGenerationMode): Bool
```

**Function:** Compares whether two FileGenerationMode instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [FileGenerationMode](#enum-filegenerationmode) | Yes | - | Another FileGenerationMode instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two FileGenerationMode instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two FileGenerationMode instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [FileGenerationMode](#enum-filegenerationmode) | Yes | - | Another FileGenerationMode instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two FileGenerationMode instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type FileGenerationMode to support string conversion.

**Extended Type:**

- [FileGenerationMode](#enum-filegenerationmode)

**Extended Interfaces:**

- [ToString](#extend-filegenerationmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type HdrType to support equality comparison.

**Extended Type:**

- [HdrType](#enum-hdrtype)

**Extended Interfaces:**

- Equatable\<[HdrType](#enum-hdrtype)>

### func !=(HdrType)

```cangjie
public operator func !=(other: HdrType): Bool
```

**Function:** Compares whether two HdrType instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [HdrType](#enum-hdrtype) | Yes | - | Another HdrType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two HdrType instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two HdrType instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [HdrType](#enum-hdrtype) | Yes | - | Another HdrType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two HdrType instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type HdrType to support string conversion.

**Extended Type:**

- [HdrType](#enum-hdrtype)

**Extended Interfaces:**

- [ToString](#extend-hdrtype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type MediaType to support equality comparison.

**Extended Type:**

- [MediaType](#enum-mediatype)

**Extended Interfaces:**

- Equatable\<[MediaType](#enum-mediatype)>

### func !=(MediaType)

```cangjie
public operator func !=(other: MediaType): Bool
```

**Function:** Compares whether two MediaType instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [MediaType](#enum-mediatype) | Yes | - | Another MediaType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two MediaType instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two MediaType instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [MediaType](#enum-mediatype) | Yes | - | Another MediaType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two MediaType instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type MediaType to support string conversion.

**Extended Type:**

- [MediaType](#enum-mediatype)

**Extended Interfaces:**

- [ToString](#extend-mediatype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type PlaybackInfoKey to support equality comparison.

**Extended Type:**

- [PlaybackInfoKey](#enum-playbackinfokey)

**Extended Interfaces:**

- Equatable\<[PlaybackInfoKey](#enum-playbackinfokey)>

### func !=(PlaybackInfoKey)

```cangjie
public operator func !=(other: PlaybackInfoKey): Bool
```

**Function:** Compares whether two PlaybackInfoKey instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [PlaybackInfoKey](#enum-playbackinfokey) | Yes | - | Another PlaybackInfoKey instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two PlaybackInfoKey instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two PlaybackInfoKey instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [PlaybackInfoKey](#enum-playbackinfokey) | Yes | - | Another PlaybackInfoKey instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two PlaybackInfoKey instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type PlaybackInfoKey to support string conversion.

**Extended Type:**

- [PlaybackInfoKey](#enum-playbackinfokey)

**Extended Interfaces:**

- [ToString](#extend-playbackinfokey--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type SeekMode to support equality comparison.

**Extended Type:**

- [SeekMode](#enum-seekmode)

**Extended Interfaces:**

- Equatable\<[SeekMode](#enum-seekmode)>

### func !=(SeekMode)

```cangjie
public operator func !=(other: SeekMode): Bool
```

**Function:** Compares whether two SeekMode instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [SeekMode](#enum-seekmode) | Yes | - | Another SeekMode instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two SeekMode instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two SeekMode instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [SeekMode](#enum-seekmode) | Yes | - | Another SeekMode instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two SeekMode instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type SeekMode to support string conversion.

**Extended Type:**

- [SeekMode](#enum-seekmode)

**Extended Interfaces:**

- [ToString](#extend-seekmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type StateChangeReason to support equality comparison.

**Extended Type:**

- [StateChangeReason](#enum-statechangereason)

**Extended Interfaces:**

- Equatable\<[StateChangeReason](#enum-statechangereason)>

### func !=(StateChangeReason)

```cangjie
public operator func !=(other: StateChangeReason): Bool
```

**Function:** Compares whether two StateChangeReason instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [StateChangeReason](#enum-statechangereason) | Yes | - | Another StateChangeReason instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two StateChangeReason instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two StateChangeReason instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [StateChangeReason](#enum-statechangereason) | Yes | - | Another StateChangeReason instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two StateChangeReason instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type StateChangeReason to support string conversion.

**Extended Type:**

- [StateChangeReason](#enum-statechangereason)

**Extended Interfaces:**

- [ToString](#extend-statechangereason--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type SwitchMode to support equality comparison.

**Extended Type:**

- [SwitchMode](#enum-switchmode)

**Extended Interfaces:**

- Equatable\<[SwitchMode](#enum-switchmode)>

### func !=(SwitchMode)

```cangjie
public operator func !=(other: SwitchMode): Bool
```

**Function:** Compares whether two SwitchMode instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [SwitchMode](#enum-switchmode) | Yes | - | Another SwitchMode instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two SwitchMode instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two SwitchMode instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [SwitchMode](#enum-switchmode) | Yes | - | Another SwitchMode instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two SwitchMode instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type SwitchMode to support string conversion.

**Extended Type:**

- [SwitchMode](#enum-switchmode)

**Extended Interfaces:**

- [ToString](#extend-switchmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type ValueType to support equality comparison.

**Extended Type:**

- [ValueType](#enum-valuetype)

**Extended Interfaces:**

- Equatable\<[ValueType](#enum-valuetype)>

### func !=(ValueType)

```cangjie
public operator func !=(other: ValueType): Bool
```

**Function:** Compares whether two ValueType instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [ValueType](#enum-valuetype) | Yes | - | Another ValueType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two ValueType instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two ValueType instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [ValueType](#enum-valuetype) | Yes | - | Another ValueType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two ValueType instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type ValueType to support string conversion.

**Extended Type:**

- [ValueType](#enum-valuetype)

**Extended Interfaces:**

- [ToString](#extend-valuetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type VideoScaleType to support equality comparison.

**Extended Type:**

- [VideoScaleType](#enum-videoscaletype)

**Extended Interfaces:**

- Equatable\<[VideoScaleType](#enum-videoscaletype)>

### func !=(VideoScaleType)

```cangjie
public operator func !=(other: VideoScaleType): Bool
```

**Function:** Compares whether two VideoScaleType instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.VideoPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [VideoScaleType](#enum-videoscaletype) | Yes | - | Another VideoScaleType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two VideoScaleType instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two VideoScaleType instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.VideoPlayer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [VideoScaleType](#enum-videoscaletype) | Yes | - | Another VideoScaleType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two VideoScaleType instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type VideoScaleType to support string conversion.

**Extended Type:**

- [VideoScaleType](#enum-videoscaletype)

**Extended Interfaces:**

- [ToString](#extend-videoscaletype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.VideoPlayer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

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

**Function:** Extends the Equatable interface for type VideoSourceType to support equality comparison.

**Extended Type:**

- [VideoSourceType](#enum-videosourcetype)

**Extended Interfaces:**

- Equatable\<[VideoSourceType](#enum-videosourcetype)>

### func !=(VideoSourceType)

```cangjie
public operator func !=(other: VideoSourceType): Bool
```

**Function:** Compares whether two VideoSourceType instances are not equal.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [VideoSourceType](#enum-videosourcetype) | Yes | - | Another VideoSourceType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two VideoSourceType instances are not equal; otherwise, returns false. |

**Example:**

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

**Function:** Compares whether two VideoSourceType instances are equal.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [VideoSourceType](#enum-videosourcetype) | Yes | - | Another VideoSourceType instance. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two VideoSourceType instances are equal; otherwise, returns false. |

**Example:**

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

**Function:** Extends the ToString interface for type VideoSourceType to support string conversion.

**Extended Type:**

- [VideoSourceType](#enum-videosourcetype)

**Extended Interfaces:**

- [ToString](#extend-videosourcetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Returns the string representation of the current enumerated value.

**System Capability:** SystemCapability.Multimedia.Media.AVRecorder

**Since:** 26.1.0

**Return Value:**

| Type | Description |
|:----|:----|
| String | String representation of the current enumerated value. |

**Example:**

<!-- compile -->

```cangjie
// index.cj

import kit.MediaKit.VideoSourceType
import kit.PerformanceAnalysisKit.Hilog

let value = VideoSourceType.VideoSourceTypeSurfaceYuv
Hilog.info(0, "MediaDemo", value.toString())

```
