# ohos.multimedia.audio（音频）

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

音频管理提供基础的音频控制能力，包括音量调节、设备管理、数据采集及渲染。

本模块提供以下音频相关的常用功能：

- [AudioManager](#class-audiomanager)：音频管理器，用于获取音频路由、音量、会话和流管理等其他管理器。
- [AudioRenderer](#class-audiorenderer)：音频渲染器，用于播放PCM（Pulse Code Modulation）音频数据。
- [AudioCapturer](#class-audiocapturer)：音频采集器，用于录制PCM音频数据。

## 导入模块

```cangjie
import kit.AudioKit.*
```

## 权限列表

录音前须声明并获得 `ohos.permission.MICROPHONE`。请参见[录制音频](../../media/audio/cj-audio-recording.md)。

## 使用说明

API示例代码使用说明：

- 若示例代码首行有“// index.cj”注释，表示该示例可在仓颉模板工程的“index.cj”文件中编译运行。
- 若示例需获取[Context](../AbilityKit/cj-apis-app-ability-ui_ability.md#class-context)应用上下文，需在仓颉模板工程中的“main_ability.cj”文件中进行配置。

上述示例工程及配置模板详见[仓颉示例代码说明](../cj-development-intro.md#仓颉示例代码说明)。

## const DEFAULT_INTERRUPT_GROUP_ID

```cangjie
public const DEFAULT_INTERRUPT_GROUP_ID: Int32 = 1
```

**功能：** 音频默认中断组ID。

**类型：** Int32

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

## const DEFAULT_VOLUME_GROUP_ID

```cangjie
public const DEFAULT_VOLUME_GROUP_ID: Int32 = 1
```

**功能：** 音频默认音量组ID。

**类型：** Int32

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

## func createAudioCapturer(AudioCapturerOptions, AsyncCallback\<AudioCapturer>)

```cangjie
public func createAudioCapturer(options: AudioCapturerOptions, callback: AsyncCallback<AudioCapturer>): Unit
```

**功能：** 创建音频采集器。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| options | [AudioCapturerOptions](#class-audiocaptureroptions) | 是 | - | 配置音频采集器。 |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AudioCapturer](#class-audiocapturer)> | 是 | - | 回调函数。当创建音频采集器成功，`err` 为 `None`，`data` 为 `Some(AudioCapturer)`；失败时 `err` 为 `Some(BusinessException)`，`data` 为 `None`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

采样格式为 `AudioSampleFormat.SampleFormatInvalid` 时，接口在调度回调前同步抛出 `6800101`。录音配置无效、权限校验失败或系统错误导致底层创建失败时，通过回调的 `err` 返回 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.AudioKit.AudioCapturerOptions
import kit.AudioKit.createAudioCapturer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(options: AudioCapturerOptions, callback: AsyncCallback<AudioCapturer>) {
    try {
        createAudioCapturer(options, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## func createAudioRenderer(AudioRendererOptions, AsyncCallback\<AudioRenderer>)

```cangjie
public func createAudioRenderer(options: AudioRendererOptions, callback: AsyncCallback<AudioRenderer>): Unit
```

**功能：** 创建音频渲染器。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| options | [AudioRendererOptions](#class-audiorendereroptions) | 是 | - | 配置渲染器。 |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AudioRenderer](#class-audiorenderer)> | 是 | - | 回调函数。当创建音频渲染器成功，`err` 为 `None`，`data` 为 `Some(AudioRenderer)`；失败时 `err` 为 `Some(BusinessException)`，`data` 为 `None`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

采样格式为 `AudioSampleFormat.SampleFormatInvalid` 时，接口在调度回调前同步抛出 `6800101`。底层创建音频渲染器失败时，通过回调的 `err` 返回 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.AudioKit.AudioRendererOptions
import kit.AudioKit.createAudioRenderer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(options: AudioRendererOptions, callback: AsyncCallback<AudioRenderer>) {
    try {
        createAudioRenderer(options, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## func getAudioManager()

```cangjie
public func getAudioManager(): ?AudioManager
```

**功能：** 获取音频管理器。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioManager](#class-audiomanager) | 音频管理器对象。 获取失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.getAudioManager
import kit.PerformanceAnalysisKit.Hilog

func example() {
    let result = getAudioManager()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

## class AudioCapturer

```cangjie
public class AudioCapturer {}
```

**功能：** 音频采集相关接口。

调用AudioCapturer接口前，需先通过[createAudioCapturer](#func-createaudiocaptureraudiocaptureroptions-asynccallbackaudiocapturer)获取AudioCapturer实例。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

### prop state

```cangjie
public prop state: AudioState
```

**功能：** 音频采集器状态。

调用 `release()` 并收到成功回调后，读取原对象的此属性返回 `StateReleased`。

**类型：** [AudioState](#enum-audiostate)

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

### func getAudioStreamIdSync()

```cangjie
public func getAudioStreamIdSync(): ?UInt32
```

**功能：** 获取音频流id。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?UInt32 | 返回音频流id。 查询失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer) {
    let result = obj.getAudioStreamIdSync()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getAudioTimestampInfoSync()

```cangjie
public func getAudioTimestampInfoSync(): ?AudioTimestampInfo
```

**功能：** 获取音频流时间戳和当前数据帧位置信息。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioTimestampInfo](#class-audiotimestampinfo) | 查询成功时返回包含当前帧位置和纳秒时间戳的 `Some`，查询失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer) {
    if (let Some(info) <- obj.getAudioTimestampInfoSync()) {
        Hilog.info(0, "AppLogCj", "framePos: ${info.framePos}, timestamp: ${info.timestamp}")
    } else {
        Hilog.error(0, "AppLogCj", "未获取到音频时间戳")
    }
}
```

### func getBufferSizeSync()

```cangjie
public func getBufferSizeSync(): ?UInt32
```

**功能：** 获取采集器合理的最小缓冲区大小。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?UInt32 | 返回缓冲区大小，单位为字节。 查询失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer) {
    let result = obj.getBufferSizeSync()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getCapturerInfoSync()

```cangjie
public func getCapturerInfoSync(): ?AudioCapturerInfo
```

**功能：** 获取音频采集器信息。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioCapturerInfo](#class-audiocapturerinfo) | 返回音频采集器信息。 查询失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer) {
    let result = obj.getCapturerInfoSync()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getCurrentAudioCapturerChangeInfo()

```cangjie
public func getCurrentAudioCapturerChangeInfo(): ?AudioCapturerChangeInfo
```

**功能：** 获取录音流配置。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioCapturerChangeInfo](#class-audiocapturerchangeinfo) | 同步接口，返回描述音频采集器更改信息。 查询失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer) {
    let result = obj.getCurrentAudioCapturerChangeInfo()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getCurrentInputDevices()

```cangjie
public func getCurrentInputDevices(): ?AudioDeviceDescriptors
```

**功能：** 获取录音流输入设备信息。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioDeviceDescriptors](#type-audiodevicedescriptors) | 同步接口，返回设备属性数组类型数据。 查询失败时返回 `None`，查询成功但结果为空时返回 `Some([])`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer) {
    let result = obj.getCurrentInputDevices()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getOverflowCountSync()

```cangjie
public func getOverflowCountSync(): UInt32
```

**功能：** 获取当前录制音频流的过载音频帧数量。同步返回数据。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| UInt32 | 返回音频流的过载音频帧数量。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer) {
    try {
        let result = obj.getOverflowCountSync()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getStreamInfoSync()

```cangjie
public func getStreamInfoSync(): ?AudioStreamInfo
```

**功能：** 获取音频采集器流信息。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioStreamInfo](#class-audiostreaminfo) | 返回音频流信息。 查询失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer) {
    let result = obj.getStreamInfoSync()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func offAudioCapturerChange(?Callback1Argument\<AudioCapturerChangeInfo>)

```cangjie
public func offAudioCapturerChange(callback!: ?Callback1Argument<AudioCapturerChangeInfo> = None): Unit
```

**功能：** 取消监听录音流配置变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioCapturerChangeInfo](#class-audiocapturerchangeinfo)> | 否 | None | **命名参数。** 回调函数，返回取消监听的录音流配置或状态变化。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer

func example(obj: AudioCapturer) {
    obj.offAudioCapturerChange()
}
```

### func offAudioInterrupt(?Callback1Argument\<InterruptEvent>)

```cangjie
public func offAudioInterrupt(callback!: ?Callback1Argument<InterruptEvent> = None): Unit
```

**功能：** 取消监听音频中断事件。

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[InterruptEvent](#class-interruptevent)> | 否 | None | **命名参数。** 回调函数，返回中断事件信息。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer

func example(obj: AudioCapturer) {
    obj.offAudioInterrupt()
}
```

### func offInputDeviceChange(?Callback1Argument\<AudioDeviceDescriptors>)

```cangjie
public func offInputDeviceChange(callback!: ?Callback1Argument<AudioDeviceDescriptors> = None): Unit
```

**功能：** 取消监听音频输入设备更改事件。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | 否 | None | **命名参数。** 回调函数，返回音频输入设备信息。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer

func example(obj: AudioCapturer) {
    obj.offInputDeviceChange()
}
```

### func offMarkReach(?Callback1Argument\<Int64>)

```cangjie
public func offMarkReach(callback!: ?Callback1Argument<Int64> = None): Unit
```

**功能：** 取消监听标记到达事件。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | 否 | None | **命名参数。** 回调函数，返回frame参数的值。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer) {
    try {
        obj.offMarkReach()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func offPeriodReach(?Callback1Argument\<Int64>)

```cangjie
public func offPeriodReach(callback!: ?Callback1Argument<Int64> = None): Unit
```

**功能：** 取消监听周期帧事件。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | 否 | None | **命名参数。** 回调函数，返回frame参数的值。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer) {
    try {
        obj.offPeriodReach()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func offReadData(?Callback1Argument\<ArrayBuffer>)

```cangjie
public func offReadData(callback!: ?Callback1Argument<ArrayBuffer> = None): Unit
```

**功能：** 取消监听音频数据读取回调事件。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[ArrayBuffer](../arkinterop/cj-api-array_buffer.md#class-arraybuffer)> | 否 | None | **命名参数。** 回调函数，返回读到的数据缓冲区。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer

func example(obj: AudioCapturer) {
    obj.offReadData()
}
```

### func offStateChange(?Callback1Argument\<AudioState>)

```cangjie
public func offStateChange(callback!: ?Callback1Argument<AudioState> = None): Unit
```

**功能：** 取消监听状态变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioState](#enum-audiostate)> | 否 | None | **命名参数。** 回调函数，返回当前音频的状态。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer

func example(obj: AudioCapturer) {
    obj.offStateChange()
}
```

### func onAudioCapturerChange(Callback1Argument\<AudioCapturerChangeInfo>)

```cangjie
public func onAudioCapturerChange(callback: Callback1Argument<AudioCapturerChangeInfo>): Unit
```

**功能：** 监听录音流配置变化事件（当音频录制流状态变化、设备变化时触发）。订阅内部是异步实现，是非精确回调，在录音流配置变化的同时注册回调，收到的返回结果存在变化可能性。

音频服务登记监听失败时会记录日志，此次监听不生效。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioCapturerChangeInfo](#class-audiocapturerchangeinfo)> | 是 | - | 回调函数，录音流配置或状态变化时返回监听的录音流当前配置和状态信息。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.AudioKit.AudioCapturerChangeInfo
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer, callback: Callback1Argument<AudioCapturerChangeInfo>) {
    try {
        obj.onAudioCapturerChange(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onAudioInterrupt(Callback1Argument\<InterruptEvent>)

```cangjie
public func onAudioInterrupt(callback: Callback1Argument<InterruptEvent>): Unit
```

**功能：** 监听音频中断事件（当音频焦点发生变化时触发）。

AudioCapturer对象在start事件时获取焦点，在pause、stop等事件时释放焦点，无需开发者主动申请。

调用此方法后，如果AudioCapturer对象获取焦点失败或发生中断事件（如被其他音频打断等），会收到[InterruptEvent](#class-interruptevent)。建议应用根据InterruptEvent的信息进行进一步处理。

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[InterruptEvent](#class-interruptevent)> | 是 | - | 回调函数，返回中断事件信息。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.AudioKit.InterruptEvent
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer, callback: Callback1Argument<InterruptEvent>) {
    try {
        obj.onAudioInterrupt(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onInputDeviceChange(Callback1Argument\<AudioDeviceDescriptors>)

```cangjie
public func onInputDeviceChange(callback: Callback1Argument<AudioDeviceDescriptors>): Unit
```

**功能：** 监听音频输入设备变化事件（当音频输入设备发生变化时触发）。

音频服务登记监听失败时会记录日志，此次监听不生效。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | 是 | - | 回调函数，返回变化后的音频输入设备信息。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.AudioKit.AudioDeviceDescriptors
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer, callback: Callback1Argument<AudioDeviceDescriptors>) {
    try {
        obj.onInputDeviceChange(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onMarkReach(Int64, Callback1Argument\<Int64>)

```cangjie
public func onMarkReach(frame: Int64, callback: Callback1Argument<Int64>): Unit
```

**功能：** 录音帧数达到指定位置时通知一次。再次注册会替换原回调和帧位置。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| frame | Int64 | 是 | - | 触发事件的帧数。该值必须大于0。 |
| callback | [Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | 是 | - | 回调函数，返回frame参数的值。 |

**异常：**

以下业务异常在注册时同步抛出。

| 错误码ID | 错误信息 |
| :--- | :--- |
| 6800101 | Parameter verification failed. |
| 6800301 | System error. |

帧值小于或等于 0 时抛出 `6800101`。原生回调注册失败时抛出 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer, frame: Int64, callback: Callback1Argument<Int64>) {
    try {
        obj.onMarkReach(frame, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onPeriodReach(Int64, Callback1Argument\<Int64>)

```cangjie
public func onPeriodReach(frame: Int64, callback: Callback1Argument<Int64>): Unit
```

**功能：** 监听周期帧事件。每录制 `frame` 帧触发一次回调。注册其他回调前需要先取消已有监听。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| frame | Int64 | 是 | - | 触发事件的帧数。该值必须大于0。 |
| callback | [Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | 是 | - | 回调函数，返回frame参数的值。 |

**异常：**

以下业务异常在注册时同步抛出。

| 错误码ID | 错误信息 |
| :--- | :--- |
| 6800101 | Parameter verification failed. |
| 6800103 | Unsupported state. |
| 6800301 | System error. |

帧值小于或等于 0 时抛出 `6800101`。已有周期帧监听时抛出 `6800103`。原生回调注册失败时抛出 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer, frame: Int64, callback: Callback1Argument<Int64>) {
    try {
        obj.onPeriodReach(frame, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onReadData(Callback1Argument\<ArrayBuffer>)

```cangjie
public func onReadData(callback: Callback1Argument<ArrayBuffer>): Unit
```

**功能：** 监听音频数据读取回调事件（当需要读取音频流数据时触发）。

回调函数仅用来读取音频数据，请勿在回调函数中调用AudioCapturer相关接口。
**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[ArrayBuffer](../arkinterop/cj-api-array_buffer.md#class-arraybuffer)> | 是 | - | 回调函数，返回读到的数据缓冲区。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用，或切换到回调采集模式、设置读数据回调失败时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.CangjieKit.ArrayBuffer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer, callback: Callback1Argument<ArrayBuffer>) {
    try {
        obj.onReadData(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onStateChange(Callback1Argument\<AudioState>)

```cangjie
public func onStateChange(callback: Callback1Argument<AudioState>): Unit
```

**功能：** 监听状态变化事件（当AudioCapturer状态发生变化时触发）。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioState](#enum-audiostate)> | 是 | - | 回调函数，返回当前音频的状态。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.AudioKit.AudioState
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer, callback: Callback1Argument<AudioState>) {
    try {
        obj.onStateChange(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func release(AsyncCallback\<Unit>)

```cangjie
public func release(callback: AsyncCallback<Unit>): Unit
```

**功能：** 释放音频采集器。

> **说明：**
>
> - 释放后如需继续录音，请重新创建音频采集器。
> - 建议在停止录音后调用该方法。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数。当释放音频采集器成功，`err` 为 `None`；失败时 `err` 为 `Some(BusinessException)`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

释放音频采集器失败时，通过回调的 `err` 返回此错误。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer, callback: AsyncCallback<Unit>) {
    try {
        obj.release(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func start(AsyncCallback\<Unit>)

```cangjie
public func start(callback: AsyncCallback<Unit>): Unit
```

**功能：** 启动音频采集器，开始获取音频数据。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数。当启动音频采集器成功，`err` 为 `None`；失败时 `err` 为 `Some(BusinessException)`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

此错误通过回调的 `err` 返回。可能原因包括状态检查失败、音频焦点申请失败或音频系统处理异常。具体原因请查阅系统日志。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer, callback: AsyncCallback<Unit>) {
    try {
        obj.start(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func stop(AsyncCallback\<Unit>)

```cangjie
public func stop(callback: AsyncCallback<Unit>): Unit
```

**功能：** 停止音频采集器，停止输入音频流。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数。当停止音频采集成功，`err` 为 `None`；失败时 `err` 为 `Some(BusinessException)`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

停止音频采集器失败时，通过回调的 `err` 返回此错误。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer, callback: AsyncCallback<Unit>) {
    try {
        obj.stop(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioCapturerChangeInfo

```cangjie
public class AudioCapturerChangeInfo {}
```

**功能：** 描述音频采集器更改信息。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

### prop capturerInfo

```cangjie
public prop capturerInfo: AudioCapturerInfo
```

**功能：** 音频采集器信息。

**类型：** [AudioCapturerInfo](#class-audiocapturerinfo)

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

### prop deviceDescriptors

```cangjie
public prop deviceDescriptors: AudioDeviceDescriptors
```

**功能：** 音频设备信息。

**类型：** [AudioDeviceDescriptors](#type-audiodevicedescriptors)

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

### prop muted

```cangjie
public prop muted: ?Bool
```

**功能：** 音频采集器是否处于静音状态。true表示静音，false表示非静音。

**类型：** ?Bool

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

### prop streamId

```cangjie
public prop streamId: Int32
```

**功能：** 音频流唯一ID。

**类型：** Int32

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

## class AudioCapturerInfo

```cangjie
public class AudioCapturerInfo {
    public init(source: SourceType, capturerFlags: Int32)
}
```

**功能：** 描述音频采集器信息。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop capturerFlags

```cangjie
public mut prop capturerFlags: Int32
```

**功能：** 录制流行为标志。 设置为0即可。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop source

```cangjie
public mut prop source: SourceType
```

**功能：** 音源类型。

**类型：** [SourceType](#enum-sourcetype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### init(SourceType, Int32)

```cangjie
public init(source: SourceType, capturerFlags: Int32)
```

**功能：** AudioCapturerInfo的构造函数。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| source | [SourceType](#enum-sourcetype) | 是 | - | 音源类型。 |
| capturerFlags | Int32 | 是 | - | 录制流行为标志。 设置为0即可。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturerInfo
import kit.AudioKit.SourceType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(source: SourceType, capturerFlags: Int32) {
    try {
        let instance = AudioCapturerInfo(source, capturerFlags)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioCapturerOptions

```cangjie
public class AudioCapturerOptions {
    public init(capturerInfo: AudioCapturerInfo, streamInfo: AudioStreamInfo)
}
```

**功能：** 音频采集器选项信息。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

### prop capturerInfo

```cangjie
public mut prop capturerInfo: AudioCapturerInfo
```

**功能：** 音频采集器信息。

**类型：** [AudioCapturerInfo](#class-audiocapturerinfo)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

### prop streamInfo

```cangjie
public mut prop streamInfo: AudioStreamInfo
```

**功能：** 音频流信息。

**类型：** [AudioStreamInfo](#class-audiostreaminfo)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

### init(AudioCapturerInfo, AudioStreamInfo)

```cangjie
public init(capturerInfo: AudioCapturerInfo, streamInfo: AudioStreamInfo)
```

**功能：** AudioCapturerOptions的构造函数。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| capturerInfo | [AudioCapturerInfo](#class-audiocapturerinfo) | 是 | - | 音频采集器信息。 |
| streamInfo | [AudioStreamInfo](#class-audiostreaminfo) | 是 | - | 音频流信息。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturerInfo
import kit.AudioKit.AudioCapturerOptions
import kit.AudioKit.AudioStreamInfo
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(capturerInfo: AudioCapturerInfo, streamInfo: AudioStreamInfo) {
    try {
        let instance = AudioCapturerOptions(capturerInfo, streamInfo)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioDeviceDescriptor

```cangjie
public class AudioDeviceDescriptor {}
```

**功能：** 描述音频设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop address

```cangjie
public prop address: String
```

**功能：** 设备静态MAC地址。 如果是蓝牙设备，需要申请权限ohos.permission.USE_BLUETOOTH。

**类型：** String

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop channelCounts

```cangjie
public prop channelCounts: Array<Int32>
```

**功能：** 支持的通道数。

**类型：** Array\<Int32>

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop channelMasks

```cangjie
public prop channelMasks: Array<Int32>
```

**功能：** 支持的通道掩码。

**类型：** Array\<Int32>

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop deviceRole

```cangjie
public prop deviceRole: DeviceRole
```

**功能：** 设备角色。

**类型：** [DeviceRole](#enum-devicerole)

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop deviceType

```cangjie
public prop deviceType: DeviceType
```

**功能：** 设备类型。

**类型：** [DeviceType](#enum-devicetype)

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop displayName

```cangjie
public prop displayName: String
```

**功能：** 设备显示名。

**类型：** String

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop encodingTypes

```cangjie
public prop encodingTypes: ?Array<AudioEncodingType>
```

**功能：** 支持的编码类型。

**类型：** ?Array\<[AudioEncodingType](#enum-audioencodingtype)>

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop id

```cangjie
public prop id: Int32
```

**功能：** 唯一的设备ID。

**类型：** Int32

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop name

```cangjie
public prop name: String
```

**功能：** 设备名称。 如果是蓝牙设备，需要申请权限ohos.permission.USE_BLUETOOTH。

**类型：** String

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop sampleRates

```cangjie
public prop sampleRates: Array<Int32>
```

**功能：** 支持的采样率。

**类型：** Array\<Int32>

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

## class AudioManager

```cangjie
public class AudioManager {}
```

**功能：** AudioManager是音频系统的核心管理模块。本模块提供音频系统管理能力，包括音频场景模式获取、音量控制、音频流管理、设备路由、会话管理、空间音频管理、录音管理等。开发者可通过AudioManager获取各个子管理器的实例以完成具体的音频管理任务。

调用AudioManager接口前，需先通过[getAudioManager](#func-getaudiomanager)获取AudioManager实例。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### func getAudioSceneSync()

```cangjie
public func getAudioSceneSync(): AudioScene
```

**功能：** 获取音频场景模式。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| [AudioScene](#enum-audioscene) | 音频场景模式。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioManager
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioManager) {
    try {
        let result = obj.getAudioSceneSync()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getRoutingManager()

```cangjie
public func getRoutingManager(): ?AudioRoutingManager
```

**功能：** 获取音频路由管理器。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioRoutingManager](#class-audioroutingmanager) | 返回AudioRoutingManager实例。 获取失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioManager
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioManager) {
    let result = obj.getRoutingManager()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getSessionManager()

```cangjie
public func getSessionManager(): ?AudioSessionManager
```

**功能：** 获取音频会话管理器。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioSessionManager](#class-audiosessionmanager) | 返回AudioSessionManager实例。 获取失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioManager
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioManager) {
    let result = obj.getSessionManager()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getStreamManager()

```cangjie
public func getStreamManager(): ?AudioStreamManager
```

**功能：** 获取音频流管理器。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioStreamManager](#class-audiostreammanager) | 返回AudioStreamManager实例。 获取失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioManager
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioManager) {
    let result = obj.getStreamManager()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getVolumeManager()

```cangjie
public func getVolumeManager(): ?AudioVolumeManager
```

**功能：** 获取音频音量管理器。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioVolumeManager](#class-audiovolumemanager) | 返回AudioVolumeManager实例。 获取失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioManager
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioManager) {
    let result = obj.getVolumeManager()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func offAudioSceneChange(?Callback1Argument\<AudioScene>)

```cangjie
public func offAudioSceneChange(callback!: ?Callback1Argument<AudioScene> = None): Unit
```

**功能：** 取消监听音频场景变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioScene](#enum-audioscene)> | 否 | None | **命名参数。** 回调函数。传入回调函数时，仅取消该回调对应的监听事件，需与`onAudioSceneChange`绑定同一回调函数；不传参数时，取消此事件类型下所有已订阅的监听事件。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioManager
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioManager) {
    try {
        obj.offAudioSceneChange()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onAudioSceneChange(Callback1Argument\<AudioScene>)

```cangjie
public func onAudioSceneChange(callback: Callback1Argument<AudioScene>): Unit
```

**功能：** 监听音频场景变化事件。

登记失败时，系统会记录日志。可再次调用此接口重试。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioScene](#enum-audioscene)> | 是 | - | 回调函数，返回当前音频场景模式。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioManager
import kit.AudioKit.AudioScene
import kit.CangjieKit.Callback1Argument

func example(obj: AudioManager, callback: Callback1Argument<AudioScene>) {
    obj.onAudioSceneChange(callback)
}
```

## class AudioRenderer

```cangjie
public class AudioRenderer {}
```

**功能：** 音频渲染相关接口。

调用AudioRenderer接口前，需先通过[createAudioRenderer](#func-createaudiorendereraudiorendereroptions-asynccallbackaudiorenderer)获取AudioRenderer实例。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### prop state

```cangjie
public prop state: AudioState
```

**功能：** 音频渲染器的状态。

调用 `release()` 并收到成功回调后，读取原对象的此属性返回 `StateReleased`。

**类型：** [AudioState](#enum-audiostate)

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### func drain(AsyncCallback\<Unit>)

```cangjie
public func drain(callback: AsyncCallback<Unit>): Unit
```

**功能：** 等待播放缓冲区中的音频数据播放完毕，再通过回调返回结果。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数。当播放缓冲区排空成功，`err` 为 `None`；失败时 `err` 为 `Some(BusinessException)`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

排空播放缓冲区失败时，通过回调的 `err` 返回此错误。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: AsyncCallback<Unit>) {
    try {
        obj.drain(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func flush(AsyncCallback\<Unit>)

```cangjie
public func flush(callback: AsyncCallback<Unit>): Unit
```

**功能：** 清空缓冲区（[AudioState](#enum-audiostate)为StateRunning、StatePaused、StateStopped状态下可用）。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数，返回操作结果。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800103 | Unsupported state. |
  | 6800301 | System error. |

当前状态不允许刷新时，回调的 `err` 返回 `6800103`。音频渲染器不可用时，返回 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: AsyncCallback<Unit>) {
    try {
        obj.flush(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getAudioEffectMode(AsyncCallback\<AudioEffectMode>)

```cangjie
public func getAudioEffectMode(callback: AsyncCallback<AudioEffectMode>): Unit
```

**功能：** 获取当前音效模式。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AudioEffectMode](#enum-audioeffectmode)> | 是 | - | 回调函数。当获取当前音效模式成功，`err` 为 `None`，`data` 为 `Some(AudioEffectMode)`；失败时 `err` 为 `Some(BusinessException)`，`data` 为 `None`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

音频渲染器不可用时，通过回调的 `err` 返回此错误。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioEffectMode
import kit.AudioKit.AudioRenderer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: AsyncCallback<AudioEffectMode>) {
    try {
        obj.getAudioEffectMode(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getAudioStreamIdSync()

```cangjie
public func getAudioStreamIdSync(): ?UInt32
```

**功能：** 获取音频流id。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?UInt32 | 返回音频流id。 查询失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    let result = obj.getAudioStreamIdSync()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getAudioTimestampInfoSync()

```cangjie
public func getAudioTimestampInfoSync(): ?AudioTimestampInfo
```

**功能：** 获取音频流时间戳和当前数据帧位置信息。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioTimestampInfo](#class-audiotimestampinfo) | 查询成功时返回包含当前帧位置和纳秒时间戳的 `Some`，查询失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    if (let Some(info) <- obj.getAudioTimestampInfoSync()) {
        Hilog.info(0, "AppLogCj", "framePos: ${info.framePos}, timestamp: ${info.timestamp}")
    } else {
        Hilog.error(0, "AppLogCj", "未获取到音频时间戳")
    }
}
```

### func getBufferSizeSync()

```cangjie
public func getBufferSizeSync(): ?UInt32
```

**功能：** 获取音频渲染器的最小缓冲区大小。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?UInt32 | 返回缓冲区大小，单位为字节。 查询失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    let result = obj.getBufferSizeSync()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getCurrentOutputDevicesSync()

```cangjie
public func getCurrentOutputDevicesSync(): ?AudioDeviceDescriptors
```

**功能：** 获取音频流输出设备信息。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioDeviceDescriptors](#type-audiodevicedescriptors) | 返回音频流的输出设备信息。 查询失败时返回 `None`，查询成功但结果为空时返回 `Some([])`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    let result = obj.getCurrentOutputDevicesSync()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getMaxStreamVolumeSync()

```cangjie
public func getMaxStreamVolumeSync(): Float64
```

**功能：** 获取音频流的最大音量。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Float64 | 返回音频流最大音量，音量范围为[0.0, 1.0]。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    try {
        let result = obj.getMaxStreamVolumeSync()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getMinStreamVolumeSync()

```cangjie
public func getMinStreamVolumeSync(): Float64
```

**功能：** 获取音频流的最小音量。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Float64 | 返回音频流最小音量，音量范围为[0.0, 1.0]。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    try {
        let result = obj.getMinStreamVolumeSync()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getRendererInfoSync()

```cangjie
public func getRendererInfoSync(): ?AudioRendererInfo
```

**功能：** 获取当前创建的音频渲染器信息。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioRendererInfo](#class-audiorendererinfo) | 返回音频渲染器信息。 查询失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    let result = obj.getRendererInfoSync()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getSilentModeAndMixWithOthers()

```cangjie
public func getSilentModeAndMixWithOthers(): Bool
```

**功能：** 获取静音并发播放模式。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Bool | 静音并发播放模式状态。返回true表示打开，返回false表示关闭。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    try {
        let result = obj.getSilentModeAndMixWithOthers()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getSpeed()

```cangjie
public func getSpeed(): Float64
```

**功能：** 获取播放倍速。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Float64 | 返回当前播放倍速。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    try {
        let result = obj.getSpeed()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getStreamInfoSync()

```cangjie
public func getStreamInfoSync(): ?AudioStreamInfo
```

**功能：** 获取音频流信息。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioStreamInfo](#class-audiostreaminfo) | 返回音频流信息。 查询失败时返回 `None`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    let result = obj.getStreamInfoSync()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getUnderflowCountSync()

```cangjie
public func getUnderflowCountSync(): UInt32
```

**功能：** 获取当前播放音频流的欠载音频帧数量，同步返回数据。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| UInt32 | 返回音频流的欠载音频帧数量。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    try {
        let result = obj.getUnderflowCountSync()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getVolume()

```cangjie
public func getVolume(): Float64
```

**功能：** 获取音频流的音量。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Float64 | 返回音量大小，音量值范围为[0.0, 1.0]。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    try {
        let result = obj.getVolume()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func offAudioInterrupt(?Callback1Argument\<InterruptEvent>)

```cangjie
public func offAudioInterrupt(callback!: ?Callback1Argument<InterruptEvent> = None): Unit
```

**功能：** 取消监听音频中断事件。

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[InterruptEvent](#class-interruptevent)> | 否 | None | **命名参数。** 回调函数，返回中断事件信息。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer

func example(obj: AudioRenderer) {
    obj.offAudioInterrupt()
}
```

### func offMarkReach(?Callback1Argument\<Int64>)

```cangjie
public func offMarkReach(callback!: ?Callback1Argument<Int64> = None): Unit
```

**功能：** 取消监听标记到达事件。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | 否 | None | **命名参数。** 回调函数，返回frame参数的值。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    try {
        obj.offMarkReach()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func offOutputDeviceChange(?Callback1Argument\<AudioDeviceDescriptors>)

```cangjie
public func offOutputDeviceChange(callback!: ?Callback1Argument<AudioDeviceDescriptors> = None): Unit
```

**功能：** 取消监听音频输出设备变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | 否 | None | **命名参数。** 回调函数，返回当前音频流的输出设备描述信息。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer

func example(obj: AudioRenderer) {
    obj.offOutputDeviceChange()
}
```

### func offOutputDeviceChangeWithInfo(?Callback1Argument\<AudioStreamDeviceChangeInfo>)

```cangjie
public func offOutputDeviceChangeWithInfo(callback!: ?Callback1Argument<AudioStreamDeviceChangeInfo> = None): Unit
```

**功能：** 取消监听音频流输出设备变化及原因事件。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioStreamDeviceChangeInfo](#class-audiostreamdevicechangeinfo)> | 否 | None | **命名参数。** 回调函数，返回当前音频流的输出设备描述信息及变化原因。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer

func example(obj: AudioRenderer) {
    obj.offOutputDeviceChangeWithInfo()
}
```

### func offPeriodReach(?Callback1Argument\<Int64>)

```cangjie
public func offPeriodReach(callback!: ?Callback1Argument<Int64> = None): Unit
```

**功能：** 取消监听周期帧事件。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | 否 | None | **命名参数。** 回调函数，返回frame参数的值。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    try {
        obj.offPeriodReach()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func offStateChange(?Callback1Argument\<AudioState>)

```cangjie
public func offStateChange(callback!: ?Callback1Argument<AudioState> = None): Unit
```

**功能：** 取消监听状态变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioState](#enum-audiostate)> | 否 | None | **命名参数。** 回调函数，返回当前音频的状态。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer

func example(obj: AudioRenderer) {
    obj.offStateChange()
}
```

### func offWriteData(?AudioRendererWriteDataCallback)

```cangjie
public func offWriteData(callback!: ?AudioRendererWriteDataCallback = None): Unit
```

**功能：** 取消监听音频数据写入回调事件。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[AudioRendererWriteDataCallback](#type-audiorendererwritedatacallback) | 否 | None | **命名参数。** 回调函数，入参代表应用接收待写入的数据缓冲区。 返回值类型为[AudioDataCallbackResult](#enum-audiodatacallbackresult)。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer

func example(obj: AudioRenderer) {
    obj.offWriteData()
}
```

### func onAudioInterrupt(Callback1Argument\<InterruptEvent>)

```cangjie
public func onAudioInterrupt(callback: Callback1Argument<InterruptEvent>): Unit
```

**功能：** 监听音频中断事件（当音频焦点发生变化时触发）。

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[InterruptEvent](#class-interruptevent)> | 是 | - | 回调函数，返回中断事件信息。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.AudioKit.InterruptEvent
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: Callback1Argument<InterruptEvent>) {
    try {
        obj.onAudioInterrupt(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onMarkReach(Int64, Callback1Argument\<Int64>)

```cangjie
public func onMarkReach(frame: Int64, callback: Callback1Argument<Int64>): Unit
```

**功能：** 播放帧数达到指定位置时通知一次。再次注册会替换原回调和帧位置。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| frame | Int64 | 是 | - | 触发事件的帧数。该值必须大于0。 |
| callback | [Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | 是 | - | 回调函数，返回frame参数的值。 |

**异常：**

以下业务异常在注册时同步抛出。

| 错误码ID | 错误信息 |
| :--- | :--- |
| 6800301 | System error. |

原生回调注册失败时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, frame: Int64, callback: Callback1Argument<Int64>) {
    try {
        obj.onMarkReach(frame, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onOutputDeviceChange(Callback1Argument\<AudioDeviceDescriptors>)

```cangjie
public func onOutputDeviceChange(callback: Callback1Argument<AudioDeviceDescriptors>): Unit
```

**功能：** 监听音频输出设备变化事件（当音频输出设备发生变化时触发）。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | 是 | - | 回调函数，返回当前音频流的输出设备描述信息。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioDeviceDescriptors
import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: Callback1Argument<AudioDeviceDescriptors>) {
    try {
        obj.onOutputDeviceChange(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onOutputDeviceChangeWithInfo(Callback1Argument\<AudioStreamDeviceChangeInfo>)

```cangjie
public func onOutputDeviceChangeWithInfo(callback: Callback1Argument<AudioStreamDeviceChangeInfo>): Unit
```

**功能：** 监听音频流输出设备变化及原因事件（当音频输出设备发生变化时触发）。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioStreamDeviceChangeInfo](#class-audiostreamdevicechangeinfo)> | 是 | - | 回调函数，返回当前音频流的输出设备描述信息及变化原因。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.AudioKit.AudioStreamDeviceChangeInfo
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: Callback1Argument<AudioStreamDeviceChangeInfo>) {
    try {
        obj.onOutputDeviceChangeWithInfo(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onPeriodReach(Int64, Callback1Argument\<Int64>)

```cangjie
public func onPeriodReach(frame: Int64, callback: Callback1Argument<Int64>): Unit
```

**功能：** 监听周期帧事件。每播放 `frame` 帧触发一次回调。`frame` 小于或等于 0 时不注册。重复注册时保留首次设置的回调和帧间隔。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| frame | Int64 | 是 | - | 触发事件的帧数。该值必须大于0。 |
| callback | [Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | 是 | - | 回调函数，返回frame参数的值。 |

**异常：**

以下业务异常在注册时同步抛出。

| 错误码ID | 错误信息 |
| :--- | :--- |
| 6800301 | System error. |

原生回调注册失败时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, frame: Int64, callback: Callback1Argument<Int64>) {
    try {
        obj.onPeriodReach(frame, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onStateChange(Callback1Argument\<AudioState>)

```cangjie
public func onStateChange(callback: Callback1Argument<AudioState>): Unit
```

**功能：** 监听音频渲染器的状态变化。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioState](#enum-audiostate)> | 是 | - | 回调函数，返回当前音频的状态。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.AudioKit.AudioState
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: Callback1Argument<AudioState>) {
    try {
        obj.onStateChange(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onWriteData(AudioRendererWriteDataCallback)

```cangjie
public func onWriteData(callback: AudioRendererWriteDataCallback): Unit
```

**功能：** 监听音频数据写入回调事件（当需要写入音频数据时触发）。

> **说明：**
>
> 回调收到待填充的缓冲区。填满后返回 `Some(AudioDataCallbackResult.Valid)`；本轮数据无效时返回 `Some(AudioDataCallbackResult.Invalid)`。返回 `None` 按有效数据处理。
>
> 请尽快返回，并在回调之外进行播放控制或释放操作。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AudioRendererWriteDataCallback](#type-audiorendererwritedatacallback) | 是 | - | 回调函数，参数为待填充的音频缓冲区。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用，或切换到回调播放模式、设置写数据回调失败时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.AudioKit.AudioRendererWriteDataCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: AudioRendererWriteDataCallback) {
    try {
        obj.onWriteData(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func pause(AsyncCallback\<Unit>)

```cangjie
public func pause(callback: AsyncCallback<Unit>): Unit
```

**功能：** 暂停音频渲染。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数。当暂停渲染成功，`err` 为 `None`；失败时 `err` 为 `Some(BusinessException)`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

暂停音频渲染器失败时，通过回调的 `err` 返回此错误。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: AsyncCallback<Unit>) {
    try {
        obj.pause(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func release(AsyncCallback\<Unit>)

```cangjie
public func release(callback: AsyncCallback<Unit>): Unit
```

**功能：** 释放音频渲染器。

> **说明：**
>
> - 同时释放播放器占用的资源，释放后不能再调用播放器其他方法。
> - 建议在停止播放后调用该方法，避免资源泄漏。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数。当释放音频渲染器成功，`err` 为 `None`；失败时 `err` 为 `Some(BusinessException)`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

释放音频渲染器失败时，通过回调的 `err` 返回此错误。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: AsyncCallback<Unit>) {
    try {
        obj.release(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func setAudioEffectMode(AudioEffectMode, AsyncCallback\<Unit>)

```cangjie
public func setAudioEffectMode(mode: AudioEffectMode, callback: AsyncCallback<Unit>): Unit
```

**功能：** 设置当前音效模式。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| mode | [AudioEffectMode](#enum-audioeffectmode) | 是 | - | 音效模式。 |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数。当设置当前音效模式成功，`err` 为 `None`；失败时 `err` 为 `Some(BusinessException)`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

音效模式无效时，回调的 `err` 返回 `6800101`。底层设置音效模式失败时，返回 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioEffectMode
import kit.AudioKit.AudioRenderer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, mode: AudioEffectMode) {
    obj.setAudioEffectMode(mode) { err, _ =>
        if (let Some(error) <- err) {
            Hilog.error(0, "AppLogCj", error.message)
        }
    }
}
```

### func setChannelBlendMode(ChannelBlendMode)

```cangjie
public func setChannelBlendMode(mode: ChannelBlendMode): Unit
```

**功能：** 设置单双声道混合模式。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| mode | [ChannelBlendMode](#enum-channelblendmode) | 是 | - | 声道混合模式类型。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800103 | Unsupported state. |

无法转换声道混音模式时抛出 `6800101`。当前状态不允许设置时抛出 `6800103`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.AudioKit.ChannelBlendMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, mode: ChannelBlendMode) {
    try {
        obj.setChannelBlendMode(mode)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func setDefaultOutputDevice(DeviceType, AsyncCallback\<Unit>)

```cangjie
public func setDefaultOutputDevice(deviceType: DeviceType, callback: AsyncCallback<Unit>): Unit
```

**功能：** 临时设置当前音频渲染器的默认输出设备。

> **说明：**
>
> - 本接口适用于流用途为语音消息、VoIP 语音通话或 VoIP 视频通话的音频渲染器。支持听筒、扬声器和系统默认设备。
> - 播放时，已接入的蓝牙耳机或有线耳机等外接设备优先于此设置。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| deviceType | [DeviceType](#enum-devicetype) | 是 | - | 设备类型。 仅支持以下设备：Earpiece（听筒）、Speaker（扬声器）和Default（系统默认设备）。 |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数，返回操作结果。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800103 | Unsupported state. |
  | 6800301 | System error. |

设备类型无效时同步抛出 `6800101`。流用途不受支持或设置默认输出设备失败时，回调的 `err` 返回 `6800103`。音频渲染器不可用时，返回 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.AudioKit.DeviceType
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, deviceType: DeviceType, callback: AsyncCallback<Unit>) {
    try {
        obj.setDefaultOutputDevice(deviceType, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func setInterruptModeSync(InterruptMode)

```cangjie
public func setInterruptModeSync(mode: InterruptMode): Unit
```

**功能：** 设置应用的焦点模型。同步设置。

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| mode | [InterruptMode](#enum-interruptmode) | 是 | - | 焦点模型。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.AudioKit.InterruptMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, mode: InterruptMode) {
    try {
        obj.setInterruptModeSync(mode)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func setSilentModeAndMixWithOthers(Bool)

```cangjie
public func setSilentModeAndMixWithOthers(on: Bool): Unit
```

**功能：** 设置静音并发播放模式。

当设置为true，打开静音并发播放模式，系统将让此音频流静音播放，并且不会打断其他音频流。设置为false，将关闭静音并发播放，音频流可根据系统焦点策略抢占焦点。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| on | Bool | 是 | - | 打开/关闭静音并发播放模式。true表示设置当前播放的音频流静音播放，并且不会打断其它音频流播放。false表示取消当前播放的音频流静音播放，音频流可根据系统焦点策略抢占焦点。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, on: Bool) {
    try {
        obj.setSilentModeAndMixWithOthers(on)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func setSpeed(Float64)

```cangjie
public func setSpeed(speed: Float64): Unit
```

**功能：** 设置播放倍速。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| speed | Float64 | 是 | - | 播放倍速，取值范围为 `[0.125, 4.0]`，包含两端。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

倍速超出 [0.125, 4.0] 或为 NaN 时，同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, speed: Float64) {
    try {
        obj.setSpeed(speed)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func setVolume(Float64, AsyncCallback\<Unit>)

```cangjie
public func setVolume(volume: Float64, callback: AsyncCallback<Unit>): Unit
```

**功能：** 设置音频流的音量。

>**注意：**

>

> 该方法需在音频渲染器释放前调用。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| volume | Float64 | 是 | - | 音量值范围为[0.0, 1.0]。 |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数。当设置应用的音量成功，`err` 为 `None`；失败时 `err` 为 `Some(BusinessException)`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800104 | Unsupported parameter value. |
  | 6800301 | System error. |

音量小于 0.0 或大于 1.0 时，回调的 `err` 返回 `6800104`。底层设置音量失败时，返回 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, volume: Float64, callback: AsyncCallback<Unit>) {
    try {
        obj.setVolume(volume, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func setVolumeWithRamp(Float64, Int32)

```cangjie
public func setVolumeWithRamp(volume: Float64, duration: Int32): Unit
```

**功能：** 在指定时间范围内设置音量渐变模式。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| volume | Float64 | 是 | - | 渐变目标音量值，音量范围为[0.0, 1.0]。 |
| duration | Int32 | 是 | - | 渐变持续时间，单位为ms。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800103 | Unsupported state. |

音量超出 [0.0, 1.0] 或为 NaN 时抛出 `6800101`。当前状态不允许此操作时抛出 `6800103`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, volume: Float64, duration: Int32) {
    try {
        obj.setVolumeWithRamp(volume, duration)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func start(AsyncCallback\<Unit>)

```cangjie
public func start(callback: AsyncCallback<Unit>): Unit
```

**功能：** 启动音频渲染器。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数。当启动音频渲染器成功，`err` 为 `None`；失败时 `err` 为 `Some(BusinessException)`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

此错误通过回调的 `err` 返回。可能原因包括状态检查失败、音频焦点申请失败或音频系统处理异常。具体原因请查阅系统日志。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: AsyncCallback<Unit>) {
    try {
        obj.start(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func stop(AsyncCallback\<Unit>)

```cangjie
public func stop(callback: AsyncCallback<Unit>): Unit
```

**功能：** 停止音频渲染。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数。当停止渲染成功，`err` 为 `None`；失败时 `err` 为 `Some(BusinessException)`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception) 的错误码如下。详见 [Audio 错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

停止音频渲染器失败时，通过回调的 `err` 返回此错误。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer, callback: AsyncCallback<Unit>) {
    try {
        obj.stop(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioRendererChangeInfo

```cangjie
public class AudioRendererChangeInfo {}
```

**功能：** 描述音频渲染器更改信息。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### prop deviceDescriptors

```cangjie
public prop deviceDescriptors: AudioDeviceDescriptors
```

**功能：** 音频设备描述。

**类型：** [AudioDeviceDescriptors](#type-audiodevicedescriptors)

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### prop rendererInfo

```cangjie
public prop rendererInfo: AudioRendererInfo
```

**功能：** 音频渲染器信息。

**类型：** [AudioRendererInfo](#class-audiorendererinfo)

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### prop streamId

```cangjie
public prop streamId: Int32
```

**功能：** 音频流唯一ID。

**类型：** Int32

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

## class AudioRendererInfo

```cangjie
public class AudioRendererInfo {
    public init(usage: StreamUsage, rendererFlags: Int32)
}
```

**功能：** 音频渲染器信息。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop rendererFlags

```cangjie
public mut prop rendererFlags: Int32
```

**功能：** 播放流行为标志。 设置为0即可。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop usage

```cangjie
public mut prop usage: StreamUsage
```

**功能：** 音频流使用类型。

**类型：** [StreamUsage](#enum-streamusage)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### init(StreamUsage, Int32)

```cangjie
public init(usage: StreamUsage, rendererFlags: Int32)
```

**功能：** AudioRendererInfo的构造函数。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| usage | [StreamUsage](#enum-streamusage) | 是 | - | 音频流使用类型。 |
| rendererFlags | Int32 | 是 | - | 播放流行为标志。 设置为0即可。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(usage: StreamUsage, rendererFlags: Int32) {
    try {
        let instance = AudioRendererInfo(usage, rendererFlags)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioRendererOptions

```cangjie
public class AudioRendererOptions {
    public init(rendererInfo: AudioRendererInfo, streamInfo: AudioStreamInfo, privacyType!: ?AudioPrivacyType = None)
}
```

**功能：** 音频渲染器选项信息。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### prop privacyType

```cangjie
public mut prop privacyType: AudioPrivacyType
```

**功能：** 表示音频流是否可以被其他应用录制。默认值为 `AudioPrivacyType.PrivacyTypePublic`。

**类型：** [AudioPrivacyType](#enum-audioprivacytype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.PlaybackCapture

**起始版本：** 26.1.0

### prop rendererInfo

```cangjie
public mut prop rendererInfo: AudioRendererInfo
```

**功能：** 音频渲染器信息。

**类型：** [AudioRendererInfo](#class-audiorendererinfo)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### prop streamInfo

```cangjie
public mut prop streamInfo: AudioStreamInfo
```

**功能：** 音频流信息。

**类型：** [AudioStreamInfo](#class-audiostreaminfo)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### init(AudioRendererInfo, AudioStreamInfo, ?AudioPrivacyType)

```cangjie
public init(rendererInfo: AudioRendererInfo, streamInfo: AudioStreamInfo, privacyType!: ?AudioPrivacyType = None)
```

**功能：** AudioRendererOptions的构造函数。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| rendererInfo | [AudioRendererInfo](#class-audiorendererinfo) | 是 | - | 音频渲染器信息。 |
| streamInfo | [AudioStreamInfo](#class-audiostreaminfo) | 是 | - | 音频流信息。 |
| privacyType | ?[AudioPrivacyType](#enum-audioprivacytype) | 否 | `None` | **命名参数。** 指定音频流是否可以被其他应用录制。省略此参数或传入 `None` 时，`privacyType` 属性初始化为 `AudioPrivacyType.PrivacyTypePublic`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.AudioRendererOptions
import kit.AudioKit.AudioStreamInfo
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(rendererInfo: AudioRendererInfo, streamInfo: AudioStreamInfo) {
    try {
        let instance = AudioRendererOptions(rendererInfo, streamInfo)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioRoutingManager

```cangjie
public class AudioRoutingManager {}
```

**功能：** AudioRoutingManager是音频系统中的设备路由管理模块。本模块提供音频设备路由管理能力，包括音频设备列表获取、设备连接状态变化监听、优先级设备获取等。当开发者需要在媒体录制、媒体播放等场景下进行音频设备路由选择时，使用本模块接口完成相关操作。

调用AudioRoutingManager接口前，需先通过[getRoutingManager](#func-getroutingmanager)获取AudioRoutingManager实例。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### func getAvailableDevices(DeviceUsage)

```cangjie
public func getAvailableDevices(deviceUsage: DeviceUsage): ?AudioDeviceDescriptors
```

**功能：** 获取音频可选设备列表。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| deviceUsage | [DeviceUsage](#enum-deviceusage) | 是 | - | 音频设备类型（根据用途分类）。 |

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioDeviceDescriptors](#type-audiodevicedescriptors) | 返回音频可选设备列表。 查询失败时返回 `None`，查询成功但结果为空时返回 `Some([])`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRoutingManager
import kit.AudioKit.DeviceUsage
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRoutingManager, deviceUsage: DeviceUsage) {
    try {
        if (let Some(result) <- obj.getAvailableDevices(deviceUsage)) {
            Hilog.info(0, "AppLogCj", "${result.size}")
        } else {
            Hilog.error(0, "AppLogCj", "Audio query failed")
        }
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getDevicesSync(DeviceFlag)

```cangjie
public func getDevicesSync(deviceFlag: DeviceFlag): ?AudioDeviceDescriptors
```

**功能：** 获取音频设备列表。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| deviceFlag | [DeviceFlag](#enum-deviceflag) | 是 | - | 音频设备类型。 |

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioDeviceDescriptors](#type-audiodevicedescriptors) | 返回音频设备列表。 查询失败时返回 `None`，查询成功但结果为空时返回 `Some([])`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRoutingManager
import kit.AudioKit.DeviceFlag
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRoutingManager, deviceFlag: DeviceFlag) {
    try {
        if (let Some(result) <- obj.getDevicesSync(deviceFlag)) {
            Hilog.info(0, "AppLogCj", "${result.size}")
        } else {
            Hilog.error(0, "AppLogCj", "Audio query failed")
        }
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getPreferredInputDeviceForCapturerInfoSync(AudioCapturerInfo)

```cangjie
public func getPreferredInputDeviceForCapturerInfoSync(capturerInfo: AudioCapturerInfo): ?AudioDeviceDescriptors
```

**功能：** 根据音频信息，返回优先级最高的输入设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| capturerInfo | [AudioCapturerInfo](#class-audiocapturerinfo) | 是 | - | 音频采集器信息。 |

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioDeviceDescriptors](#type-audiodevicedescriptors) | 返回优先级最高的输入设备信息。 查询失败时返回 `None`，查询成功但结果为空时返回 `Some([])`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturerInfo
import kit.AudioKit.AudioRoutingManager
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRoutingManager, capturerInfo: AudioCapturerInfo) {
    try {
        if (let Some(result) <- obj.getPreferredInputDeviceForCapturerInfoSync(capturerInfo)) {
            Hilog.info(0, "AppLogCj", "${result.size}")
        } else {
            Hilog.error(0, "AppLogCj", "Audio query failed")
        }
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getPreferredOutputDeviceForRendererInfoSync(AudioRendererInfo)

```cangjie
public func getPreferredOutputDeviceForRendererInfoSync(rendererInfo: AudioRendererInfo): AudioDeviceDescriptors
```

**功能：** 根据音频信息，返回优先级最高的输出设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| rendererInfo | [AudioRendererInfo](#class-audiorendererinfo) | 是 | - | 音频渲染器信息。 |

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| [AudioDeviceDescriptors](#type-audiodevicedescriptors) | 返回优先级最高的输出设备信息。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

播放用途无法转换，或结果中的设备类型、设备角色或编码类型无法识别时，接口抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.AudioRoutingManager
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRoutingManager, rendererInfo: AudioRendererInfo) {
    try {
        let result = obj.getPreferredOutputDeviceForRendererInfoSync(rendererInfo)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func offAvailableDeviceChange(?Callback1Argument\<DeviceChangeAction>)

```cangjie
public func offAvailableDeviceChange(callback!: ?Callback1Argument<DeviceChangeAction> = None): Unit
```

**功能：** 取消监听音频可选设备连接状态变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | 否 | None | **命名参数。** 回调函数。传入回调函数时，仅取消该回调对应的监听事件，需与`onAvailableDeviceChange`绑定同一回调函数；不传参数时，取消此事件类型下所有已订阅的监听事件。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRoutingManager

func example(obj: AudioRoutingManager) {
    obj.offAvailableDeviceChange()
}
```

### func offDeviceChange(?Callback1Argument\<DeviceChangeAction>)

```cangjie
public func offDeviceChange(callback!: ?Callback1Argument<DeviceChangeAction> = None): Unit
```

**功能：** 取消监听音频设备连接变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | 否 | None | **命名参数。** 回调函数。传入回调函数时，仅取消该回调对应的监听事件，需与[`onDeviceChange()`](#func-ondevicechangedeviceflag-callback1argumentdevicechangeaction)绑定同一回调函数；不传参数时，取消此事件类型下所有已订阅的监听事件。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRoutingManager

func example(obj: AudioRoutingManager) {
    obj.offDeviceChange()
}
```

### func offPreferOutputDeviceChangeForRendererInfo(?Callback1Argument\<AudioDeviceDescriptors>)

```cangjie
public func offPreferOutputDeviceChangeForRendererInfo(callback!: ?Callback1Argument<AudioDeviceDescriptors> = None): Unit
```

**功能：** 取消监听最高优先级输出音频设备变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | 否 | None | **命名参数。** 回调函数。传入回调函数时，仅取消该回调对应的监听事件，需与`onPreferOutputDeviceChangeForRendererInfo`绑定同一回调函数；不传参数时，取消此事件类型下所有已订阅的监听事件。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRoutingManager

func example(obj: AudioRoutingManager) {
    obj.offPreferOutputDeviceChangeForRendererInfo()
}
```

### func offPreferredInputDeviceChangeForCapturerInfo(?Callback1Argument\<AudioDeviceDescriptors>)

```cangjie
public func offPreferredInputDeviceChangeForCapturerInfo(callback!: ?Callback1Argument<AudioDeviceDescriptors> = None): Unit
```

**功能：** 取消监听最高优先级输入音频设备变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | 否 | None | **命名参数。** 回调函数。传入回调函数时，仅取消该回调对应的监听事件，需与`onPreferredInputDeviceChangeForCapturerInfo`绑定同一回调函数；不传参数时，取消此事件类型下所有已订阅的监听事件。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRoutingManager

func example(obj: AudioRoutingManager) {
    obj.offPreferredInputDeviceChangeForCapturerInfo()
}
```

### func onAvailableDeviceChange(DeviceUsage, Callback1Argument\<DeviceChangeAction>)

```cangjie
public func onAvailableDeviceChange(deviceUsage: DeviceUsage, callback: Callback1Argument<DeviceChangeAction>): Unit
```

**功能：** 监听音频可选设备连接状态变化事件（当音频可选设备连接状态发生变化时触发）。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| deviceUsage | [DeviceUsage](#enum-deviceusage) | 是 | - | 音频设备类型（根据用途分类）。 |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | 是 | - | 回调函数，返回设备更新详情。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

参数中的枚举值无法转换时抛出 `6800101`。原生回调注册失败时抛出 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRoutingManager
import kit.AudioKit.DeviceChangeAction
import kit.AudioKit.DeviceUsage
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRoutingManager, deviceUsage: DeviceUsage, callback: Callback1Argument<DeviceChangeAction>) {
    try {
        obj.onAvailableDeviceChange(deviceUsage, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onDeviceChange(DeviceFlag, Callback1Argument\<DeviceChangeAction>)

```cangjie
public func onDeviceChange(deviceFlag: DeviceFlag, callback: Callback1Argument<DeviceChangeAction>): Unit
```

**功能：** 监听音频设备连接变化事件（当音频设备连接状态发生变化时触发）。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| deviceFlag | [DeviceFlag](#enum-deviceflag) | 是 | - | 音频设备类型。 |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | 是 | - | 回调函数，返回设备更新详情。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

参数中的枚举值无法转换时抛出 `6800101`。原生回调注册失败时抛出 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRoutingManager
import kit.AudioKit.DeviceChangeAction
import kit.AudioKit.DeviceFlag
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRoutingManager, deviceFlag: DeviceFlag, callback: Callback1Argument<DeviceChangeAction>) {
    try {
        obj.onDeviceChange(deviceFlag, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onPreferOutputDeviceChangeForRendererInfo(AudioRendererInfo, Callback1Argument\<AudioDeviceDescriptors>)

```cangjie
public func onPreferOutputDeviceChangeForRendererInfo(rendererInfo: AudioRendererInfo, callback: Callback1Argument<AudioDeviceDescriptors>): Unit
```

**功能：** 监听最高优先级输出设备变化事件（当最高优先级输出设备发生变化时触发）。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| rendererInfo | [AudioRendererInfo](#class-audiorendererinfo) | 是 | - | 音频渲染器信息。 |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | 是 | - | 回调函数，返回优先级最高的输出设备信息。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

参数中的枚举值无法转换时抛出 `6800101`。原生回调注册失败时抛出 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioDeviceDescriptors
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.AudioRoutingManager
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRoutingManager, rendererInfo: AudioRendererInfo, callback: Callback1Argument<AudioDeviceDescriptors>) {
    try {
        obj.onPreferOutputDeviceChangeForRendererInfo(rendererInfo, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onPreferredInputDeviceChangeForCapturerInfo(AudioCapturerInfo, Callback1Argument\<AudioDeviceDescriptors>)

```cangjie
public func onPreferredInputDeviceChangeForCapturerInfo(capturerInfo: AudioCapturerInfo, callback: Callback1Argument<AudioDeviceDescriptors>): Unit
```

**功能：** 监听最高优先级输入设备变化事件（当最高优先级输入设备发生变化时触发）。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| capturerInfo | [AudioCapturerInfo](#class-audiocapturerinfo) | 是 | - | 音频采集器信息。 |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | 是 | - | 回调函数，返回优先级最高的输入设备信息。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

参数中的枚举值无法转换时抛出 `6800101`。原生回调注册失败时抛出 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturerInfo
import kit.AudioKit.AudioDeviceDescriptors
import kit.AudioKit.AudioRoutingManager
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRoutingManager, capturerInfo: AudioCapturerInfo, callback: Callback1Argument<AudioDeviceDescriptors>) {
    try {
        obj.onPreferredInputDeviceChangeForCapturerInfo(capturerInfo, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioSessionDeactivatedEvent

```cangjie
public class AudioSessionDeactivatedEvent {}
```

**功能：** 音频会话停用事件。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop reason

```cangjie
public mut prop reason: AudioSessionDeactivatedReason
```

**功能：** 音频会话停用原因。

**类型：** [AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## class AudioSessionManager

```cangjie
public class AudioSessionManager {}
```

**功能：** AudioSessionManager是音频系统中的会话管理模块。本模块提供音频会话管理能力，包括音频会话的激活和停用、音频焦点控制、音频设备选择和切换、音频场景设置等。当开发者需要协调多个应用的音频播放行为、解决音频焦点冲突问题时，使用本模块接口完成相关操作。适用于媒体播放、VoIP通话、游戏等需要精细化音频管理的场景。

调用AudioSessionManager接口前，需先通过[getSessionManager](#func-getsessionmanager)获取AudioSessionManager实例。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### func activateAudioSession(AudioSessionStrategy, AsyncCallback\<Unit>)

```cangjie
public func activateAudioSession(strategy: AudioSessionStrategy, callback: AsyncCallback<Unit>): Unit
```

**功能：** 激活音频会话。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| strategy | [AudioSessionStrategy](#class-audiosessionstrategy) | 是 | - | 音频会话策略。 |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数，返回操作结果。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

并发模式无法转换时同步抛出 `6800101`。会话激活失败时，通过回调的 `err` 返回 `6800301`，例如焦点申请失败或音频服务进程退出。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSessionManager
import kit.AudioKit.AudioSessionStrategy
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioSessionManager, strategy: AudioSessionStrategy, callback: AsyncCallback<Unit>) {
    try {
        obj.activateAudioSession(strategy, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func deactivateAudioSession(AsyncCallback\<Unit>)

```cangjie
public func deactivateAudioSession(callback: AsyncCallback<Unit>): Unit
```

**功能：** 停用音频会话。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | 是 | - | 回调函数，返回操作结果。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

会话停用失败时，通过回调的 `err` 返回此错误，例如会话不存在、已释放或音频服务进程退出。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSessionManager
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioSessionManager, callback: AsyncCallback<Unit>) {
    try {
        obj.deactivateAudioSession(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func isAudioSessionActivated()

```cangjie
public func isAudioSessionActivated(): Bool
```

**功能：** 检查音频会话是否已激活。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Bool | 音频会话是否处于激活状态。true表示已激活，false表示已停用。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSessionManager
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioSessionManager) {
    try {
        let result = obj.isAudioSessionActivated()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func offAudioSessionDeactivated(?Callback1Argument\<AudioSessionDeactivatedEvent>)

```cangjie
public func offAudioSessionDeactivated(callback!: ?Callback1Argument<AudioSessionDeactivatedEvent> = None): Unit
```

**功能：** 取消监听音频会话停用事件。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioSessionDeactivatedEvent](#class-audiosessiondeactivatedevent)> | 否 | None | **命名参数。** 回调函数。传入回调函数时，仅取消该回调对应的监听事件，需与`onAudioSessionDeactivated`绑定同一回调函数；不传参数时，取消此事件类型下所有已订阅的监听事件。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSessionManager

func example(obj: AudioSessionManager) {
    obj.offAudioSessionDeactivated()
}
```

### func offAvailableDeviceChange(?Callback1Argument\<DeviceChangeAction>)

```cangjie
public func offAvailableDeviceChange(callback!: ?Callback1Argument<DeviceChangeAction> = None): Unit
```

**功能：** 取消监听音频可选设备连接状态变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | 否 | None | **命名参数。** 回调函数。传入回调函数时，仅取消该回调对应的监听事件，需与`onAvailableDeviceChange`绑定同一回调函数；不传参数时，取消此事件类型下所有已订阅的监听事件。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSessionManager

func example(obj: AudioSessionManager) {
    obj.offAvailableDeviceChange()
}
```

### func onAudioSessionDeactivated(Callback1Argument\<AudioSessionDeactivatedEvent>)

```cangjie
public func onAudioSessionDeactivated(callback: Callback1Argument<AudioSessionDeactivatedEvent>): Unit
```

**功能：** 监听音频会话停用事件（当音频会话停用时触发）。

音频服务登记监听失败时会记录日志，此次监听不生效。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioSessionDeactivatedEvent](#class-audiosessiondeactivatedevent)> | 是 | - | 回调函数，返回音频会话停用原因。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSessionDeactivatedEvent
import kit.AudioKit.AudioSessionManager
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioSessionManager, callback: Callback1Argument<AudioSessionDeactivatedEvent>) {
    try {
        obj.onAudioSessionDeactivated(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onAvailableDeviceChange(DeviceUsage, Callback1Argument\<DeviceChangeAction>)

```cangjie
public func onAvailableDeviceChange(deviceUsage: DeviceUsage, callback: Callback1Argument<DeviceChangeAction>): Unit
```

**功能：** 监听音频可选设备连接状态变化事件（当音频可选设备连接状态发生变化时触发）。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| deviceUsage | [DeviceUsage](#enum-deviceusage) | 是 | - | 音频设备类型（根据用途分类）。 |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | 是 | - | 回调函数，返回设备更新详情。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

参数校验失败时抛出 `6800101`。原生回调注册失败时抛出 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSessionManager
import kit.AudioKit.DeviceChangeAction
import kit.AudioKit.DeviceUsage
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioSessionManager, deviceUsage: DeviceUsage, callback: Callback1Argument<DeviceChangeAction>) {
    try {
        obj.onAvailableDeviceChange(deviceUsage, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioSessionStrategy

```cangjie
public class AudioSessionStrategy {
    public init(concurrencyMode: AudioConcurrencyMode)
}
```

**功能：** 音频会话策略。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop concurrencyMode

```cangjie
public mut prop concurrencyMode: AudioConcurrencyMode
```

**功能：** 音频并发模式。

**类型：** [AudioConcurrencyMode](#enum-audioconcurrencymode)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### init(AudioConcurrencyMode)

```cangjie
public init(concurrencyMode: AudioConcurrencyMode)
```

**功能：** AudioSessionStrategy的构造函数。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| concurrencyMode | [AudioConcurrencyMode](#enum-audioconcurrencymode) | 是 | - | 音频并发模式。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioConcurrencyMode
import kit.AudioKit.AudioSessionStrategy
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(concurrencyMode: AudioConcurrencyMode) {
    try {
        let instance = AudioSessionStrategy(concurrencyMode)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioStreamDeviceChangeInfo

```cangjie
public class AudioStreamDeviceChangeInfo {}
```

**功能：** 流设备变更时，应用接收到的事件。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop changeReason

```cangjie
public mut prop changeReason: AudioStreamDeviceChangeReason
```

**功能：** 流设备变更原因。

**类型：** [AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop devices

```cangjie
public mut prop devices: AudioDeviceDescriptors
```

**功能：** 设备信息。

**类型：** [AudioDeviceDescriptors](#type-audiodevicedescriptors)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

## class AudioStreamInfo

```cangjie
public class AudioStreamInfo {
    public init(channels: AudioChannel, encodingType: AudioEncodingType, sampleFormat: AudioSampleFormat, samplingRate: AudioSamplingRate, channelLayout!: ?AudioChannelLayout = None)
}
```

**功能：** 音频流信息。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop channelLayout

```cangjie
public mut prop channelLayout: AudioChannelLayout
```

**功能：** 音频声道布局。默认值为 `AudioChannelLayout.ChLayoutUnknown`。

**类型：** [AudioChannelLayout](#enum-audiochannellayout)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop channels

```cangjie
public mut prop channels: AudioChannel
```

**功能：** 音频文件的通道数。

**类型：** [AudioChannel](#enum-audiochannel)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop encodingType

```cangjie
public mut prop encodingType: AudioEncodingType
```

**功能：** 音频编码格式。

**类型：** [AudioEncodingType](#enum-audioencodingtype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop sampleFormat

```cangjie
public mut prop sampleFormat: AudioSampleFormat
```

**功能：** 音频采样格式。

**类型：** [AudioSampleFormat](#enum-audiosampleformat)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop samplingRate

```cangjie
public mut prop samplingRate: AudioSamplingRate
```

**功能：** 音频文件的采样率，单位为赫兹（Hz）。支持传入[AudioSamplingRate](#enum-audiosamplingrate)。

**类型：** [AudioSamplingRate](#enum-audiosamplingrate)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### init(AudioChannel, AudioEncodingType, AudioSampleFormat, AudioSamplingRate, ?AudioChannelLayout)

```cangjie
public init(channels: AudioChannel, encodingType: AudioEncodingType, sampleFormat: AudioSampleFormat, samplingRate: AudioSamplingRate, channelLayout!: ?AudioChannelLayout = None)
```

**功能：** AudioStreamInfo的构造函数。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| channels | [AudioChannel](#enum-audiochannel) | 是 | - | 音频文件的通道数。 |
| encodingType | [AudioEncodingType](#enum-audioencodingtype) | 是 | - | 音频编码格式。 |
| sampleFormat | [AudioSampleFormat](#enum-audiosampleformat) | 是 | - | 音频采样格式。 |
| samplingRate | [AudioSamplingRate](#enum-audiosamplingrate) | 是 | - | 音频文件的采样率，单位为赫兹（Hz）。支持传入[AudioSamplingRate](#enum-audiosamplingrate)。 |
| channelLayout | ?[AudioChannelLayout](#enum-audiochannellayout) | 否 | `None` | **命名参数。** 指定音频声道布局。省略此参数或传入 `None` 时，`channelLayout` 属性初始化为 `AudioChannelLayout.ChLayoutUnknown`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioChannel
import kit.AudioKit.AudioEncodingType
import kit.AudioKit.AudioSampleFormat
import kit.AudioKit.AudioSamplingRate
import kit.AudioKit.AudioStreamInfo
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(channels: AudioChannel, encodingType: AudioEncodingType, sampleFormat: AudioSampleFormat, samplingRate: AudioSamplingRate) {
    try {
        let instance = AudioStreamInfo(channels, encodingType, sampleFormat, samplingRate)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioStreamManager

```cangjie
public class AudioStreamManager {}
```

**功能：** AudioStreamManager是音频系统中的音频流管理模块。本模块提供音频流生命周期管理能力，包括音频渲染器和采集器的信息查询、状态监听、音效模式管理等。当开发者需要实时掌握音频流状态变化以优化音频应用用户体验时，使用本模块接口完成相关操作。

调用AudioStreamManager接口前，需先通过[getStreamManager](#func-getstreammanager)获取AudioStreamManager实例。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### func getAudioEffectInfoArraySync(StreamUsage)

```cangjie
public func getAudioEffectInfoArraySync(usage: StreamUsage): ?AudioEffectInfoArray
```

**功能：** 获取当前音效模式的信息。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| usage | [StreamUsage](#enum-streamusage) | 是 | - | 音频流类型。 |

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioEffectInfoArray](#type-audioeffectinfoarray) | 返回当前音效模式的信息。 查询失败时返回 `None`，查询成功但结果为空时返回 `Some([])`。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioStreamManager
import kit.AudioKit.StreamUsage
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioStreamManager, usage: StreamUsage) {
    try {
        if (let Some(result) <- obj.getAudioEffectInfoArraySync(usage)) {
            Hilog.info(0, "AppLogCj", "${result.size}")
        } else {
            Hilog.error(0, "AppLogCj", "Audio query failed")
        }
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getCurrentAudioCapturerInfoArraySync()

```cangjie
public func getCurrentAudioCapturerInfoArraySync(): ?AudioCapturerChangeInfoArray
```

**功能：** 获取当前音频采集器的信息。

> **说明：**
>
> 该接口返回的音频采集器信息，可能包含系统内部音频录制流，如语音唤醒、蜂窝通话等。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioCapturerChangeInfoArray](#type-audiocapturerchangeinfoarray) | 返回当前音频采集器信息。 查询失败时返回 `None`，查询成功但结果为空时返回 `Some([])`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioStreamManager
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioStreamManager) {
    let result = obj.getCurrentAudioCapturerInfoArraySync()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func getCurrentAudioRendererInfoArraySync()

```cangjie
public func getCurrentAudioRendererInfoArraySync(): ?AudioRendererChangeInfoArray
```

**功能：** 获取当前音频渲染器的信息。

> **说明：**
>
> 该接口返回的音频渲染器信息，可能包含系统内部音频播放流，如蜂窝通话、超声波等。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| ?[AudioRendererChangeInfoArray](#type-audiorendererchangeinfoarray) | 返回当前音频渲染器信息。 查询失败时返回 `None`，查询成功但结果为空时返回 `Some([])`。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioStreamManager
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioStreamManager) {
    let result = obj.getCurrentAudioRendererInfoArraySync()
    if (result.isNone()) {
        Hilog.error(0, "AppLogCj", "Audio query failed")
    }
}
```

### func offAudioCapturerChange(?Callback1Argument\<AudioCapturerChangeInfoArray>)

```cangjie
public func offAudioCapturerChange(callback!: ?Callback1Argument<AudioCapturerChangeInfoArray> = None): Unit
```

**功能：** 取消监听录音流配置变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioCapturerChangeInfoArray](#type-audiocapturerchangeinfoarray)> | 否 | None | **命名参数。** 回调函数，返回取消监听的录音流配置或状态变化。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioStreamManager

func example(obj: AudioStreamManager) {
    obj.offAudioCapturerChange()
}
```

### func offAudioRendererChange(?Callback1Argument\<AudioRendererChangeInfoArray>)

```cangjie
public func offAudioRendererChange(callback!: ?Callback1Argument<AudioRendererChangeInfoArray> = None): Unit
```

**功能：** 取消监听音频渲染器更改事件。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioRendererChangeInfoArray](#type-audiorendererchangeinfoarray)> | 否 | None | **命名参数。** 回调函数。传入回调函数时，仅取消该回调对应的监听事件，需与`onAudioRendererChange`绑定同一回调函数；不传参数时，取消此事件类型下所有已订阅的监听事件。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioStreamManager

func example(obj: AudioStreamManager) {
    obj.offAudioRendererChange()
}
```

### func onAudioCapturerChange(Callback1Argument\<AudioCapturerChangeInfoArray>)

```cangjie
public func onAudioCapturerChange(callback: Callback1Argument<AudioCapturerChangeInfoArray>): Unit
```

**功能：** 监听录音流配置变化事件（当音频录制流状态变化、设备变化时触发）。订阅内部是异步实现，是非精确回调，在录音流配置变化的同时注册回调，收到的返回结果存在变化可能性。

音频服务登记监听失败时会记录日志，此次监听不生效。

**系统能力：** SystemCapability.Multimedia.Audio.Capturer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioCapturerChangeInfoArray](#type-audiocapturerchangeinfoarray)> | 是 | - | 回调函数，录音流配置或状态变化时返回监听的录音流当前配置和状态信息。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturerChangeInfoArray
import kit.AudioKit.AudioStreamManager
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioStreamManager, callback: Callback1Argument<AudioCapturerChangeInfoArray>) {
    try {
        obj.onAudioCapturerChange(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onAudioRendererChange(Callback1Argument\<AudioRendererChangeInfoArray>)

```cangjie
public func onAudioRendererChange(callback: Callback1Argument<AudioRendererChangeInfoArray>): Unit
```

**功能：** 监听音频渲染器更改事件（当音频播放流状态变化或设备变化时触发）。

音频服务登记监听失败时会记录日志，此次监听不生效。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioRendererChangeInfoArray](#type-audiorendererchangeinfoarray)> | 是 | - | 回调函数，返回当前音频渲染器信息。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRendererChangeInfoArray
import kit.AudioKit.AudioStreamManager
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioStreamManager, callback: Callback1Argument<AudioRendererChangeInfoArray>) {
    try {
        obj.onAudioRendererChange(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioTimestampInfo

```cangjie
public class AudioTimestampInfo {}
```

**功能：** 音频流时间戳和当前数据帧位置信息。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop framePos

```cangjie
public prop framePos: Int64
```

**功能：** 当前播放或者录制的数据帧位置。

**类型：** Int64

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### prop timestamp

```cangjie
public prop timestamp: Int64
```

**功能：** 播放或者录制到当前数据帧位置时对应的时间戳，单位为纳秒。

**类型：** Int64

**读写能力：** 只读

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## class AudioVolumeGroupManager

```cangjie
public class AudioVolumeGroupManager {}
```

**功能：** AudioVolumeGroupManager 提供铃声模式和麦克风状态的查询和监听、固定音量模式查询，以及输入和输出设备的最大电平查询。

调用AudioVolumeGroupManager接口前，需先通过[getVolumeGroupManagerSync](#func-getvolumegroupmanagersyncint32)获取AudioVolumeGroupManager实例。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

### func getMaxAmplitudeForInputDevice(AudioDeviceDescriptor, AsyncCallback\<Float32>)

```cangjie
public func getMaxAmplitudeForInputDevice(inputDevice: AudioDeviceDescriptor, callback: AsyncCallback<Float32>): Unit
```

**功能：** 获取输入设备音频流的最大电平值，取值范围为[0, 1]。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| inputDevice | [AudioDeviceDescriptor](#class-audiodevicedescriptor) | 是 | - | 获取最大电平值的设备信息。 |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Float32> | 是 | - | 回调函数，返回最大电平值。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

设备无效时，回调的 `err` 返回 `6800101`。音量组管理器不可用或底层查询发生其他错误时，返回 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioDeviceDescriptor
import kit.AudioKit.AudioVolumeGroupManager
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioVolumeGroupManager, inputDevice: AudioDeviceDescriptor, callback: AsyncCallback<Float32>) {
    try {
        obj.getMaxAmplitudeForInputDevice(inputDevice, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getMaxAmplitudeForOutputDevice(AudioDeviceDescriptor, AsyncCallback\<Float32>)

```cangjie
public func getMaxAmplitudeForOutputDevice(outputDevice: AudioDeviceDescriptor, callback: AsyncCallback<Float32>): Unit
```

**功能：** 获取输出设备音频流的最大电平值，取值范围为[0, 1]。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| outputDevice | [AudioDeviceDescriptor](#class-audiodevicedescriptor) | 是 | - | 获取最大电平值的设备信息。 |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Float32> | 是 | - | 回调函数，返回最大电平值。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

设备无效时，回调的 `err` 返回 `6800101`。音量组管理器不可用或底层查询发生其他错误时，返回 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioDeviceDescriptor
import kit.AudioKit.AudioVolumeGroupManager
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioVolumeGroupManager, outputDevice: AudioDeviceDescriptor, callback: AsyncCallback<Float32>) {
    try {
        obj.getMaxAmplitudeForOutputDevice(outputDevice, callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func getRingerModeSync()

```cangjie
public func getRingerModeSync(): AudioRingMode
```

**功能：** 获取铃声模式。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| [AudioRingMode](#enum-audioringmode) | 返回系统的铃声模式。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioVolumeGroupManager
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioVolumeGroupManager) {
    try {
        let result = obj.getRingerModeSync()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func isMicrophoneMuteSync()

```cangjie
public func isMicrophoneMuteSync(): Bool
```

**功能：** 获取麦克风静音状态。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Bool | 系统麦克风静音状态。返回true表示静音，返回false表示非静音。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioVolumeGroupManager
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioVolumeGroupManager) {
    try {
        let result = obj.isMicrophoneMuteSync()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func isVolumeUnadjustable()

```cangjie
public func isVolumeUnadjustable(): Bool
```

**功能：** 获取固定音量模式开关状态，打开时进入固定音量模式，此时音量固定无法被调节。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Bool | 固定音量模式开关状态。返回true表示固定音量模式，返回false表示非固定音量模式。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioVolumeGroupManager
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioVolumeGroupManager) {
    try {
        let result = obj.isVolumeUnadjustable()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func offMicStateChange(?Callback1Argument\<MicStateChangeEvent>)

```cangjie
public func offMicStateChange(callback!: ?Callback1Argument<MicStateChangeEvent> = None): Unit
```

**功能：** 取消监听系统麦克风状态更改事件。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[MicStateChangeEvent](#class-micstatechangeevent)> | 否 | None | **命名参数。** 回调函数。传入回调函数时，仅取消该回调对应的监听事件，需与`onMicStateChange`绑定同一回调函数；不传参数时，取消此事件类型下所有已订阅的监听事件。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioVolumeGroupManager

func example(obj: AudioVolumeGroupManager) {
    obj.offMicStateChange()
}
```

### func offRingerModeChange(?Callback1Argument\<AudioRingMode>)

```cangjie
public func offRingerModeChange(callback!: ?Callback1Argument<AudioRingMode> = None): Unit
```

**功能：** 取消监听铃声模式变化事件。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioRingMode](#enum-audioringmode)> | 否 | None | **命名参数。** 回调函数。传入回调函数时，仅取消该回调对应的监听事件，需与`onRingerModeChange`绑定同一回调函数；不传参数时，取消此事件类型下所有已订阅的监听事件。 |

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioVolumeGroupManager

func example(obj: AudioVolumeGroupManager) {
    obj.offRingerModeChange()
}
```

### func onMicStateChange(Callback1Argument\<MicStateChangeEvent>)

```cangjie
public func onMicStateChange(callback: Callback1Argument<MicStateChangeEvent>): Unit
```

**功能：** 监听系统麦克风状态更改事件（当检测到系统麦克风状态发生改变时触发）。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[MicStateChangeEvent](#class-micstatechangeevent)> | 是 | - | 回调函数，返回变更后的麦克风状态。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioVolumeGroupManager
import kit.AudioKit.MicStateChangeEvent
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioVolumeGroupManager, callback: Callback1Argument<MicStateChangeEvent>) {
    try {
        obj.onMicStateChange(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func onRingerModeChange(Callback1Argument\<AudioRingMode>)

```cangjie
public func onRingerModeChange(callback: Callback1Argument<AudioRingMode>): Unit
```

**功能：** 监听铃声模式变化事件（当[AudioRingMode](#enum-audioringmode)发生变化时触发）。

音频服务登记监听失败时会记录日志，此次监听不生效。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioRingMode](#enum-audioringmode)> | 是 | - | 回调函数，返回变化后的铃音模式。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800301 | System error. |

原生对象或回调桥接不可用时，接口同步抛出此异常。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRingMode
import kit.AudioKit.AudioVolumeGroupManager
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioVolumeGroupManager, callback: Callback1Argument<AudioRingMode>) {
    try {
        obj.onRingerModeChange(callback)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class AudioVolumeManager

```cangjie
public class AudioVolumeManager {}
```

**功能：** AudioVolumeManager 用于获取指定音量组的管理器。

调用AudioVolumeManager接口前，需先通过[getVolumeManager](#func-getvolumemanager)获取AudioVolumeManager实例。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

### func getVolumeGroupManagerSync(Int32)

```cangjie
public func getVolumeGroupManagerSync(groupId: Int32): AudioVolumeGroupManager
```

**功能：** 获取音频组音量管理器实例。

**系统能力：** SystemCapability.Multimedia.Audio.Volume

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| groupId | Int32 | 是 | - | 音量组 ID。查询默认音量组时，传入 `DEFAULT_VOLUME_GROUP_ID`。 |

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| [AudioVolumeGroupManager](#class-audiovolumegroupmanager) | 音频组音量管理器实例。 |

**异常：**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception)：对应错误码如下表，详见[Audio错误码](./cj-errorcode-multimedia-audio.md)。

  | 错误码ID | 错误信息 |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

指定的音量组无效或无法获取时抛出 `6800101`，音量管理器实例不可用时抛出 `6800301`。

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioVolumeManager
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioVolumeManager, groupId: Int32) {
    try {
        let result = obj.getVolumeGroupManagerSync(groupId)
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## class DeviceChangeAction

```cangjie
public class DeviceChangeAction {}
```

**功能：** 描述设备连接状态变化和设备信息。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop deviceChangeType

```cangjie
public mut prop deviceChangeType: DeviceChangeType
```

**功能：** 设备变更类型。

**类型：** [DeviceChangeType](#enum-devicechangetype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop deviceDescriptors

```cangjie
public mut prop deviceDescriptors: AudioDeviceDescriptors
```

**功能：** 设备信息。

**类型：** [AudioDeviceDescriptors](#type-audiodevicedescriptors)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

## class InterruptEvent

```cangjie
public class InterruptEvent {}
```

**功能：** 音频中断时，应用接收的中断事件。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### prop eventType

```cangjie
public mut prop eventType: InterruptType
```

**功能：** 音频中断事件类型，开始或是结束。

**类型：** [InterruptType](#enum-interrupttype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### prop forceType

```cangjie
public mut prop forceType: InterruptForceType
```

**功能：** 操作是由系统强制执行或是由应用程序执行。

**类型：** [InterruptForceType](#enum-interruptforcetype)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### prop hintType

```cangjie
public mut prop hintType: InterruptHint
```

**功能：** 中断提示，用于提供中断事件的相关信息。

**类型：** [InterruptHint](#enum-interrupthint)

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

## class MicStateChangeEvent

```cangjie
public class MicStateChangeEvent {}
```

**功能：** 麦克风状态变化时，应用接收到的事件。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### prop mute

```cangjie
public mut prop mute: Bool
```

**功能：** 系统麦克风是否为静音状态。true表示静音，false表示非静音。

**类型：** Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

## enum AudioChannel

```cangjie
public enum AudioChannel {
    | Channel1
    | Channel2
    | Channel3
    | Channel4
    | Channel5
    | Channel6
    | Channel7
    | Channel8
    | Channel9
    | Channel10
    | Channel12
    | Channel14
    | Channel16
    | ...
}
```

**功能：** 表示音频声道的枚举。

**扩展：**

- [extend AudioChannel <: Equatable\<AudioChannel>](#extend-audiochannel--equatableaudiochannel)
- [extend AudioChannel <: ToString](#extend-audiochannel--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel1

```cangjie
Channel1
```

**功能：** 单声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel2

```cangjie
Channel2
```

**功能：** 双声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel3

```cangjie
Channel3
```

**功能：** 三声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel4

```cangjie
Channel4
```

**功能：** 四声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel5

```cangjie
Channel5
```

**功能：** 五声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel6

```cangjie
Channel6
```

**功能：** 六声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel7

```cangjie
Channel7
```

**功能：** 七声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel8

```cangjie
Channel8
```

**功能：** 八声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel9

```cangjie
Channel9
```

**功能：** 九声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel10

```cangjie
Channel10
```

**功能：** 十声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel12

```cangjie
Channel12
```

**功能：** 十二声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel14

```cangjie
Channel14
```

**功能：** 十四声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Channel16

```cangjie
Channel16
```

**功能：** 十六声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum AudioChannelLayout

```cangjie
public enum AudioChannelLayout {
    | ChLayoutUnknown
    | ChLayoutMono
    | ChLayoutStereo
    | ChLayoutStereoDownmix
    | ChLayout2point1
    | ChLayout3point0
    | ChLayoutSurround
    | ChLayout3point1
    | ChLayout4point0
    | ChLayoutQuad
    | ChLayoutQuadSide
    | ChLayout2point0point2
    | ChLayoutAmbOrder1AcnN3d
    | ChLayoutAmbOrder1AcnSn3d
    | ChLayoutAmbOrder1Fuma
    | ChLayout4point1
    | ChLayout5point0
    | ChLayout5point0Back
    | ChLayout2point1point2
    | ChLayout3point0point2
    | ChLayout5point1
    | ChLayout5point1Back
    | ChLayout6point0
    | ChLayoutHexagonal
    | ChLayout3point1point2
    | ChLayout6point0Front
    | ChLayout6point1
    | ChLayout6point1Back
    | ChLayout6point1Front
    | ChLayout7point0
    | ChLayout7point0Front
    | ChLayout7point1
    | ChLayoutOctagonal
    | ChLayout5point1point2
    | ChLayout7point1Wide
    | ChLayout7point1WideBack
    | ChLayoutAmbOrder2AcnN3d
    | ChLayoutAmbOrder2AcnSn3d
    | ChLayoutAmbOrder2Fuma
    | ChLayout5point1point4
    | ChLayout7point1point2
    | ChLayout7point1point4
    | ChLayout10point2
    | ChLayout9point1point4
    | ChLayout9point1point6
    | ChLayoutHexadecagonal
    | ChLayoutAmbOrder3AcnN3d
    | ChLayoutAmbOrder3AcnSn3d
    | ChLayoutAmbOrder3Fuma
    | ...
}
```

**功能：** 表示音频文件声道布局类型的枚举。

**扩展：**

- [extend AudioChannelLayout <: Equatable\<AudioChannelLayout>](#extend-audiochannellayout--equatableaudiochannellayout)
- [extend AudioChannelLayout <: ToString](#extend-audiochannellayout--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutUnknown

```cangjie
ChLayoutUnknown
```

**功能：** 未知声道布局。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutMono

```cangjie
ChLayoutMono
```

**功能：** 声道布局为MONO。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutStereo

```cangjie
ChLayoutStereo
```

**功能：** 声道布局为STEREO。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutStereoDownmix

```cangjie
ChLayoutStereoDownmix
```

**功能：** 声道布局为STEREO-DOWNMIX。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout2point1

```cangjie
ChLayout2point1
```

**功能：** 声道布局为2.1。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout3point0

```cangjie
ChLayout3point0
```

**功能：** 声道布局为3.0。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutSurround

```cangjie
ChLayoutSurround
```

**功能：** 声道布局为SURROUND。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout3point1

```cangjie
ChLayout3point1
```

**功能：** 声道布局为3.1。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout4point0

```cangjie
ChLayout4point0
```

**功能：** 声道布局为4.0。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutQuad

```cangjie
ChLayoutQuad
```

**功能：** 声道布局为QUAD。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutQuadSide

```cangjie
ChLayoutQuadSide
```

**功能：** 声道布局为QUAD-SIDE。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout2point0point2

```cangjie
ChLayout2point0point2
```

**功能：** 声道布局为2.0.2。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutAmbOrder1AcnN3d

```cangjie
ChLayoutAmbOrder1AcnN3d
```

**功能：** 声道排序为AcnN3d（根据ITU标准）的一阶FOA文件。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutAmbOrder1AcnSn3d

```cangjie
ChLayoutAmbOrder1AcnSn3d
```

**功能：** 声道排序为AcnSn3d（根据ITU标准）的一阶FOA文件。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutAmbOrder1Fuma

```cangjie
ChLayoutAmbOrder1Fuma
```

**功能：** 声道排序为FUMA（根据ITU标准）的一阶FOA文件。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout4point1

```cangjie
ChLayout4point1
```

**功能：** 声道布局为4.1。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout5point0

```cangjie
ChLayout5point0
```

**功能：** 声道布局为5.0。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout5point0Back

```cangjie
ChLayout5point0Back
```

**功能：** 声道布局为5.0-BACK。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout2point1point2

```cangjie
ChLayout2point1point2
```

**功能：** 声道布局为2.1.2。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout3point0point2

```cangjie
ChLayout3point0point2
```

**功能：** 声道布局为3.0.2。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout5point1

```cangjie
ChLayout5point1
```

**功能：** 声道布局为5.1。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout5point1Back

```cangjie
ChLayout5point1Back
```

**功能：** 声道布局为5.1-BACK。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout6point0

```cangjie
ChLayout6point0
```

**功能：** 声道布局为6.0。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutHexagonal

```cangjie
ChLayoutHexagonal
```

**功能：** 声道布局为HEXAGONAL。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout3point1point2

```cangjie
ChLayout3point1point2
```

**功能：** 声道布局为3.1.2。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout6point0Front

```cangjie
ChLayout6point0Front
```

**功能：** 声道布局为6.0-FRONT。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout6point1

```cangjie
ChLayout6point1
```

**功能：** 声道布局为6.1。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout6point1Back

```cangjie
ChLayout6point1Back
```

**功能：** 声道布局为6.1-BACK。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout6point1Front

```cangjie
ChLayout6point1Front
```

**功能：** 声道布局为6.1-FRONT。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout7point0

```cangjie
ChLayout7point0
```

**功能：** 声道布局为7.0。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout7point0Front

```cangjie
ChLayout7point0Front
```

**功能：** 声道布局为7.0-FRONT。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout7point1

```cangjie
ChLayout7point1
```

**功能：** 声道布局为7.1。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutOctagonal

```cangjie
ChLayoutOctagonal
```

**功能：** 声道布局为OCTAGONAL。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout5point1point2

```cangjie
ChLayout5point1point2
```

**功能：** 声道布局为5.1.2。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout7point1Wide

```cangjie
ChLayout7point1Wide
```

**功能：** 声道布局为7.1-WIDE。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout7point1WideBack

```cangjie
ChLayout7point1WideBack
```

**功能：** 声道布局为7.1-WIDE-BACK。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutAmbOrder2AcnN3d

```cangjie
ChLayoutAmbOrder2AcnN3d
```

**功能：** 声道排序为AcnN3d（根据ITU标准）的二阶HOA文件。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutAmbOrder2AcnSn3d

```cangjie
ChLayoutAmbOrder2AcnSn3d
```

**功能：** 声道排序为AcnSn3d（根据ITU标准）的二阶HOA文件。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutAmbOrder2Fuma

```cangjie
ChLayoutAmbOrder2Fuma
```

**功能：** 声道排序为FUMA（根据ITU标准）的二阶HOA文件。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout5point1point4

```cangjie
ChLayout5point1point4
```

**功能：** 声道布局为5.1.4。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout7point1point2

```cangjie
ChLayout7point1point2
```

**功能：** 声道布局为7.1.2。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout7point1point4

```cangjie
ChLayout7point1point4
```

**功能：** 声道布局为7.1.4。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout10point2

```cangjie
ChLayout10point2
```

**功能：** 声道布局为10.2。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout9point1point4

```cangjie
ChLayout9point1point4
```

**功能：** 声道布局为9.1.4。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayout9point1point6

```cangjie
ChLayout9point1point6
```

**功能：** 声道布局为9.1.6。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutHexadecagonal

```cangjie
ChLayoutHexadecagonal
```

**功能：** 声道布局为HEXADECAGONAL。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutAmbOrder3AcnN3d

```cangjie
ChLayoutAmbOrder3AcnN3d
```

**功能：** 声道排序为AcnN3d（根据ITU标准）的三阶HOA文件。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutAmbOrder3AcnSn3d

```cangjie
ChLayoutAmbOrder3AcnSn3d
```

**功能：** 声道排序为AcnSn3d（根据ITU标准）的三阶HOA文件。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ChLayoutAmbOrder3Fuma

```cangjie
ChLayoutAmbOrder3Fuma
```

**功能：** 声道排序为FUMA（根据ITU标准）的三阶HOA文件。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum AudioConcurrencyMode

```cangjie
public enum AudioConcurrencyMode {
    | ConcurrencyDefault
    | ConcurrencyMixWithOthers
    | ConcurrencyDuckOthers
    | ConcurrencyPauseOthers
    | ...
}
```

**功能：** 表示音频并发模式的枚举。

**扩展：**

- [extend AudioConcurrencyMode <: Equatable\<AudioConcurrencyMode>](#extend-audioconcurrencymode--equatableaudioconcurrencymode)
- [extend AudioConcurrencyMode <: ToString](#extend-audioconcurrencymode--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ConcurrencyDefault

```cangjie
ConcurrencyDefault
```

**功能：** 默认使用系统策略。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ConcurrencyDuckOthers

```cangjie
ConcurrencyDuckOthers
```

**功能：** 压低其他音频的音量。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ConcurrencyMixWithOthers

```cangjie
ConcurrencyMixWithOthers
```

**功能：** 和其他音频并发，即混音。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ConcurrencyPauseOthers

```cangjie
ConcurrencyPauseOthers
```

**功能：** 暂停其他音频。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum AudioDataCallbackResult

```cangjie
public enum AudioDataCallbackResult {
    | Invalid
    | Valid
    | ...
}
```

**功能：** 表示音频数据回调结果的枚举。

**扩展：**

- [extend AudioDataCallbackResult <: Equatable\<AudioDataCallbackResult>](#extend-audiodatacallbackresult--equatableaudiodatacallbackresult)
- [extend AudioDataCallbackResult <: ToString](#extend-audiodatacallbackresult--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Invalid

```cangjie
Invalid
```

**功能：** 表示该回调数据无效。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### Valid

```cangjie
Valid
```

**功能：** 表示该回调数据有效。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum AudioEffectMode

```cangjie
public enum AudioEffectMode {
    | EffectNone
    | EffectDefault
    | ...
}
```

**功能：** 表示音效模式的枚举。

**扩展：**

- [extend AudioEffectMode <: Equatable\<AudioEffectMode>](#extend-audioeffectmode--equatableaudioeffectmode)
- [extend AudioEffectMode <: ToString](#extend-audioeffectmode--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### EffectDefault

```cangjie
EffectDefault
```

**功能：** 默认音效。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### EffectNone

```cangjie
EffectNone
```

**功能：** 关闭音效。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

## enum AudioEncodingType

```cangjie
public enum AudioEncodingType {
    | EncodingTypeInvalid
    | EncodingTypeRaw
    | ...
}
```

**功能：** 表示音频编码类型的枚举。

**扩展：**

- [extend AudioEncodingType <: Equatable\<AudioEncodingType>](#extend-audioencodingtype--equatableaudioencodingtype)
- [extend AudioEncodingType <: ToString](#extend-audioencodingtype--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### EncodingTypeInvalid

```cangjie
EncodingTypeInvalid
```

**功能：** 无效。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### EncodingTypeRaw

```cangjie
EncodingTypeRaw
```

**功能：** PCM编码。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum AudioErrors

```cangjie
public enum AudioErrors {
    | ErrorIllegalState
    | ErrorInvalidParam
    | ErrorNoMemory
    | ErrorStreamLimit
    | ErrorSystem
    | ErrorTimeout
    | ErrorUnsupported
    | ...
}
```

**功能：** 表示音频错误码的枚举。

**扩展：**

- [extend AudioErrors <: Equatable\<AudioErrors>](#extend-audioerrors--equatableaudioerrors)
- [extend AudioErrors <: ToString](#extend-audioerrors--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ErrorIllegalState

```cangjie
ErrorIllegalState
```

**功能：** 状态不支持。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ErrorInvalidParam

```cangjie
ErrorInvalidParam
```

**功能：** 无效入参。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ErrorNoMemory

```cangjie
ErrorNoMemory
```

**功能：** 分配内存失败。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ErrorStreamLimit

```cangjie
ErrorStreamLimit
```

**功能：** 音频流数量达到限制。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ErrorSystem

```cangjie
ErrorSystem
```

**功能：** 系统处理异常。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ErrorTimeout

```cangjie
ErrorTimeout
```

**功能：** 处理超时。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ErrorUnsupported

```cangjie
ErrorUnsupported
```

**功能：** 参数选项不支持。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum AudioPrivacyType

```cangjie
public enum AudioPrivacyType {
    | PrivacyTypePublic
    | PrivacyTypePrivate
    | ...
}
```

**功能：** 表示对应播放音频流是否支持被其他应用录制的枚举。

**扩展：**

- [extend AudioPrivacyType <: Equatable\<AudioPrivacyType>](#extend-audioprivacytype--equatableaudioprivacytype)
- [extend AudioPrivacyType <: ToString](#extend-audioprivacytype--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.PlaybackCapture

**起始版本：** 26.1.0

### PrivacyTypePrivate

```cangjie
PrivacyTypePrivate
```

**功能：** 表示音频流不可以被其他应用录制或屏幕投射。

**系统能力：** SystemCapability.Multimedia.Audio.PlaybackCapture

**起始版本：** 26.1.0

### PrivacyTypePublic

```cangjie
PrivacyTypePublic
```

**功能：** 表示音频流可以被其他应用录制或屏幕投射，不包含隐私类型的流。

**系统能力：** SystemCapability.Multimedia.Audio.PlaybackCapture

**起始版本：** 26.1.0

## enum AudioRendererRate

```cangjie
public enum AudioRendererRate {
    | RenderRateNormal
    | RenderRateDouble
    | RenderRateHalf
    | ...
}
```

**功能：** 表示音频渲染速度的枚举。

**扩展：**

- [extend AudioRendererRate <: Equatable\<AudioRendererRate>](#extend-audiorendererrate--equatableaudiorendererrate)
- [extend AudioRendererRate <: ToString](#extend-audiorendererrate--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### RenderRateDouble

```cangjie
RenderRateDouble
```

**功能：** 2倍速。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### RenderRateHalf

```cangjie
RenderRateHalf
```

**功能：** 0.5倍速。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### RenderRateNormal

```cangjie
RenderRateNormal
```

**功能：** 正常速度。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

## enum AudioRingMode

```cangjie
public enum AudioRingMode {
    | RingerModeSilent
    | RingerModeVibrate
    | RingerModeNormal
    | ...
}
```

**功能：** 表示铃声模式的枚举。

**扩展：**

- [extend AudioRingMode <: Equatable\<AudioRingMode>](#extend-audioringmode--equatableaudioringmode)
- [extend AudioRingMode <: ToString](#extend-audioringmode--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

### RingerModeNormal

```cangjie
RingerModeNormal
```

**功能：** 响铃模式。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

### RingerModeSilent

```cangjie
RingerModeSilent
```

**功能：** 静音模式。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

### RingerModeVibrate

```cangjie
RingerModeVibrate
```

**功能：** 振动模式。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

## enum AudioSampleFormat

```cangjie
public enum AudioSampleFormat {
    | SampleFormatInvalid
    | SampleFormatU8
    | SampleFormatS16le
    | SampleFormatS24le
    | SampleFormatS32le
    | SampleFormatF32le
    | ...
}
```

**功能：** 表示音频采样格式的枚举。

**扩展：**

- [extend AudioSampleFormat <: Equatable\<AudioSampleFormat>](#extend-audiosampleformat--equatableaudiosampleformat)
- [extend AudioSampleFormat <: ToString](#extend-audiosampleformat--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleFormatF32le

```cangjie
SampleFormatF32le
```

**功能：** 带符号的32位浮点数，小尾数。 由于系统限制，该采样格式仅部分设备支持，请根据实际情况使用。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleFormatInvalid

```cangjie
SampleFormatInvalid
```

**功能：** 无效格式。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleFormatS16le

```cangjie
SampleFormatS16le
```

**功能：** 带符号的16位整数，小尾数。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleFormatS24le

```cangjie
SampleFormatS24le
```

**功能：** 带符号的24位整数，小尾数。 由于系统限制，该采样格式仅部分设备支持，请根据实际情况使用。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleFormatS32le

```cangjie
SampleFormatS32le
```

**功能：** 带符号的32位整数，小尾数。 由于系统限制，该采样格式仅部分设备支持，请根据实际情况使用。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleFormatU8

```cangjie
SampleFormatU8
```

**功能：** 无符号8位整数。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum AudioSamplingRate

```cangjie
public enum AudioSamplingRate {
    | SampleRate8000
    | SampleRate11025
    | SampleRate12000
    | SampleRate16000
    | SampleRate22050
    | SampleRate24000
    | SampleRate32000
    | SampleRate44100
    | SampleRate48000
    | SampleRate64000
    | SampleRate88200
    | SampleRate96000
    | SampleRate176400
    | SampleRate192000
    | ...
}
```

**功能：** 表示音频采样率的枚举（具体设备支持的采样率规格会存在差异）。

**扩展：**

- [extend AudioSamplingRate <: Equatable\<AudioSamplingRate>](#extend-audiosamplingrate--equatableaudiosamplingrate)
- [extend AudioSamplingRate <: ToString](#extend-audiosamplingrate--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate11025

```cangjie
SampleRate11025
```

**功能：** 采样率为11025。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate12000

```cangjie
SampleRate12000
```

**功能：** 采样率为12000。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate16000

```cangjie
SampleRate16000
```

**功能：** 采样率为16000。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate176400

```cangjie
SampleRate176400
```

**功能：** 采样率为176400。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate192000

```cangjie
SampleRate192000
```

**功能：** 采样率为192000。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate22050

```cangjie
SampleRate22050
```

**功能：** 采样率为22050。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate24000

```cangjie
SampleRate24000
```

**功能：** 采样率为24000。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate32000

```cangjie
SampleRate32000
```

**功能：** 采样率为32000。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate44100

```cangjie
SampleRate44100
```

**功能：** 采样率为44100。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate48000

```cangjie
SampleRate48000
```

**功能：** 采样率为48000。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate64000

```cangjie
SampleRate64000
```

**功能：** 采样率为64000。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate8000

```cangjie
SampleRate8000
```

**功能：** 采样率为8000。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate88200

```cangjie
SampleRate88200
```

**功能：** 采样率为88200。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SampleRate96000

```cangjie
SampleRate96000
```

**功能：** 采样率为96000。单位为赫兹（Hz）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum AudioScene

```cangjie
public enum AudioScene {
    | AudioSceneDefault
    | AudioSceneRinging
    | AudioScenePhoneCall
    | AudioSceneVoiceChat
    | ...
}
```

**功能：** 表示音频场景的枚举。

**扩展：**

- [extend AudioScene <: Equatable\<AudioScene>](#extend-audioscene--equatableaudioscene)
- [extend AudioScene <: ToString](#extend-audioscene--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

### AudioSceneDefault

```cangjie
AudioSceneDefault
```

**功能：** 默认音频场景。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

### AudioScenePhoneCall

```cangjie
AudioScenePhoneCall
```

**功能：** 电话模式。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

### AudioSceneRinging

```cangjie
AudioSceneRinging
```

**功能：** 响铃模式。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

### AudioSceneVoiceChat

```cangjie
AudioSceneVoiceChat
```

**功能：** 语音聊天模式。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

## enum AudioSessionDeactivatedReason

```cangjie
public enum AudioSessionDeactivatedReason {
    | DeactivatedLowerPriority
    | DeactivatedTimeout
    | ...
}
```

**功能：** 表示音频会话停用原因的枚举。

**扩展：**

- [extend AudioSessionDeactivatedReason <: Equatable\<AudioSessionDeactivatedReason>](#extend-audiosessiondeactivatedreason--equatableaudiosessiondeactivatedreason)
- [extend AudioSessionDeactivatedReason <: ToString](#extend-audiosessiondeactivatedreason--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### DeactivatedLowerPriority

```cangjie
DeactivatedLowerPriority
```

**功能：** 应用焦点被抢占。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### DeactivatedTimeout

```cangjie
DeactivatedTimeout
```

**功能：** 音频会话等待超时。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum AudioState

```cangjie
public enum AudioState {
    | StateInvalid
    | StateNew
    | StatePrepared
    | StateRunning
    | StateStopped
    | StateReleased
    | StatePaused
    | ...
}
```

**功能：** 表示音频状态的枚举。

**扩展：**

- [extend AudioState <: Equatable\<AudioState>](#extend-audiostate--equatableaudiostate)
- [extend AudioState <: ToString](#extend-audiostate--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StateInvalid

```cangjie
StateInvalid
```

**功能：** 无效状态。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StateNew

```cangjie
StateNew
```

**功能：** 创建新实例状态。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StatePaused

```cangjie
StatePaused
```

**功能：** 暂停状态。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StatePrepared

```cangjie
StatePrepared
```

**功能：** 准备状态。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StateReleased

```cangjie
StateReleased
```

**功能：** 释放状态。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StateRunning

```cangjie
StateRunning
```

**功能：** 运行状态。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StateStopped

```cangjie
StateStopped
```

**功能：** 停止状态。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum AudioStreamDeviceChangeReason

```cangjie
public enum AudioStreamDeviceChangeReason {
    | ReasonUnknown
    | ReasonNewDeviceAvailable
    | ReasonOldDeviceUnavailable
    | ReasonOverrode
    | ReasonSessionActivated
    | ReasonStreamPriorityChanged
    | ...
}
```

**功能：** 表示流设备变更原因的枚举。

**扩展：**

- [extend AudioStreamDeviceChangeReason <: Equatable\<AudioStreamDeviceChangeReason>](#extend-audiostreamdevicechangereason--equatableaudiostreamdevicechangereason)
- [extend AudioStreamDeviceChangeReason <: ToString](#extend-audiostreamdevicechangereason--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### ReasonNewDeviceAvailable

```cangjie
ReasonNewDeviceAvailable
```

**功能：** 新设备可用。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### ReasonOldDeviceUnavailable

```cangjie
ReasonOldDeviceUnavailable
```

**功能：** 旧设备不可用。报告此原因时，应考虑暂停音频播放。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### ReasonOverrode

```cangjie
ReasonOverrode
```

**功能：** 强选。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### ReasonSessionActivated

```cangjie
ReasonSessionActivated
```

**功能：** 音频会话已激活。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### ReasonStreamPriorityChanged

```cangjie
ReasonStreamPriorityChanged
```

**功能：** 更高优先级的音频流出现导致的系统设备切换。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### ReasonUnknown

```cangjie
ReasonUnknown
```

**功能：** 未知原因。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

## enum ChannelBlendMode

```cangjie
public enum ChannelBlendMode {
    | ModeDefault
    | ModeBlendLr
    | ModeAllLeft
    | ModeAllRight
    | ...
}
```

**功能：** 表示声道混合模式类型的枚举。

**扩展：**

- [extend ChannelBlendMode <: Equatable\<ChannelBlendMode>](#extend-channelblendmode--equatablechannelblendmode)
- [extend ChannelBlendMode <: ToString](#extend-channelblendmode--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ModeAllLeft

```cangjie
ModeAllLeft
```

**功能：** 从左声道覆盖到右声道混合。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ModeAllRight

```cangjie
ModeAllRight
```

**功能：** 从右声道覆盖到左声道混合。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ModeBlendLr

```cangjie
ModeBlendLr
```

**功能：** 混合左右声道。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### ModeDefault

```cangjie
ModeDefault
```

**功能：** 无声道混合。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum DeviceChangeType

```cangjie
public enum DeviceChangeType {
    | Connect
    | Disconnect
    | ...
}
```

**功能：** 表示设备连接状态变化的枚举。

**扩展：**

- [extend DeviceChangeType <: Equatable\<DeviceChangeType>](#extend-devicechangetype--equatabledevicechangetype)
- [extend DeviceChangeType <: ToString](#extend-devicechangetype--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### Connect

```cangjie
Connect
```

**功能：** 设备连接。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### Disconnect

```cangjie
Disconnect
```

**功能：** 断开设备连接。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

## enum DeviceFlag

```cangjie
public enum DeviceFlag {
    | OutputDevicesFlag
    | InputDevicesFlag
    | AllDevicesFlag
    | ...
}
```

**功能：** 表示音频设备类型的枚举。

**扩展：**

- [extend DeviceFlag <: Equatable\<DeviceFlag>](#extend-deviceflag--equatabledeviceflag)
- [extend DeviceFlag <: ToString](#extend-deviceflag--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### AllDevicesFlag

```cangjie
AllDevicesFlag
```

**功能：** 所有设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### InputDevicesFlag

```cangjie
InputDevicesFlag
```

**功能：** 输入设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### OutputDevicesFlag

```cangjie
OutputDevicesFlag
```

**功能：** 输出设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

## enum DeviceRole

```cangjie
public enum DeviceRole {
    | InputDevice
    | OutputDevice
    | ...
}
```

**功能：** 表示设备角色的枚举。

**扩展：**

- [extend DeviceRole <: Equatable\<DeviceRole>](#extend-devicerole--equatabledevicerole)
- [extend DeviceRole <: ToString](#extend-devicerole--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### InputDevice

```cangjie
InputDevice
```

**功能：** 输入设备角色。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### OutputDevice

```cangjie
OutputDevice
```

**功能：** 输出设备角色。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

## enum DeviceType

```cangjie
public enum DeviceType {
    | Invalid
    | Earpiece
    | Speaker
    | WiredHeadset
    | WiredHeadphones
    | BluetoothSco
    | BluetoothA2dp
    | Mic
    | UsbHeadset
    | DisplayPort
    | RemoteCast
    | UsbDevice
    | Hdmi
    | LineDigital
    | RemoteDaudio
    | HearingAid
    | Nearlink
    | SystemPrivate
    | Default
    | ...
}
```

**功能：** 表示设备类型的枚举。

**扩展：**

- [extend DeviceType <: Equatable\<DeviceType>](#extend-devicetype--equatabledevicetype)
- [extend DeviceType <: ToString](#extend-devicetype--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### BluetoothA2dp

```cangjie
BluetoothA2dp
```

**功能：** 蓝牙设备A2DP（Advanced Audio Distribution Profile）连接。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### BluetoothSco

```cangjie
BluetoothSco
```

**功能：** 蓝牙设备SCO（Synchronous Connection Oriented）连接。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### Default

```cangjie
Default
```

**功能：** 默认设备类型。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### DisplayPort

```cangjie
DisplayPort
```

**功能：** DisplayPort（显示接口，简称DP），用于外接扩展设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### Earpiece

```cangjie
Earpiece
```

**功能：** 听筒。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### Hdmi

```cangjie
Hdmi
```

**功能：** Hdmi设备（例如Hdmi、ARC、eARC等）。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### HearingAid

```cangjie
HearingAid
```

**功能：** 助听器设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### Invalid

```cangjie
Invalid
```

**功能：** 无效设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### LineDigital

```cangjie
LineDigital
```

**功能：** 有线数字设备（例如S/PDIF等）。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### Mic

```cangjie
Mic
```

**功能：** 麦克风。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### Nearlink

```cangjie
Nearlink
```

**功能：** 星闪设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### RemoteCast

```cangjie
RemoteCast
```

**功能：** 音频被系统应用投送到其他的远程设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### RemoteDaudio

```cangjie
RemoteDaudio
```

**功能：** 分布式设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### Speaker

```cangjie
Speaker
```

**功能：** 扬声器。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### SystemPrivate

```cangjie
SystemPrivate
```

**功能：** 系统私有设备（由于该设备在系统中属于私有设备，因此应用程序可以忽略该设备）。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### UsbDevice

```cangjie
UsbDevice
```

**功能：** USB设备（不包含USB耳机）。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### UsbHeadset

```cangjie
UsbHeadset
```

**功能：** USB耳机，带麦克风。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### WiredHeadphones

```cangjie
WiredHeadphones
```

**功能：** 有线耳机，不带麦克风。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### WiredHeadset

```cangjie
WiredHeadset
```

**功能：** 有线耳机，带麦克风。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

## enum DeviceUsage

```cangjie
public enum DeviceUsage {
    | MediaOutputDevices
    | MediaInputDevices
    | AllMediaDevices
    | CallOutputDevices
    | CallInputDevices
    | AllCallDevices
    | ...
}
```

**功能：** 表示音频设备类型的枚举（根据用途分类）。

**扩展：**

- [extend DeviceUsage <: Equatable\<DeviceUsage>](#extend-deviceusage--equatabledeviceusage)
- [extend DeviceUsage <: ToString](#extend-deviceusage--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### AllCallDevices

```cangjie
AllCallDevices
```

**功能：** 所有通话设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### AllMediaDevices

```cangjie
AllMediaDevices
```

**功能：** 所有媒体设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### CallInputDevices

```cangjie
CallInputDevices
```

**功能：** 通话输入设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### CallOutputDevices

```cangjie
CallOutputDevices
```

**功能：** 通话输出设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### MediaInputDevices

```cangjie
MediaInputDevices
```

**功能：** 媒体输入设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

### MediaOutputDevices

```cangjie
MediaOutputDevices
```

**功能：** 媒体输出设备。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

## enum InterruptForceType

```cangjie
public enum InterruptForceType {
    | InterruptForce
    | InterruptShare
    | ...
}
```

**功能：** 当用户监听到音频中断（即收到[InterruptEvent](#class-interruptevent)事件）时，获取此信息。

此类型表示音频打断是否已由系统强制执行。具体操作（如暂停或停止）可从 [InterruptEvent.hintType](#prop-hinttype) 读取，取值参见 [InterruptHint](#enum-interrupthint)。

**扩展：**

- [extend InterruptForceType <: Equatable\<InterruptForceType>](#extend-interruptforcetype--equatableinterruptforcetype)
- [extend InterruptForceType <: ToString](#extend-interruptforcetype--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### InterruptForce

```cangjie
InterruptForce
```

**功能：** 强制打断类型，即具体操作已由系统强制执行。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### InterruptShare

```cangjie
InterruptShare
```

**功能：** 共享打断类型，即系统不执行具体操作，通过[InterruptHint](#enum-interrupthint)建议并提示应用操作，应用可自行决策下一步处理方式。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

## enum InterruptHint

```cangjie
public enum InterruptHint {
    | InterruptHintNone
    | InterruptHintResume
    | InterruptHintPause
    | InterruptHintStop
    | InterruptHintDuck
    | InterruptHintUnduck
    | ...
}
```

**功能：** 当用户监听到音频中断事件（即收到[InterruptEvent](#class-interruptevent)事件）时，获取此信息。

此类型表示根据焦点策略，对音频流执行的具体操作（如暂停、调整音量等）。

可通过 [InterruptEvent.forceType](#prop-forcetype) 判断该操作是否已由系统强制执行，取值参见 [InterruptForceType](#enum-interruptforcetype)。

**扩展：**

- [extend InterruptHint <: Equatable\<InterruptHint>](#extend-interrupthint--equatableinterrupthint)
- [extend InterruptHint <: ToString](#extend-interrupthint--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### InterruptHintDuck

```cangjie
InterruptHintDuck
```

**功能：** 提示音频躲避开始，降低音量播放。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### InterruptHintNone

```cangjie
InterruptHintNone
```

**功能：** 无提示。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### InterruptHintPause

```cangjie
InterruptHintPause
```

**功能：** 提示音频暂停，暂时失去音频焦点。 待焦点可用时，会收到InterruptHintResume事件。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### InterruptHintResume

```cangjie
InterruptHintResume
```

**功能：** 提示音频恢复，应用可主动触发开始渲染或开始采集的相关操作。 此操作无法由系统强制执行，其对应的[InterruptForceType](#enum-interruptforcetype)一定为InterruptShare类型。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### InterruptHintStop

```cangjie
InterruptHintStop
```

**功能：** 提示音频停止，彻底失去音频焦点。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### InterruptHintUnduck

```cangjie
InterruptHintUnduck
```

**功能：** 提示音频躲避结束，恢复音量播放。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

## enum InterruptMode

```cangjie
public enum InterruptMode {
    | ShareMode
    | IndependentMode
    | ...
}
```

**功能：** 表示焦点模式的枚举。

**扩展：**

- [extend InterruptMode <: Equatable\<InterruptMode>](#extend-interruptmode--equatableinterruptmode)
- [extend InterruptMode <: ToString](#extend-interruptmode--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

### IndependentMode

```cangjie
IndependentMode
```

**功能：** 独立焦点模式。

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

### ShareMode

```cangjie
ShareMode
```

**功能：** 共享焦点模式。

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

## enum InterruptType

```cangjie
public enum InterruptType {
    | InterruptTypeBegin
    | InterruptTypeEnd
    | ...
}
```

**功能：** 表示中断类型的枚举。

**扩展：**

- [extend InterruptType <: Equatable\<InterruptType>](#extend-interrupttype--equatableinterrupttype)
- [extend InterruptType <: ToString](#extend-interrupttype--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### InterruptTypeBegin

```cangjie
InterruptTypeBegin
```

**功能：** 音频播放中断事件开始。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

### InterruptTypeEnd

```cangjie
InterruptTypeEnd
```

**功能：** 音频播放中断事件结束。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

## enum SourceType

```cangjie
public enum SourceType {
    | SourceTypeInvalid
    | SourceTypeMic
    | SourceTypeVoiceRecognition
    | SourceTypeVoiceCommunication
    | SourceTypeVoiceMessage
    | SourceTypeCamcorder
    | ...
}
```

**功能：** 表示录制音频流类型的枚举。

**扩展：**

- [extend SourceType <: Equatable\<SourceType>](#extend-sourcetype--equatablesourcetype)
- [extend SourceType <: ToString](#extend-sourcetype--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SourceTypeCamcorder

```cangjie
SourceTypeCamcorder
```

**功能：** 录像的音频源。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SourceTypeInvalid

```cangjie
SourceTypeInvalid
```

**功能：** 无效的音频源。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SourceTypeMic

```cangjie
SourceTypeMic
```

**功能：** Mic音频源。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SourceTypeVoiceCommunication

```cangjie
SourceTypeVoiceCommunication
```

**功能：** 语音通话场景的音频源。该流类型启动录音时，会触发开启3A算法。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SourceTypeVoiceMessage

```cangjie
SourceTypeVoiceMessage
```

**功能：** 短语音消息的音频源。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### SourceTypeVoiceRecognition

```cangjie
SourceTypeVoiceRecognition
```

**功能：** 语音识别源。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## enum StreamUsage

```cangjie
public enum StreamUsage {
    | StreamUsageUnknown
    | StreamUsageMusic
    | StreamUsageVoiceCommunication
    | StreamUsageVoiceAssistant
    | StreamUsageAlarm
    | StreamUsageVoiceMessage
    | StreamUsageRingtone
    | StreamUsageNotification
    | StreamUsageAccessibility
    | StreamUsageMovie
    | StreamUsageGame
    | StreamUsageAudiobook
    | StreamUsageNavigation
    | StreamUsageVideoCommunication
    | ...
}
```

**功能：** 表示播放音频流类型的枚举。

**扩展：**

- [extend StreamUsage <: Equatable\<StreamUsage>](#extend-streamusage--equatablestreamusage)
- [extend StreamUsage <: ToString](#extend-streamusage--tostring)

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageAccessibility

```cangjie
StreamUsageAccessibility
```

**功能：** 无障碍。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageAlarm

```cangjie
StreamUsageAlarm
```

**功能：** 闹钟。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageAudiobook

```cangjie
StreamUsageAudiobook
```

**功能：** 有声读物（包括听书、相声、评书）、听新闻、播客等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageGame

```cangjie
StreamUsageGame
```

**功能：** 游戏。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageMovie

```cangjie
StreamUsageMovie
```

**功能：** 电影或视频。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageMusic

```cangjie
StreamUsageMusic
```

**功能：** 音乐。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageNavigation

```cangjie
StreamUsageNavigation
```

**功能：** 导航。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageNotification

```cangjie
StreamUsageNotification
```

**功能：** 通知音。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageRingtone

```cangjie
StreamUsageRingtone
```

**功能：** 铃声。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageUnknown

```cangjie
StreamUsageUnknown
```

**功能：** 未知类型。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageVideoCommunication

```cangjie
StreamUsageVideoCommunication
```

**功能：** VoIP视频通话（该流类型起播时，会触发开启3A算法）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageVoiceAssistant

```cangjie
StreamUsageVoiceAssistant
```

**功能：** 语音播报。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageVoiceCommunication

```cangjie
StreamUsageVoiceCommunication
```

**功能：** VoIP语音通话（该流类型起播时，会触发开启3A算法）。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

### StreamUsageVoiceMessage

```cangjie
StreamUsageVoiceMessage
```

**功能：** 语音消息。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

## type AudioCapturerChangeInfoArray

```cangjie
public type AudioCapturerChangeInfoArray = Array<AudioCapturerChangeInfo>
```

**功能：** 数组类型，AudioCapturerChangeInfo数组，只读。

**类型：** Array\<[AudioCapturerChangeInfo](#class-audiocapturerchangeinfo)>

## type AudioDeviceDescriptors

```cangjie
public type AudioDeviceDescriptors = Array<AudioDeviceDescriptor>
```

**功能：** 设备属性数组类型，为[AudioDeviceDescriptor](#class-audiodevicedescriptor)的数组，只读。

**类型：** Array\<[AudioDeviceDescriptor](#class-audiodevicedescriptor)>

## type AudioEffectInfoArray

```cangjie
public type AudioEffectInfoArray = Array<AudioEffectMode>
```

**功能：** ContentType和StreamUsage组合场景下的音效模式数组类型，[AudioEffectMode](#enum-audioeffectmode)数组，只读。

**类型：** Array\<[AudioEffectMode](#enum-audioeffectmode)>

## type AudioRendererChangeInfoArray

```cangjie
public type AudioRendererChangeInfoArray = Array<AudioRendererChangeInfo>
```

**功能：** 数组类型，AudioRendererChangeInfo数组，只读。

**类型：** Array\<[AudioRendererChangeInfo](#class-audiorendererchangeinfo)>

## type AudioRendererWriteDataCallback

```cangjie
public type AudioRendererWriteDataCallback = Callback1ArgumentWithReturn<ArrayBuffer, ?AudioDataCallbackResult>
```

**功能：** 回调函数类型，用于音频渲染器的数据写入，回调函数结束后，音频服务会把data指向的数据放入队列里等待播放，因此请勿在回调外再次更改data指向的数据，且务必保证往data填满待播放数据，否则会导致音频播放出现杂音。

**类型：** Callback1ArgumentWithReturn\<[ArrayBuffer](../arkinterop/cj-api-array_buffer.md#class-arraybuffer), ?[AudioDataCallbackResult](#enum-audiodatacallbackresult)>

## extend AudioChannel <: Equatable\<AudioChannel>

```cangjie
extend AudioChannel <: Equatable<AudioChannel>
```

**功能：** 为 AudioChannel 类型扩展 Equatable\<AudioChannel> 接口，支持相等比较。

**被扩展类型：**

- [AudioChannel](#enum-audiochannel)

**扩展接口：**

- Equatable\<[AudioChannel](#enum-audiochannel)>

### func ==(AudioChannel)

```cangjie
public operator func ==(other: AudioChannel): Bool
```

**功能：** 判断两个 AudioChannel 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioChannel](#enum-audiochannel) | 是 | - | 需要比较的AudioChannel对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioChannel 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioChannel
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioChannel, other: AudioChannel) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioChannel)

```cangjie
public operator func !=(other: AudioChannel): Bool
```

**功能：** 判断两个 AudioChannel 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioChannel](#enum-audiochannel) | 是 | - | 需要比较的AudioChannel对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioChannel 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioChannel
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioChannel, other: AudioChannel) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioChannel <: ToString

```cangjie
extend AudioChannel <: ToString
```

**功能：** 为 AudioChannel 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioChannel](#enum-audiochannel)

**扩展接口：**

- [ToString](#extend-audiochannel--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioChannel
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioChannel) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioChannelLayout <: Equatable\<AudioChannelLayout>

```cangjie
extend AudioChannelLayout <: Equatable<AudioChannelLayout>
```

**功能：** 为 AudioChannelLayout 类型扩展 Equatable\<AudioChannelLayout> 接口，支持相等比较。

**被扩展类型：**

- [AudioChannelLayout](#enum-audiochannellayout)

**扩展接口：**

- Equatable\<[AudioChannelLayout](#enum-audiochannellayout)>

### func ==(AudioChannelLayout)

```cangjie
public operator func ==(other: AudioChannelLayout): Bool
```

**功能：** 判断两个 AudioChannelLayout 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioChannelLayout](#enum-audiochannellayout) | 是 | - | 需要比较的AudioChannelLayout对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioChannelLayout 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioChannelLayout
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioChannelLayout, other: AudioChannelLayout) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioChannelLayout)

```cangjie
public operator func !=(other: AudioChannelLayout): Bool
```

**功能：** 判断两个 AudioChannelLayout 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioChannelLayout](#enum-audiochannellayout) | 是 | - | 需要比较的AudioChannelLayout对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioChannelLayout 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioChannelLayout
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioChannelLayout, other: AudioChannelLayout) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioChannelLayout <: ToString

```cangjie
extend AudioChannelLayout <: ToString
```

**功能：** 为 AudioChannelLayout 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioChannelLayout](#enum-audiochannellayout)

**扩展接口：**

- [ToString](#extend-audiochannellayout--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioChannelLayout
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioChannelLayout) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioConcurrencyMode <: Equatable\<AudioConcurrencyMode>

```cangjie
extend AudioConcurrencyMode <: Equatable<AudioConcurrencyMode>
```

**功能：** 为 AudioConcurrencyMode 类型扩展 Equatable\<AudioConcurrencyMode> 接口，支持相等比较。

**被扩展类型：**

- [AudioConcurrencyMode](#enum-audioconcurrencymode)

**扩展接口：**

- Equatable\<[AudioConcurrencyMode](#enum-audioconcurrencymode)>

### func ==(AudioConcurrencyMode)

```cangjie
public operator func ==(other: AudioConcurrencyMode): Bool
```

**功能：** 判断两个 AudioConcurrencyMode 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioConcurrencyMode](#enum-audioconcurrencymode) | 是 | - | 需要比较的AudioConcurrencyMode对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioConcurrencyMode 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioConcurrencyMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioConcurrencyMode, other: AudioConcurrencyMode) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioConcurrencyMode)

```cangjie
public operator func !=(other: AudioConcurrencyMode): Bool
```

**功能：** 判断两个 AudioConcurrencyMode 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioConcurrencyMode](#enum-audioconcurrencymode) | 是 | - | 需要比较的AudioConcurrencyMode对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioConcurrencyMode 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioConcurrencyMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioConcurrencyMode, other: AudioConcurrencyMode) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioConcurrencyMode <: ToString

```cangjie
extend AudioConcurrencyMode <: ToString
```

**功能：** 为 AudioConcurrencyMode 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioConcurrencyMode](#enum-audioconcurrencymode)

**扩展接口：**

- [ToString](#extend-audioconcurrencymode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioConcurrencyMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioConcurrencyMode) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioDataCallbackResult <: Equatable\<AudioDataCallbackResult>

```cangjie
extend AudioDataCallbackResult <: Equatable<AudioDataCallbackResult>
```

**功能：** 为 AudioDataCallbackResult 类型扩展 Equatable\<AudioDataCallbackResult> 接口，支持相等比较。

**被扩展类型：**

- [AudioDataCallbackResult](#enum-audiodatacallbackresult)

**扩展接口：**

- Equatable\<[AudioDataCallbackResult](#enum-audiodatacallbackresult)>

### func ==(AudioDataCallbackResult)

```cangjie
public operator func ==(other: AudioDataCallbackResult): Bool
```

**功能：** 判断两个 AudioDataCallbackResult 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioDataCallbackResult](#enum-audiodatacallbackresult) | 是 | - | 需要比较的AudioDataCallbackResult对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioDataCallbackResult 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioDataCallbackResult
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioDataCallbackResult, other: AudioDataCallbackResult) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioDataCallbackResult)

```cangjie
public operator func !=(other: AudioDataCallbackResult): Bool
```

**功能：** 判断两个 AudioDataCallbackResult 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioDataCallbackResult](#enum-audiodatacallbackresult) | 是 | - | 需要比较的AudioDataCallbackResult对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioDataCallbackResult 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioDataCallbackResult
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioDataCallbackResult, other: AudioDataCallbackResult) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioDataCallbackResult <: ToString

```cangjie
extend AudioDataCallbackResult <: ToString
```

**功能：** 为 AudioDataCallbackResult 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioDataCallbackResult](#enum-audiodatacallbackresult)

**扩展接口：**

- [ToString](#extend-audiodatacallbackresult--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioDataCallbackResult
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioDataCallbackResult) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioEffectMode <: Equatable\<AudioEffectMode>

```cangjie
extend AudioEffectMode <: Equatable<AudioEffectMode>
```

**功能：** 为 AudioEffectMode 类型扩展 Equatable\<AudioEffectMode> 接口，支持相等比较。

**被扩展类型：**

- [AudioEffectMode](#enum-audioeffectmode)

**扩展接口：**

- Equatable\<[AudioEffectMode](#enum-audioeffectmode)>

### func ==(AudioEffectMode)

```cangjie
public operator func ==(other: AudioEffectMode): Bool
```

**功能：** 判断两个 AudioEffectMode 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioEffectMode](#enum-audioeffectmode) | 是 | - | 需要比较的AudioEffectMode对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioEffectMode 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioEffectMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioEffectMode, other: AudioEffectMode) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioEffectMode)

```cangjie
public operator func !=(other: AudioEffectMode): Bool
```

**功能：** 判断两个 AudioEffectMode 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioEffectMode](#enum-audioeffectmode) | 是 | - | 需要比较的AudioEffectMode对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioEffectMode 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioEffectMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioEffectMode, other: AudioEffectMode) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioEffectMode <: ToString

```cangjie
extend AudioEffectMode <: ToString
```

**功能：** 为 AudioEffectMode 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioEffectMode](#enum-audioeffectmode)

**扩展接口：**

- [ToString](#extend-audioeffectmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioEffectMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioEffectMode) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioEncodingType <: Equatable\<AudioEncodingType>

```cangjie
extend AudioEncodingType <: Equatable<AudioEncodingType>
```

**功能：** 为 AudioEncodingType 类型扩展 Equatable\<AudioEncodingType> 接口，支持相等比较。

**被扩展类型：**

- [AudioEncodingType](#enum-audioencodingtype)

**扩展接口：**

- Equatable\<[AudioEncodingType](#enum-audioencodingtype)>

### func ==(AudioEncodingType)

```cangjie
public operator func ==(other: AudioEncodingType): Bool
```

**功能：** 判断两个 AudioEncodingType 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioEncodingType](#enum-audioencodingtype) | 是 | - | 需要比较的AudioEncodingType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioEncodingType 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioEncodingType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioEncodingType, other: AudioEncodingType) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioEncodingType)

```cangjie
public operator func !=(other: AudioEncodingType): Bool
```

**功能：** 判断两个 AudioEncodingType 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioEncodingType](#enum-audioencodingtype) | 是 | - | 需要比较的AudioEncodingType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioEncodingType 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioEncodingType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioEncodingType, other: AudioEncodingType) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioEncodingType <: ToString

```cangjie
extend AudioEncodingType <: ToString
```

**功能：** 为 AudioEncodingType 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioEncodingType](#enum-audioencodingtype)

**扩展接口：**

- [ToString](#extend-audioencodingtype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioEncodingType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioEncodingType) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioErrors <: Equatable\<AudioErrors>

```cangjie
extend AudioErrors <: Equatable<AudioErrors>
```

**功能：** 为 AudioErrors 类型扩展 Equatable\<AudioErrors> 接口，支持相等比较。

**被扩展类型：**

- [AudioErrors](#enum-audioerrors)

**扩展接口：**

- Equatable\<[AudioErrors](#enum-audioerrors)>

### func ==(AudioErrors)

```cangjie
public operator func ==(other: AudioErrors): Bool
```

**功能：** 判断两个 AudioErrors 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioErrors](#enum-audioerrors) | 是 | - | 需要比较的AudioErrors对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioErrors 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioErrors
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioErrors, other: AudioErrors) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioErrors)

```cangjie
public operator func !=(other: AudioErrors): Bool
```

**功能：** 判断两个 AudioErrors 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioErrors](#enum-audioerrors) | 是 | - | 需要比较的AudioErrors对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioErrors 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioErrors
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioErrors, other: AudioErrors) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioErrors <: ToString

```cangjie
extend AudioErrors <: ToString
```

**功能：** 为 AudioErrors 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioErrors](#enum-audioerrors)

**扩展接口：**

- [ToString](#extend-audioerrors--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioErrors
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioErrors) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioPrivacyType <: Equatable\<AudioPrivacyType>

```cangjie
extend AudioPrivacyType <: Equatable<AudioPrivacyType>
```

**功能：** 为 AudioPrivacyType 类型扩展 Equatable\<AudioPrivacyType> 接口，支持相等比较。

**被扩展类型：**

- [AudioPrivacyType](#enum-audioprivacytype)

**扩展接口：**

- Equatable\<[AudioPrivacyType](#enum-audioprivacytype)>

### func ==(AudioPrivacyType)

```cangjie
public operator func ==(other: AudioPrivacyType): Bool
```

**功能：** 判断两个 AudioPrivacyType 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.PlaybackCapture

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioPrivacyType](#enum-audioprivacytype) | 是 | - | 需要比较的AudioPrivacyType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioPrivacyType 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioPrivacyType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioPrivacyType, other: AudioPrivacyType) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioPrivacyType)

```cangjie
public operator func !=(other: AudioPrivacyType): Bool
```

**功能：** 判断两个 AudioPrivacyType 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.PlaybackCapture

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioPrivacyType](#enum-audioprivacytype) | 是 | - | 需要比较的AudioPrivacyType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioPrivacyType 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioPrivacyType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioPrivacyType, other: AudioPrivacyType) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioPrivacyType <: ToString

```cangjie
extend AudioPrivacyType <: ToString
```

**功能：** 为 AudioPrivacyType 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioPrivacyType](#enum-audioprivacytype)

**扩展接口：**

- [ToString](#extend-audioprivacytype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.PlaybackCapture

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioPrivacyType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioPrivacyType) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioRendererRate <: Equatable\<AudioRendererRate>

```cangjie
extend AudioRendererRate <: Equatable<AudioRendererRate>
```

**功能：** 为 AudioRendererRate 类型扩展 Equatable\<AudioRendererRate> 接口，支持相等比较。

**被扩展类型：**

- [AudioRendererRate](#enum-audiorendererrate)

**扩展接口：**

- Equatable\<[AudioRendererRate](#enum-audiorendererrate)>

### func ==(AudioRendererRate)

```cangjie
public operator func ==(other: AudioRendererRate): Bool
```

**功能：** 判断两个 AudioRendererRate 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioRendererRate](#enum-audiorendererrate) | 是 | - | 需要比较的AudioRendererRate对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioRendererRate 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRendererRate
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioRendererRate, other: AudioRendererRate) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioRendererRate)

```cangjie
public operator func !=(other: AudioRendererRate): Bool
```

**功能：** 判断两个 AudioRendererRate 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioRendererRate](#enum-audiorendererrate) | 是 | - | 需要比较的AudioRendererRate对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioRendererRate 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRendererRate
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioRendererRate, other: AudioRendererRate) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioRendererRate <: ToString

```cangjie
extend AudioRendererRate <: ToString
```

**功能：** 为 AudioRendererRate 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioRendererRate](#enum-audiorendererrate)

**扩展接口：**

- [ToString](#extend-audiorendererrate--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRendererRate
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioRendererRate) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioRingMode <: Equatable\<AudioRingMode>

```cangjie
extend AudioRingMode <: Equatable<AudioRingMode>
```

**功能：** 为 AudioRingMode 类型扩展 Equatable\<AudioRingMode> 接口，支持相等比较。

**被扩展类型：**

- [AudioRingMode](#enum-audioringmode)

**扩展接口：**

- Equatable\<[AudioRingMode](#enum-audioringmode)>

### func ==(AudioRingMode)

```cangjie
public operator func ==(other: AudioRingMode): Bool
```

**功能：** 判断两个 AudioRingMode 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioRingMode](#enum-audioringmode) | 是 | - | 需要比较的AudioRingMode对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioRingMode 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRingMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioRingMode, other: AudioRingMode) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioRingMode)

```cangjie
public operator func !=(other: AudioRingMode): Bool
```

**功能：** 判断两个 AudioRingMode 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioRingMode](#enum-audioringmode) | 是 | - | 需要比较的AudioRingMode对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioRingMode 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRingMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioRingMode, other: AudioRingMode) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioRingMode <: ToString

```cangjie
extend AudioRingMode <: ToString
```

**功能：** 为 AudioRingMode 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioRingMode](#enum-audioringmode)

**扩展接口：**

- [ToString](#extend-audioringmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRingMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioRingMode) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioSampleFormat <: Equatable\<AudioSampleFormat>

```cangjie
extend AudioSampleFormat <: Equatable<AudioSampleFormat>
```

**功能：** 为 AudioSampleFormat 类型扩展 Equatable\<AudioSampleFormat> 接口，支持相等比较。

**被扩展类型：**

- [AudioSampleFormat](#enum-audiosampleformat)

**扩展接口：**

- Equatable\<[AudioSampleFormat](#enum-audiosampleformat)>

### func ==(AudioSampleFormat)

```cangjie
public operator func ==(other: AudioSampleFormat): Bool
```

**功能：** 判断两个 AudioSampleFormat 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioSampleFormat](#enum-audiosampleformat) | 是 | - | 需要比较的AudioSampleFormat对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioSampleFormat 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSampleFormat
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioSampleFormat, other: AudioSampleFormat) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioSampleFormat)

```cangjie
public operator func !=(other: AudioSampleFormat): Bool
```

**功能：** 判断两个 AudioSampleFormat 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioSampleFormat](#enum-audiosampleformat) | 是 | - | 需要比较的AudioSampleFormat对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioSampleFormat 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSampleFormat
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioSampleFormat, other: AudioSampleFormat) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioSampleFormat <: ToString

```cangjie
extend AudioSampleFormat <: ToString
```

**功能：** 为 AudioSampleFormat 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioSampleFormat](#enum-audiosampleformat)

**扩展接口：**

- [ToString](#extend-audiosampleformat--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSampleFormat
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioSampleFormat) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioSamplingRate <: Equatable\<AudioSamplingRate>

```cangjie
extend AudioSamplingRate <: Equatable<AudioSamplingRate>
```

**功能：** 为 AudioSamplingRate 类型扩展 Equatable\<AudioSamplingRate> 接口，支持相等比较。

**被扩展类型：**

- [AudioSamplingRate](#enum-audiosamplingrate)

**扩展接口：**

- Equatable\<[AudioSamplingRate](#enum-audiosamplingrate)>

### func ==(AudioSamplingRate)

```cangjie
public operator func ==(other: AudioSamplingRate): Bool
```

**功能：** 判断两个 AudioSamplingRate 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioSamplingRate](#enum-audiosamplingrate) | 是 | - | 需要比较的AudioSamplingRate对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioSamplingRate 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSamplingRate
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioSamplingRate, other: AudioSamplingRate) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioSamplingRate)

```cangjie
public operator func !=(other: AudioSamplingRate): Bool
```

**功能：** 判断两个 AudioSamplingRate 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioSamplingRate](#enum-audiosamplingrate) | 是 | - | 需要比较的AudioSamplingRate对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioSamplingRate 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSamplingRate
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioSamplingRate, other: AudioSamplingRate) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioSamplingRate <: ToString

```cangjie
extend AudioSamplingRate <: ToString
```

**功能：** 为 AudioSamplingRate 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioSamplingRate](#enum-audiosamplingrate)

**扩展接口：**

- [ToString](#extend-audiosamplingrate--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSamplingRate
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioSamplingRate) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioScene <: Equatable\<AudioScene>

```cangjie
extend AudioScene <: Equatable<AudioScene>
```

**功能：** 为 AudioScene 类型扩展 Equatable\<AudioScene> 接口，支持相等比较。

**被扩展类型：**

- [AudioScene](#enum-audioscene)

**扩展接口：**

- Equatable\<[AudioScene](#enum-audioscene)>

### func ==(AudioScene)

```cangjie
public operator func ==(other: AudioScene): Bool
```

**功能：** 判断两个 AudioScene 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioScene](#enum-audioscene) | 是 | - | 需要比较的AudioScene对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioScene 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioScene
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioScene, other: AudioScene) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioScene)

```cangjie
public operator func !=(other: AudioScene): Bool
```

**功能：** 判断两个 AudioScene 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioScene](#enum-audioscene) | 是 | - | 需要比较的AudioScene对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioScene 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioScene
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioScene, other: AudioScene) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioScene <: ToString

```cangjie
extend AudioScene <: ToString
```

**功能：** 为 AudioScene 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioScene](#enum-audioscene)

**扩展接口：**

- [ToString](#extend-audioscene--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Communication

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioScene
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioScene) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioSessionDeactivatedReason <: Equatable\<AudioSessionDeactivatedReason>

```cangjie
extend AudioSessionDeactivatedReason <: Equatable<AudioSessionDeactivatedReason>
```

**功能：** 为 AudioSessionDeactivatedReason 类型扩展 Equatable\<AudioSessionDeactivatedReason> 接口，支持相等比较。

**被扩展类型：**

- [AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason)

**扩展接口：**

- Equatable\<[AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason)>

### func ==(AudioSessionDeactivatedReason)

```cangjie
public operator func ==(other: AudioSessionDeactivatedReason): Bool
```

**功能：** 判断两个 AudioSessionDeactivatedReason 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason) | 是 | - | 需要比较的AudioSessionDeactivatedReason对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioSessionDeactivatedReason 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSessionDeactivatedReason
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioSessionDeactivatedReason, other: AudioSessionDeactivatedReason) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioSessionDeactivatedReason)

```cangjie
public operator func !=(other: AudioSessionDeactivatedReason): Bool
```

**功能：** 判断两个 AudioSessionDeactivatedReason 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason) | 是 | - | 需要比较的AudioSessionDeactivatedReason对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioSessionDeactivatedReason 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSessionDeactivatedReason
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioSessionDeactivatedReason, other: AudioSessionDeactivatedReason) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioSessionDeactivatedReason <: ToString

```cangjie
extend AudioSessionDeactivatedReason <: ToString
```

**功能：** 为 AudioSessionDeactivatedReason 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason)

**扩展接口：**

- [ToString](#extend-audiosessiondeactivatedreason--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioSessionDeactivatedReason
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioSessionDeactivatedReason) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioState <: Equatable\<AudioState>

```cangjie
extend AudioState <: Equatable<AudioState>
```

**功能：** 为 AudioState 类型扩展 Equatable\<AudioState> 接口，支持相等比较。

**被扩展类型：**

- [AudioState](#enum-audiostate)

**扩展接口：**

- Equatable\<[AudioState](#enum-audiostate)>

### func ==(AudioState)

```cangjie
public operator func ==(other: AudioState): Bool
```

**功能：** 判断两个 AudioState 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioState](#enum-audiostate) | 是 | - | 需要比较的AudioState对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioState 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioState
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioState, other: AudioState) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioState)

```cangjie
public operator func !=(other: AudioState): Bool
```

**功能：** 判断两个 AudioState 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioState](#enum-audiostate) | 是 | - | 需要比较的AudioState对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioState 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioState
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioState, other: AudioState) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioState <: ToString

```cangjie
extend AudioState <: ToString
```

**功能：** 为 AudioState 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioState](#enum-audiostate)

**扩展接口：**

- [ToString](#extend-audiostate--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioState
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioState) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioStreamDeviceChangeReason <: Equatable\<AudioStreamDeviceChangeReason>

```cangjie
extend AudioStreamDeviceChangeReason <: Equatable<AudioStreamDeviceChangeReason>
```

**功能：** 为 AudioStreamDeviceChangeReason 类型扩展 Equatable\<AudioStreamDeviceChangeReason> 接口，支持相等比较。

**被扩展类型：**

- [AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason)

**扩展接口：**

- Equatable\<[AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason)>

### func ==(AudioStreamDeviceChangeReason)

```cangjie
public operator func ==(other: AudioStreamDeviceChangeReason): Bool
```

**功能：** 判断两个 AudioStreamDeviceChangeReason 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason) | 是 | - | 需要比较的AudioStreamDeviceChangeReason对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioStreamDeviceChangeReason 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioStreamDeviceChangeReason
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioStreamDeviceChangeReason, other: AudioStreamDeviceChangeReason) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(AudioStreamDeviceChangeReason)

```cangjie
public operator func !=(other: AudioStreamDeviceChangeReason): Bool
```

**功能：** 判断两个 AudioStreamDeviceChangeReason 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason) | 是 | - | 需要比较的AudioStreamDeviceChangeReason对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 AudioStreamDeviceChangeReason 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioStreamDeviceChangeReason
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioStreamDeviceChangeReason, other: AudioStreamDeviceChangeReason) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend AudioStreamDeviceChangeReason <: ToString

```cangjie
extend AudioStreamDeviceChangeReason <: ToString
```

**功能：** 为 AudioStreamDeviceChangeReason 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason)

**扩展接口：**

- [ToString](#extend-audiostreamdevicechangereason--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioStreamDeviceChangeReason
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: AudioStreamDeviceChangeReason) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend ChannelBlendMode <: Equatable\<ChannelBlendMode>

```cangjie
extend ChannelBlendMode <: Equatable<ChannelBlendMode>
```

**功能：** 为 ChannelBlendMode 类型扩展 Equatable\<ChannelBlendMode> 接口，支持相等比较。

**被扩展类型：**

- [ChannelBlendMode](#enum-channelblendmode)

**扩展接口：**

- Equatable\<[ChannelBlendMode](#enum-channelblendmode)>

### func ==(ChannelBlendMode)

```cangjie
public operator func ==(other: ChannelBlendMode): Bool
```

**功能：** 判断两个 ChannelBlendMode 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [ChannelBlendMode](#enum-channelblendmode) | 是 | - | 需要比较的ChannelBlendMode对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 ChannelBlendMode 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.ChannelBlendMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: ChannelBlendMode, other: ChannelBlendMode) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(ChannelBlendMode)

```cangjie
public operator func !=(other: ChannelBlendMode): Bool
```

**功能：** 判断两个 ChannelBlendMode 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [ChannelBlendMode](#enum-channelblendmode) | 是 | - | 需要比较的ChannelBlendMode对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 ChannelBlendMode 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.ChannelBlendMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: ChannelBlendMode, other: ChannelBlendMode) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend ChannelBlendMode <: ToString

```cangjie
extend ChannelBlendMode <: ToString
```

**功能：** 为 ChannelBlendMode 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [ChannelBlendMode](#enum-channelblendmode)

**扩展接口：**

- [ToString](#extend-channelblendmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.ChannelBlendMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: ChannelBlendMode) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend DeviceChangeType <: Equatable\<DeviceChangeType>

```cangjie
extend DeviceChangeType <: Equatable<DeviceChangeType>
```

**功能：** 为 DeviceChangeType 类型扩展 Equatable\<DeviceChangeType> 接口，支持相等比较。

**被扩展类型：**

- [DeviceChangeType](#enum-devicechangetype)

**扩展接口：**

- Equatable\<[DeviceChangeType](#enum-devicechangetype)>

### func ==(DeviceChangeType)

```cangjie
public operator func ==(other: DeviceChangeType): Bool
```

**功能：** 判断两个 DeviceChangeType 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [DeviceChangeType](#enum-devicechangetype) | 是 | - | 需要比较的DeviceChangeType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 DeviceChangeType 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceChangeType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceChangeType, other: DeviceChangeType) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(DeviceChangeType)

```cangjie
public operator func !=(other: DeviceChangeType): Bool
```

**功能：** 判断两个 DeviceChangeType 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [DeviceChangeType](#enum-devicechangetype) | 是 | - | 需要比较的DeviceChangeType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 DeviceChangeType 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceChangeType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceChangeType, other: DeviceChangeType) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend DeviceChangeType <: ToString

```cangjie
extend DeviceChangeType <: ToString
```

**功能：** 为 DeviceChangeType 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [DeviceChangeType](#enum-devicechangetype)

**扩展接口：**

- [ToString](#extend-devicechangetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceChangeType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceChangeType) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend DeviceFlag <: Equatable\<DeviceFlag>

```cangjie
extend DeviceFlag <: Equatable<DeviceFlag>
```

**功能：** 为 DeviceFlag 类型扩展 Equatable\<DeviceFlag> 接口，支持相等比较。

**被扩展类型：**

- [DeviceFlag](#enum-deviceflag)

**扩展接口：**

- Equatable\<[DeviceFlag](#enum-deviceflag)>

### func ==(DeviceFlag)

```cangjie
public operator func ==(other: DeviceFlag): Bool
```

**功能：** 判断两个 DeviceFlag 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [DeviceFlag](#enum-deviceflag) | 是 | - | 需要比较的DeviceFlag对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 DeviceFlag 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceFlag
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceFlag, other: DeviceFlag) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(DeviceFlag)

```cangjie
public operator func !=(other: DeviceFlag): Bool
```

**功能：** 判断两个 DeviceFlag 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [DeviceFlag](#enum-deviceflag) | 是 | - | 需要比较的DeviceFlag对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 DeviceFlag 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceFlag
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceFlag, other: DeviceFlag) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend DeviceFlag <: ToString

```cangjie
extend DeviceFlag <: ToString
```

**功能：** 为 DeviceFlag 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [DeviceFlag](#enum-deviceflag)

**扩展接口：**

- [ToString](#extend-deviceflag--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceFlag
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceFlag) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend DeviceRole <: Equatable\<DeviceRole>

```cangjie
extend DeviceRole <: Equatable<DeviceRole>
```

**功能：** 为 DeviceRole 类型扩展 Equatable\<DeviceRole> 接口，支持相等比较。

**被扩展类型：**

- [DeviceRole](#enum-devicerole)

**扩展接口：**

- Equatable\<[DeviceRole](#enum-devicerole)>

### func ==(DeviceRole)

```cangjie
public operator func ==(other: DeviceRole): Bool
```

**功能：** 判断两个 DeviceRole 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [DeviceRole](#enum-devicerole) | 是 | - | 需要比较的DeviceRole对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 DeviceRole 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceRole
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceRole, other: DeviceRole) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(DeviceRole)

```cangjie
public operator func !=(other: DeviceRole): Bool
```

**功能：** 判断两个 DeviceRole 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [DeviceRole](#enum-devicerole) | 是 | - | 需要比较的DeviceRole对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 DeviceRole 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceRole
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceRole, other: DeviceRole) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend DeviceRole <: ToString

```cangjie
extend DeviceRole <: ToString
```

**功能：** 为 DeviceRole 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [DeviceRole](#enum-devicerole)

**扩展接口：**

- [ToString](#extend-devicerole--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceRole
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceRole) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend DeviceType <: Equatable\<DeviceType>

```cangjie
extend DeviceType <: Equatable<DeviceType>
```

**功能：** 为 DeviceType 类型扩展 Equatable\<DeviceType> 接口，支持相等比较。

**被扩展类型：**

- [DeviceType](#enum-devicetype)

**扩展接口：**

- Equatable\<[DeviceType](#enum-devicetype)>

### func ==(DeviceType)

```cangjie
public operator func ==(other: DeviceType): Bool
```

**功能：** 判断两个 DeviceType 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [DeviceType](#enum-devicetype) | 是 | - | 需要比较的DeviceType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 DeviceType 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceType, other: DeviceType) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(DeviceType)

```cangjie
public operator func !=(other: DeviceType): Bool
```

**功能：** 判断两个 DeviceType 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [DeviceType](#enum-devicetype) | 是 | - | 需要比较的DeviceType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 DeviceType 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceType, other: DeviceType) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend DeviceType <: ToString

```cangjie
extend DeviceType <: ToString
```

**功能：** 为 DeviceType 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [DeviceType](#enum-devicetype)

**扩展接口：**

- [ToString](#extend-devicetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceType) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend DeviceUsage <: Equatable\<DeviceUsage>

```cangjie
extend DeviceUsage <: Equatable<DeviceUsage>
```

**功能：** 为 DeviceUsage 类型扩展 Equatable\<DeviceUsage> 接口，支持相等比较。

**被扩展类型：**

- [DeviceUsage](#enum-deviceusage)

**扩展接口：**

- Equatable\<[DeviceUsage](#enum-deviceusage)>

### func ==(DeviceUsage)

```cangjie
public operator func ==(other: DeviceUsage): Bool
```

**功能：** 判断两个 DeviceUsage 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [DeviceUsage](#enum-deviceusage) | 是 | - | 需要比较的DeviceUsage对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 DeviceUsage 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceUsage
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceUsage, other: DeviceUsage) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(DeviceUsage)

```cangjie
public operator func !=(other: DeviceUsage): Bool
```

**功能：** 判断两个 DeviceUsage 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [DeviceUsage](#enum-deviceusage) | 是 | - | 需要比较的DeviceUsage对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 DeviceUsage 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceUsage
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceUsage, other: DeviceUsage) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend DeviceUsage <: ToString

```cangjie
extend DeviceUsage <: ToString
```

**功能：** 为 DeviceUsage 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [DeviceUsage](#enum-deviceusage)

**扩展接口：**

- [ToString](#extend-deviceusage--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Device

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.DeviceUsage
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: DeviceUsage) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend InterruptForceType <: Equatable\<InterruptForceType>

```cangjie
extend InterruptForceType <: Equatable<InterruptForceType>
```

**功能：** 为 InterruptForceType 类型扩展 Equatable\<InterruptForceType> 接口，支持相等比较。

**被扩展类型：**

- [InterruptForceType](#enum-interruptforcetype)

**扩展接口：**

- Equatable\<[InterruptForceType](#enum-interruptforcetype)>

### func ==(InterruptForceType)

```cangjie
public operator func ==(other: InterruptForceType): Bool
```

**功能：** 判断两个 InterruptForceType 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [InterruptForceType](#enum-interruptforcetype) | 是 | - | 需要比较的InterruptForceType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 InterruptForceType 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptForceType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptForceType, other: InterruptForceType) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(InterruptForceType)

```cangjie
public operator func !=(other: InterruptForceType): Bool
```

**功能：** 判断两个 InterruptForceType 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [InterruptForceType](#enum-interruptforcetype) | 是 | - | 需要比较的InterruptForceType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 InterruptForceType 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptForceType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptForceType, other: InterruptForceType) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend InterruptForceType <: ToString

```cangjie
extend InterruptForceType <: ToString
```

**功能：** 为 InterruptForceType 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [InterruptForceType](#enum-interruptforcetype)

**扩展接口：**

- [ToString](#extend-interruptforcetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptForceType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptForceType) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend InterruptHint <: Equatable\<InterruptHint>

```cangjie
extend InterruptHint <: Equatable<InterruptHint>
```

**功能：** 为 InterruptHint 类型扩展 Equatable\<InterruptHint> 接口，支持相等比较。

**被扩展类型：**

- [InterruptHint](#enum-interrupthint)

**扩展接口：**

- Equatable\<[InterruptHint](#enum-interrupthint)>

### func ==(InterruptHint)

```cangjie
public operator func ==(other: InterruptHint): Bool
```

**功能：** 判断两个 InterruptHint 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [InterruptHint](#enum-interrupthint) | 是 | - | 需要比较的InterruptHint对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 InterruptHint 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptHint
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptHint, other: InterruptHint) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(InterruptHint)

```cangjie
public operator func !=(other: InterruptHint): Bool
```

**功能：** 判断两个 InterruptHint 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [InterruptHint](#enum-interrupthint) | 是 | - | 需要比较的InterruptHint对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 InterruptHint 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptHint
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptHint, other: InterruptHint) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend InterruptHint <: ToString

```cangjie
extend InterruptHint <: ToString
```

**功能：** 为 InterruptHint 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [InterruptHint](#enum-interrupthint)

**扩展接口：**

- [ToString](#extend-interrupthint--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptHint
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptHint) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend InterruptMode <: Equatable\<InterruptMode>

```cangjie
extend InterruptMode <: Equatable<InterruptMode>
```

**功能：** 为 InterruptMode 类型扩展 Equatable\<InterruptMode> 接口，支持相等比较。

**被扩展类型：**

- [InterruptMode](#enum-interruptmode)

**扩展接口：**

- Equatable\<[InterruptMode](#enum-interruptmode)>

### func ==(InterruptMode)

```cangjie
public operator func ==(other: InterruptMode): Bool
```

**功能：** 判断两个 InterruptMode 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [InterruptMode](#enum-interruptmode) | 是 | - | 需要比较的InterruptMode对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 InterruptMode 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptMode, other: InterruptMode) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(InterruptMode)

```cangjie
public operator func !=(other: InterruptMode): Bool
```

**功能：** 判断两个 InterruptMode 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [InterruptMode](#enum-interruptmode) | 是 | - | 需要比较的InterruptMode对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 InterruptMode 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptMode, other: InterruptMode) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend InterruptMode <: ToString

```cangjie
extend InterruptMode <: ToString
```

**功能：** 为 InterruptMode 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [InterruptMode](#enum-interruptmode)

**扩展接口：**

- [ToString](#extend-interruptmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Interrupt

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptMode
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptMode) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend InterruptType <: Equatable\<InterruptType>

```cangjie
extend InterruptType <: Equatable<InterruptType>
```

**功能：** 为 InterruptType 类型扩展 Equatable\<InterruptType> 接口，支持相等比较。

**被扩展类型：**

- [InterruptType](#enum-interrupttype)

**扩展接口：**

- Equatable\<[InterruptType](#enum-interrupttype)>

### func ==(InterruptType)

```cangjie
public operator func ==(other: InterruptType): Bool
```

**功能：** 判断两个 InterruptType 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [InterruptType](#enum-interrupttype) | 是 | - | 需要比较的InterruptType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 InterruptType 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptType, other: InterruptType) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(InterruptType)

```cangjie
public operator func !=(other: InterruptType): Bool
```

**功能：** 判断两个 InterruptType 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [InterruptType](#enum-interrupttype) | 是 | - | 需要比较的InterruptType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 InterruptType 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptType, other: InterruptType) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend InterruptType <: ToString

```cangjie
extend InterruptType <: ToString
```

**功能：** 为 InterruptType 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [InterruptType](#enum-interrupttype)

**扩展接口：**

- [ToString](#extend-interrupttype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Renderer

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.InterruptType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: InterruptType) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend SourceType <: Equatable\<SourceType>

```cangjie
extend SourceType <: Equatable<SourceType>
```

**功能：** 为 SourceType 类型扩展 Equatable\<SourceType> 接口，支持相等比较。

**被扩展类型：**

- [SourceType](#enum-sourcetype)

**扩展接口：**

- Equatable\<[SourceType](#enum-sourcetype)>

### func ==(SourceType)

```cangjie
public operator func ==(other: SourceType): Bool
```

**功能：** 判断两个 SourceType 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [SourceType](#enum-sourcetype) | 是 | - | 需要比较的SourceType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 SourceType 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.SourceType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: SourceType, other: SourceType) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(SourceType)

```cangjie
public operator func !=(other: SourceType): Bool
```

**功能：** 判断两个 SourceType 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [SourceType](#enum-sourcetype) | 是 | - | 需要比较的SourceType对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 SourceType 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.SourceType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: SourceType, other: SourceType) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend SourceType <: ToString

```cangjie
extend SourceType <: ToString
```

**功能：** 为 SourceType 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [SourceType](#enum-sourcetype)

**扩展接口：**

- [ToString](#extend-sourcetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.SourceType
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: SourceType) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend StreamUsage <: Equatable\<StreamUsage>

```cangjie
extend StreamUsage <: Equatable<StreamUsage>
```

**功能：** 为 StreamUsage 类型扩展 Equatable\<StreamUsage> 接口，支持相等比较。

**被扩展类型：**

- [StreamUsage](#enum-streamusage)

**扩展接口：**

- Equatable\<[StreamUsage](#enum-streamusage)>

### func ==(StreamUsage)

```cangjie
public operator func ==(other: StreamUsage): Bool
```

**功能：** 判断两个 StreamUsage 是否相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [StreamUsage](#enum-streamusage) | 是 | - | 需要比较的StreamUsage对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 StreamUsage 相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.StreamUsage
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: StreamUsage, other: StreamUsage) {
    try {
        let result = value == other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

### func !=(StreamUsage)

```cangjie
public operator func !=(other: StreamUsage): Bool
```

**功能：** 判断两个 StreamUsage 是否不相等。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| other | [StreamUsage](#enum-streamusage) | 是 | - | 需要比较的StreamUsage对象。 |

**返回值：**

|类型 | 说明 |
|:----|:----|
|Bool| 如果两个 StreamUsage 不相等则返回 true，否则返回 false。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.StreamUsage
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: StreamUsage, other: StreamUsage) {
    try {
        let result = value != other
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```

## extend StreamUsage <: ToString

```cangjie
extend StreamUsage <: ToString
```

**功能：** 为 StreamUsage 类型扩展 ToString 接口，支持字符串转换。

**被扩展类型：**

- [StreamUsage](#enum-streamusage)

**扩展接口：**

- [ToString](#extend-streamusage--tostring)

### func toString()

```cangjie
public func toString(): String
```

**功能：** 获取枚举的值。

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**返回值：**

|类型 | 说明 |
|:----|:----|
|String| 枚举的说明。|

**示例：**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.StreamUsage
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

func example(value: StreamUsage) {
    try {
        let result = value.toString()
    } catch (e: BusinessException) {
        Hilog.error(0, "AppLogCj", e.message)
    }
}
```
