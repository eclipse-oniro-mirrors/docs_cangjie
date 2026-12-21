# ohos.multimedia.audio (Audio Management)

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

Audio management provides basic audio control capabilities, including volume adjustment, device management, data capture, and rendering.

This module provides the following common audio-related functions:

- [AudioManager](#class-audiomanager): Audio manager, used to obtain other managers such as audio routing, volume, session, and stream managers.
- [AudioRenderer](#class-audiorenderer): Audio renderer, used to play PCM (Pulse Code Modulation) audio data.
- [AudioCapturer](#class-audiocapturer): Audio capturer, used to record PCM audio data.

## Importing the Module

```cangjie
import kit.AudioKit.*
```

## Permission List

Declare and obtain `ohos.permission.MICROPHONE` before recording. See [Using AudioCapturer for Recording](../../media/audio/cj-audio-recording.md).

## Usage Instructions

API sample code usage instructions:

- If the first line of the sample code contains a "// index.cj" comment, it indicates that the sample can be compiled and run in the "index.cj" file of a Cangjie template project.
- If the sample needs to obtain the [Context](../AbilityKit/cj-apis-app-ability-ui_ability.md#class-context) application context, it must be configured in the "main_ability.cj" file of the Cangjie template project.

For details about the sample project and configuration template mentioned above, refer to [Cangjie Sample Code Instructions](../cj-development-intro.md#cangjie-sample-code-notes).

## const DEFAULT_INTERRUPT_GROUP_ID

```cangjie
public const DEFAULT_INTERRUPT_GROUP_ID: Int32 = 1
```

**Function:** Default audio interrupt group ID.

**Type:** Int32

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

## const DEFAULT_VOLUME_GROUP_ID

```cangjie
public const DEFAULT_VOLUME_GROUP_ID: Int32 = 1
```

**Function:** Default audio volume group ID.

**Type:** Int32

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

## func createAudioCapturer(AudioCapturerOptions, AsyncCallback\<AudioCapturer>)

```cangjie
public func createAudioCapturer(options: AudioCapturerOptions, callback: AsyncCallback<AudioCapturer>): Unit
```

**Function:** Creates an audio capturer.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| options | [AudioCapturerOptions](#class-audiocaptureroptions) | Yes | Configures the audio capturer. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AudioCapturer](#class-audiocapturer)> | Yes | Callback function. When the audio capturer is created successfully, `err` is `None` and `data` is `Some(AudioCapturer)`. On failure, `err` is `Some(BusinessException)` and `data` is `None`. |

**Exceptions:**

- The following error codes are reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

If the sample format is `AudioSampleFormat.SampleFormatInvalid`, the API throws `6800101` synchronously before scheduling the callback. If native capturer creation fails due to invalid audio configuration, a permission check failure, or a system error, the callback reports `6800301` in `err`.

**Example:**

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

**Function:** Creates an audio renderer.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| options | [AudioRendererOptions](#class-audiorendereroptions) | Yes | Configures the renderer. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AudioRenderer](#class-audiorenderer)> | Yes | Callback function. When the audio renderer is created successfully, `err` is `None` and `data` is `Some(AudioRenderer)`. On failure, `err` is `Some(BusinessException)` and `data` is `None`. |

**Exceptions:**

- The following error codes are reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

If the sample format is `AudioSampleFormat.SampleFormatInvalid`, the API throws `6800101` synchronously before scheduling the callback. If native renderer creation fails, the callback reports `6800301` in `err`.

**Example:**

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

**Function:** Obtains the audio manager.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioManager](#class-audiomanager) | Audio manager object. Returns `None` if the manager cannot be obtained. |

**Example:**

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

**Function:** Audio capture related APIs.

Before calling an AudioCapturer API, obtain an AudioCapturer instance through [createAudioCapturer](#func-createaudiocaptureraudiocaptureroptions-asynccallbackaudiocapturer).

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

### prop state

```cangjie
public prop state: AudioState
```

**Function:** Audio capturer state.

After the `release()` completion callback reports success, this property on the same object returns `StateReleased`.

**Type:** [AudioState](#enum-audiostate)

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

### func getAudioStreamIdSync()

```cangjie
public func getAudioStreamIdSync(): ?UInt32
```

**Function:** Obtains the audio stream ID.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?UInt32 | Returns the audio stream ID. Returns `None` if the query fails. |

**Example:**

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

**Function:** Obtains the audio stream timestamp and the current data frame position information.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioTimestampInfo](#class-audiotimestampinfo) | Returns `Some` with the current frame position and the timestamp in nanoseconds on success, or `None` if the query fails. |

**Example:**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioCapturer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioCapturer) {
    if (let Some(info) <- obj.getAudioTimestampInfoSync()) {
        Hilog.info(0, "AppLogCj", "framePos: ${info.framePos}, timestamp: ${info.timestamp}")
    } else {
        Hilog.error(0, "AppLogCj", "Audio timestamp is unavailable")
    }
}
```

### func getBufferSizeSync()

```cangjie
public func getBufferSizeSync(): ?UInt32
```

**Function:** Obtains the proper minimum buffer size of the capturer.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?UInt32 | Returns the buffer size, in bytes. Returns `None` if the query fails. |

**Example:**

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

**Function:** Obtains the audio capturer information.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioCapturerInfo](#class-audiocapturerinfo) | Returns the audio capturer information. Returns `None` if the query fails. |

**Example:**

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

**Function:** Obtains the recording stream configuration.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioCapturerChangeInfo](#class-audiocapturerchangeinfo) | Synchronous API that returns the audio capturer change information. Returns `None` if the query fails. |

**Example:**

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

**Function:** Obtains the input device information of the recording stream.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioDeviceDescriptors](#type-audiodevicedescriptors) | Synchronous API that returns the device attribute array data. Returns `None` if the query fails, or `Some([])` if it succeeds with an empty result. |

**Example:**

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

**Function:** Obtains the number of overloaded audio frames of the current recording audio stream. The result is returned synchronously.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| UInt32 | Returns the number of overloaded audio frames of the audio stream. |

**Example:**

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

**Function:** Obtains the audio capturer stream information.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioStreamInfo](#class-audiostreaminfo) | Returns the audio stream information. Returns `None` if the query fails. |

**Example:**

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

**Function:** Unsubscribes from recording stream configuration change events.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioCapturerChangeInfo](#class-audiocapturerchangeinfo)> | No | **Named parameter.** Callback function that returns the unsubscribed recording stream configuration or state change. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from audio interrupt events.

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[InterruptEvent](#class-interruptevent)> | No | **Named parameter.** Callback function that returns the interrupt event information. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from audio input device change events.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | No | **Named parameter.** Callback function that returns the audio input device information. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from mark reached events.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | No | **Named parameter.** Callback function that returns the value of the `frame` parameter. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from period reached events.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | No | **Named parameter.** Callback function that returns the value of the `frame` parameter. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from audio data read callback events.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[ArrayBuffer](../arkinterop/cj-api-array_buffer.md#class-arraybuffer)> | No | **Named parameter.** Callback function that returns the read data buffer. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from state change events.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioState](#enum-audiostate)> | No | **Named parameter.** Callback function that returns the current audio state. Default value: `None`. |

**Example:**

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

**Function:** Subscribes to recording stream configuration change events (triggered when the audio recording stream state or device changes). Subscription is implemented asynchronously and is not an exact callback. If a callback is registered at the same time the recording stream configuration changes, the returned result may vary.

If the audio service fails to register the listener, the system logs the error and does not add the listener.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioCapturerChangeInfo](#class-audiocapturerchangeinfo)> | Yes | Callback function that returns the current configuration and state of the monitored recording stream when the recording stream configuration or state changes. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Subscribes to audio interrupt events (triggered when the audio focus changes).

The AudioCapturer object obtains the focus on the `start` event and releases the focus on events such as `pause` and `stop`, so developers do not need to apply for the focus actively.

After this method is called, if the AudioCapturer object fails to obtain the focus or an interrupt event occurs (for example, the object is interrupted by other audio), an [InterruptEvent](#class-interruptevent) is received. It is recommended that the application further process the event according to the information in the InterruptEvent.

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[InterruptEvent](#class-interruptevent)> | Yes | Callback function that returns the interrupt event information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Subscribes to audio input device change events (triggered when the audio input device changes).

If the audio service fails to register the listener, the system logs the error and does not add the listener.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | Yes | Callback function that returns the changed audio input device information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Monitors a frame position in the recording stream and reports it once. A new registration replaces the callback and frame position.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| frame | Int64 | Yes | Number of frames that trigger the event. The value must be greater than 0. |
| callback | [Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | Yes | Callback function that returns the value of the `frame` parameter. |

**Exceptions:**

These business exceptions are thrown synchronously during registration.

| Error Code | Error Message |
| :--- | :--- |
| 6800101 | Parameter verification failed. |
| 6800301 | System error. |

The API throws `6800101` if the frame value is less than or equal to 0 and `6800301` if native callback registration fails.

**Example:**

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

**Function:** Subscribes to period reached events. The callback is invoked each time the capturer records `frame` frames. Unsubscribe before registering another callback.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| frame | Int64 | Yes | Number of frames that trigger the event. The value must be greater than 0. |
| callback | [Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | Yes | Callback function that returns the value of the `frame` parameter. |

**Exceptions:**

These business exceptions are thrown synchronously during registration.

| Error Code | Error Message |
| :--- | :--- |
| 6800101 | Parameter verification failed. |
| 6800103 | Unsupported state. |
| 6800301 | System error. |

The API throws `6800101` if the frame value is less than or equal to 0, `6800103` if a period callback is already registered, and `6800301` if native callback registration fails.

**Example:**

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

**Function:** Subscribes to audio data read callback events (triggered when audio stream data needs to be read).

The callback function is used only to read audio data. Do not call AudioCapturer APIs in the callback function.
**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[ArrayBuffer](../arkinterop/cj-api-array_buffer.md#class-arraybuffer)> | Yes | Callback function that returns the read data buffer. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable, or if switching to callback capture mode or setting the read callback fails.

**Example:**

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

**Function:** Subscribes to state change events (triggered when the AudioCapturer state changes).

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioState](#enum-audiostate)> | Yes | Callback function that returns the current audio state. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Releases the audio capturer.

> **Note:**
>
> - Create a new audio capturer to resume recording after release.
> - We recommend stopping recording before calling this method.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function. When the audio capturer is released successfully, `err` is `None`. On failure, `err` is `Some(BusinessException)`. |

**Exceptions:**

- The following error codes are reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

If releasing the audio capturer fails, the callback reports this error in `err`.

**Example:**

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

**Function:** Starts the audio capturer and begins to obtain audio data.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function. When the audio capturer is started successfully, `err` is `None`. On failure, `err` is `Some(BusinessException)`. |

**Exceptions:**

- The following error code is reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The callback reports this error in `err`. Possible causes include an invalid state, a failed audio focus request, or a system error. See the system logs for details.

**Example:**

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

**Function:** Stops the audio capturer and the audio input stream.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function. When the audio capture is stopped successfully, `err` is `None`. On failure, `err` is `Some(BusinessException)`. |

**Exceptions:**

- The following error codes are reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

If stopping the audio capturer fails, the callback reports this error in `err`.

**Example:**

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

**Function:** Describes the audio capturer change information.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

### prop capturerInfo

```cangjie
public prop capturerInfo: AudioCapturerInfo
```

**Function:** Audio capturer information.

**Type:** [AudioCapturerInfo](#class-audiocapturerinfo)

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

### prop deviceDescriptors

```cangjie
public prop deviceDescriptors: AudioDeviceDescriptors
```

**Function:** Audio device information.

**Type:** [AudioDeviceDescriptors](#type-audiodevicedescriptors)

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

### prop muted

```cangjie
public prop muted: ?Bool
```

**Function:** Whether the audio capturer is muted. `true` indicates muted, and `false` indicates not muted.

**Type:** ?Bool

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

### prop streamId

```cangjie
public prop streamId: Int32
```

**Function:** Unique ID of the audio stream.

**Type:** Int32

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

## class AudioCapturerInfo

```cangjie
public class AudioCapturerInfo {
    public init(source: SourceType, capturerFlags: Int32)
}
```

**Function:** Describes the audio capturer information.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop capturerFlags

```cangjie
public mut prop capturerFlags: Int32
```

**Function:** Recording stream behavior flag. Set this parameter to 0.

**Type:** Int32

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop source

```cangjie
public mut prop source: SourceType
```

**Function:** Audio source type.

**Type:** [SourceType](#enum-sourcetype)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### init(SourceType, Int32)

```cangjie
public init(source: SourceType, capturerFlags: Int32)
```

**Function:** Constructor of AudioCapturerInfo.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| source | [SourceType](#enum-sourcetype) | Yes | Audio source type. |
| capturerFlags | Int32 | Yes | Recording stream behavior flag. Set this parameter to 0. |

**Example:**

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

**Function:** Audio capturer option information.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

### prop capturerInfo

```cangjie
public mut prop capturerInfo: AudioCapturerInfo
```

**Function:** Audio capturer information.

**Type:** [AudioCapturerInfo](#class-audiocapturerinfo)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

### prop streamInfo

```cangjie
public mut prop streamInfo: AudioStreamInfo
```

**Function:** Audio stream information.

**Type:** [AudioStreamInfo](#class-audiostreaminfo)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

### init(AudioCapturerInfo, AudioStreamInfo)

```cangjie
public init(capturerInfo: AudioCapturerInfo, streamInfo: AudioStreamInfo)
```

**Function:** Constructor of AudioCapturerOptions.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| capturerInfo | [AudioCapturerInfo](#class-audiocapturerinfo) | Yes | Audio capturer information. |
| streamInfo | [AudioStreamInfo](#class-audiostreaminfo) | Yes | Audio stream information. |

**Example:**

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

**Function:** Describes an audio device.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop address

```cangjie
public prop address: String
```

**Function:** Static MAC address of the device. For Bluetooth devices, the ohos.permission.USE_BLUETOOTH permission must be requested.

**Type:** String

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop channelCounts

```cangjie
public prop channelCounts: Array<Int32>
```

**Function:** Supported channel counts.

**Type:** Array\<Int32>

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop channelMasks

```cangjie
public prop channelMasks: Array<Int32>
```

**Function:** Supported channel masks.

**Type:** Array\<Int32>

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop deviceRole

```cangjie
public prop deviceRole: DeviceRole
```

**Function:** Device role.

**Type:** [DeviceRole](#enum-devicerole)

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop deviceType

```cangjie
public prop deviceType: DeviceType
```

**Function:** Device type.

**Type:** [DeviceType](#enum-devicetype)

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop displayName

```cangjie
public prop displayName: String
```

**Function:** Device display name.

**Type:** String

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop encodingTypes

```cangjie
public prop encodingTypes: ?Array<AudioEncodingType>
```

**Function:** Supported encoding types.

**Type:** ?Array\<[AudioEncodingType](#enum-audioencodingtype)>

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop id

```cangjie
public prop id: Int32
```

**Function:** Unique device ID.

**Type:** Int32

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop name

```cangjie
public prop name: String
```

**Function:** Device name. For Bluetooth devices, the ohos.permission.USE_BLUETOOTH permission must be requested.

**Type:** String

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop sampleRates

```cangjie
public prop sampleRates: Array<Int32>
```

**Function:** Supported sampling rates.

**Type:** Array\<Int32>

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

## class AudioManager

```cangjie
public class AudioManager {}
```

**Function:** AudioManager is the core management module of the audio system. This module provides audio system management capabilities, including audio scene mode obtaining, volume control, audio stream management, device routing, session management, spatial audio management, and recording management. Developers can obtain instances of each sub-manager through AudioManager to complete specific audio management tasks.

Before calling an AudioManager API, obtain an AudioManager instance through [getAudioManager](#func-getaudiomanager).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### func getAudioSceneSync()

```cangjie
public func getAudioSceneSync(): AudioScene
```

**Function:** Obtains the audio scene mode.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| [AudioScene](#enum-audioscene) | Audio scene mode. |

**Example:**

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

**Function:** Obtains the audio routing manager.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioRoutingManager](#class-audioroutingmanager) | Returns an AudioRoutingManager instance. Returns `None` if the manager cannot be obtained. |

**Example:**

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

**Function:** Obtains the audio session manager.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioSessionManager](#class-audiosessionmanager) | Returns an AudioSessionManager instance. Returns `None` if the manager cannot be obtained. |

**Example:**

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

**Function:** Obtains the audio stream manager.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioStreamManager](#class-audiostreammanager) | Returns an AudioStreamManager instance. Returns `None` if the manager cannot be obtained. |

**Example:**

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

**Function:** Obtains the audio volume manager.

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioVolumeManager](#class-audiovolumemanager) | Returns an AudioVolumeManager instance. Returns `None` if the manager cannot be obtained. |

**Example:**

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

**Function:** Unsubscribes from audio scene change events.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioScene](#enum-audioscene)> | No | **Named parameter.** Callback function. When a callback function is passed, only the listening event corresponding to this callback is canceled, and the callback must be the same function bound in `onAudioSceneChange`. When no parameter is passed, all subscribed listening events of this event type are canceled. Default value: `None`. |

**Example:**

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

**Function:** Subscribes to audio scene change events.

If registration fails, the system logs the error. Call this API again to retry.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioScene](#enum-audioscene)> | Yes | Callback function that returns the current audio scene mode. |

**Example:**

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

**Function:** Audio rendering related APIs.

Before calling an AudioRenderer API, obtain an AudioRenderer instance through [createAudioRenderer](#func-createaudiorendereraudiorendereroptions-asynccallbackaudiorenderer).

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### prop state

```cangjie
public prop state: AudioState
```

**Function:** State of the audio renderer.

After the `release()` completion callback reports success, this property on the same object returns `StateReleased`.

**Type:** [AudioState](#enum-audiostate)

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### func drain(AsyncCallback\<Unit>)

```cangjie
public func drain(callback: AsyncCallback<Unit>): Unit
```

**Function:** Waits for the buffered audio to finish playing and reports the result through the callback.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function. When the playback buffer drains successfully, `err` is `None`. On failure, `err` is `Some(BusinessException)`. |

**Exceptions:**

- The following error codes are reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

If draining the playback buffer fails, the callback reports this error in `err`.

**Example:**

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

**Function:** Flushes the buffer (available when [AudioState](#enum-audiostate) is StateRunning, StatePaused, or StateStopped).

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function that returns the operation result. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800103 | Unsupported state. |
  | 6800301 | System error. |

The callback reports `6800103` in `err` if the current state does not allow flushing and `6800301` if the audio renderer is unavailable.

**Example:**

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

**Function:** Obtains the current audio effect mode.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<[AudioEffectMode](#enum-audioeffectmode)> | Yes | Callback function. When the current audio effect mode is obtained successfully, `err` is `None` and `data` is `Some(AudioEffectMode)`. On failure, `err` is `Some(BusinessException)` and `data` is `None`. |

**Exceptions:**

- The following error codes are reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

If the audio renderer is unavailable, the callback reports this error in `err`.

**Example:**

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

**Function:** Obtains the audio stream ID.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?UInt32 | Returns the audio stream ID. Returns `None` if the query fails. |

**Example:**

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

**Function:** Obtains the audio stream timestamp and the current data frame position information.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioTimestampInfo](#class-audiotimestampinfo) | Returns `Some` with the current frame position and the timestamp in nanoseconds on success, or `None` if the query fails. |

**Example:**

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.AudioRenderer
import kit.PerformanceAnalysisKit.Hilog

func example(obj: AudioRenderer) {
    if (let Some(info) <- obj.getAudioTimestampInfoSync()) {
        Hilog.info(0, "AppLogCj", "framePos: ${info.framePos}, timestamp: ${info.timestamp}")
    } else {
        Hilog.error(0, "AppLogCj", "Audio timestamp is unavailable")
    }
}
```

### func getBufferSizeSync()

```cangjie
public func getBufferSizeSync(): ?UInt32
```

**Function:** Obtains the minimum buffer size of the audio renderer.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?UInt32 | Returns the buffer size, in bytes. Returns `None` if the query fails. |

**Example:**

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

**Function:** Obtains the output device information of the audio stream.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioDeviceDescriptors](#type-audiodevicedescriptors) | Returns the output device information of the audio stream. Returns `None` if the query fails, or `Some([])` if it succeeds with an empty result. |

**Example:**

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

**Function:** Obtains the maximum volume of the audio stream.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| Float64 | Returns the maximum volume of the audio stream. The value ranges from 0.0 to 1.0. |

**Example:**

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

**Function:** Obtains the minimum volume of the audio stream.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| Float64 | Returns the minimum volume of the audio stream. The value ranges from 0.0 to 1.0. |

**Example:**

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

**Function:** Obtains the information about the currently created audio renderer.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioRendererInfo](#class-audiorendererinfo) | Returns the audio renderer information. Returns `None` if the query fails. |

**Example:**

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

**Function:** Obtains the silent concurrent playback mode.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| Bool | Status of the silent concurrent playback mode. `true` indicates that the mode is enabled, and `false` indicates that the mode is disabled. |

**Example:**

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

**Function:** Obtains the playback speed.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| Float64 | Returns the current playback speed. |

**Example:**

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

**Function:** Obtains the audio stream information.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioStreamInfo](#class-audiostreaminfo) | Returns the audio stream information. Returns `None` if the query fails. |

**Example:**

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

**Function:** Obtains the number of underloaded audio frames of the current playback audio stream. The result is returned synchronously.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| UInt32 | Returns the number of underloaded audio frames of the audio stream. |

**Example:**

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

**Function:** Obtains the volume of the audio stream.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| Float64 | Returns the volume. The value ranges from 0.0 to 1.0. |

**Example:**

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

**Function:** Unsubscribes from audio interrupt events.

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[InterruptEvent](#class-interruptevent)> | No | **Named parameter.** Callback function that returns the interrupt event information. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from mark reached events.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | No | **Named parameter.** Callback function that returns the value of the `frame` parameter. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from audio output device change events.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | No | **Named parameter.** Callback function that returns the output device description information of the current audio stream. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from audio stream output device change and reason events.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioStreamDeviceChangeInfo](#class-audiostreamdevicechangeinfo)> | No | **Named parameter.** Callback function that returns the output device description information and change reason of the current audio stream. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from period reached events.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | No | **Named parameter.** Callback function that returns the value of the `frame` parameter. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from state change events.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioState](#enum-audiostate)> | No | **Named parameter.** Callback function that returns the current audio state. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from audio data write callback events.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[AudioRendererWriteDataCallback](#type-audiorendererwritedatacallback) | No | **Named parameter.** Callback function. The input parameter represents the data buffer that the application receives and is to be written.  Default value: `None`. |

**Example:**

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

**Function:** Subscribes to audio interrupt events (triggered when the audio focus changes).

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[InterruptEvent](#class-interruptevent)> | Yes | Callback function that returns the interrupt event information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Monitors a frame position in the playback stream and reports it once. A new registration replaces the callback and frame position.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| frame | Int64 | Yes | Number of frames that trigger the event. The value must be greater than 0. |
| callback | [Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | Yes | Callback function that returns the value of the `frame` parameter. |

**Exceptions:**

These business exceptions are thrown synchronously during registration.

| Error Code | Error Message |
| :--- | :--- |
| 6800301 | System error. |

The API throws this exception synchronously if native callback registration fails.

**Example:**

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

**Function:** Subscribes to audio output device change events (triggered when the audio output device changes).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | Yes | Callback function that returns the output device description information of the current audio stream. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Subscribes to audio stream output device change and reason events (triggered when the audio output device changes).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioStreamDeviceChangeInfo](#class-audiostreamdevicechangeinfo)> | Yes | Callback function that returns the output device description information and change reason of the current audio stream. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Subscribes to period reached events. The callback is invoked each time the renderer plays `frame` frames. Registration is skipped if `frame` is zero or negative. Repeated registrations keep the original callback and frame interval.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| frame | Int64 | Yes | Number of frames that trigger the event. The value must be greater than 0. |
| callback | [Callback1Argument\<Int64>](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta) | Yes | Callback function that returns the value of the `frame` parameter. |

**Exceptions:**

These business exceptions are thrown synchronously during registration.

| Error Code | Error Message |
| :--- | :--- |
| 6800301 | System error. |

The API throws this exception synchronously if native callback registration fails.

**Example:**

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

**Function:** Subscribes to state changes of the audio renderer.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioState](#enum-audiostate)> | Yes | Callback function that returns the current audio state. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Subscribes to audio data write callback events (triggered when audio data needs to be written).

> **NOTE**
>
> The callback receives a buffer to fill. After filling it, return `Some(AudioDataCallbackResult.Valid)`. Return `Some(AudioDataCallbackResult.Invalid)` if the data is invalid. A return value of `None` is treated as valid.
>
> Return promptly and perform playback controls or release outside the callback.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| callback | [AudioRendererWriteDataCallback](#type-audiorendererwritedatacallback) | Yes | - | Callback used to fill the audio buffer. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable, or if switching to callback playback mode or setting the write callback fails.

**Example:**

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

**Function:** Pauses audio rendering.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function. When rendering is paused successfully, `err` is `None`. On failure, `err` is `Some(BusinessException)`. |

**Exceptions:**

- The following error codes are reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

If pausing the audio renderer fails, the callback reports this error in `err`.

**Example:**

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

**Function:** Releases the audio renderer.

> **Note:**
>
> - Resources occupied by the player are also released. After the release, no other player methods can be called.
> - It is recommended that you call this method after stopping playback to avoid resource leakage.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function. When the audio renderer is released successfully, `err` is `None`. On failure, `err` is `Some(BusinessException)`. |

**Exceptions:**

- The following error codes are reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

If releasing the audio renderer fails, the callback reports this error in `err`.

**Example:**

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

**Function:** Sets the current audio effect mode.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| mode | [AudioEffectMode](#enum-audioeffectmode) | Yes | Audio effect mode. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function. When the current audio effect mode is set successfully, `err` is `None`. On failure, `err` is `Some(BusinessException)`. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

The callback reports `6800101` in `err` if the effect mode is invalid and `6800301` if the underlying operation to set the mode fails.

**Example:**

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

**Function:** Sets the mono/stereo channel blend mode.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| mode | [ChannelBlendMode](#enum-channelblendmode) | Yes | Channel blend mode type. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800103 | Unsupported state. |

The API throws `6800101` if the channel blend mode cannot be converted and `6800103` if the current state does not allow setting the mode.

**Example:**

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

**Function:** Temporarily sets the default output device for the audio renderer.

> **Note:**
>
> - This API applies to renderers used for voice messages, VoIP voice calls, or VoIP video calls. It supports the earpiece, speaker, and system default device.
> - Connected accessories such as Bluetooth or wired headsets take precedence over this setting.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| deviceType | [DeviceType](#enum-devicetype) | Yes | Device type. Only the following devices are supported: Earpiece, Speaker, and Default (system default device). |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function that returns the operation result. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800103 | Unsupported state. |
  | 6800301 | System error. |

The API throws `6800101` synchronously if the device type is invalid. The callback reports `6800103` in `err` if the stream usage is unsupported or setting the default output device fails, and `6800301` if the audio renderer is unavailable.

**Example:**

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

**Function:** Sets the focus model of the application. The setting is synchronous.

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| mode | [InterruptMode](#enum-interruptmode) | Yes | Focus model. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

**Example:**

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

**Function:** Sets the silent concurrent playback mode.

When this parameter is set to `true`, the silent concurrent playback mode is enabled. The system plays this audio stream silently and does not interrupt other audio streams. When it is set to `false`, silent concurrent playback is disabled, and the audio stream can preempt the focus according to the system focus policy.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| on | Bool | Yes | Enables or disables the silent concurrent playback mode. `true` indicates that the currently played audio stream is played silently and does not interrupt other audio streams. `false` indicates that silent playback of the currently played audio stream is canceled, and the audio stream can preempt the focus according to the system focus policy. |

**Example:**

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

**Function:** Sets the playback speed.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| speed | Float64 | Yes | Playback speed to set, in the range `[0.125, 4.0]`, inclusive. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

The API throws this exception synchronously if the speed is outside [0.125, 4.0] or is NaN.

**Example:**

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

**Function:** Sets the volume of the audio stream.

>**Note:**
>
> This method must be called before the audio/vibration player is released.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| volume | Float64 | Yes | Volume. The value ranges from 0.0 to 1.0. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function. When the application volume is set successfully, `err` is `None`. On failure, `err` is `Some(BusinessException)`. |

**Exceptions:**

- The following error codes are reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code | Error Message |
  | :--- | :--- |
  | 6800104 | Unsupported parameter value. |
  | 6800301 | System error. |

The callback reports `6800104` in `err` if the volume is less than 0.0 or greater than 1.0, and `6800301` if setting the volume fails.

**Example:**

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

**Function:** Sets the volume ramp mode within a specified period.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| volume | Float64 | Yes | Target volume of the ramp. The value ranges from 0.0 to 1.0. |
| duration | Int32 | Yes | Ramp duration, in ms. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800103 | Unsupported state. |

The API throws `6800101` if the volume is outside [0.0, 1.0] or is NaN, and `6800103` if the current state does not allow this operation.

**Example:**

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

**Function:** Starts the audio renderer.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function. When the audio renderer is started successfully, `err` is `None`. On failure, `err` is `Some(BusinessException)`. |

**Exceptions:**

- The following error code is reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The callback reports this error in `err`. Possible causes include an invalid state, a failed audio focus request, or a system error. See the system logs for details.

**Example:**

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

**Function:** Stops audio rendering.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function. When rendering is stopped successfully, `err` is `None`. On failure, `err` is `Some(BusinessException)`. |

**Exceptions:**

- The following error codes are reported as a [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception). For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

If stopping the audio renderer fails, the callback reports this error in `err`.

**Example:**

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

**Function:** Describes the audio renderer change information.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### prop deviceDescriptors

```cangjie
public prop deviceDescriptors: AudioDeviceDescriptors
```

**Function:** Audio device description.

**Type:** [AudioDeviceDescriptors](#type-audiodevicedescriptors)

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### prop rendererInfo

```cangjie
public prop rendererInfo: AudioRendererInfo
```

**Function:** Audio renderer information.

**Type:** [AudioRendererInfo](#class-audiorendererinfo)

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### prop streamId

```cangjie
public prop streamId: Int32
```

**Function:** Unique ID of the audio stream.

**Type:** Int32

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

## class AudioRendererInfo

```cangjie
public class AudioRendererInfo {
    public init(usage: StreamUsage, rendererFlags: Int32)
}
```

**Function:** Audio renderer information.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop rendererFlags

```cangjie
public mut prop rendererFlags: Int32
```

**Function:** Playback stream behavior flag. Set this parameter to 0.

**Type:** Int32

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop usage

```cangjie
public mut prop usage: StreamUsage
```

**Function:** Audio stream usage type.

**Type:** [StreamUsage](#enum-streamusage)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### init(StreamUsage, Int32)

```cangjie
public init(usage: StreamUsage, rendererFlags: Int32)
```

**Function:** Constructor of AudioRendererInfo.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| usage | [StreamUsage](#enum-streamusage) | Yes | Audio stream usage type. |
| rendererFlags | Int32 | Yes | Playback stream behavior flag. Set this parameter to 0. |

**Example:**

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

**Function:** Audio renderer option information.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### prop privacyType

```cangjie
public mut prop privacyType: AudioPrivacyType
```

**Function:** Indicates whether the audio stream can be recorded by other applications. The default value is `AudioPrivacyType.PrivacyTypePublic`.

**Type:** [AudioPrivacyType](#enum-audioprivacytype)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.PlaybackCapture

**Since:** 26.1.0

### prop rendererInfo

```cangjie
public mut prop rendererInfo: AudioRendererInfo
```

**Function:** Audio renderer information.

**Type:** [AudioRendererInfo](#class-audiorendererinfo)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### prop streamInfo

```cangjie
public mut prop streamInfo: AudioStreamInfo
```

**Function:** Audio stream information.

**Type:** [AudioStreamInfo](#class-audiostreaminfo)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### init(AudioRendererInfo, AudioStreamInfo, ?AudioPrivacyType)

```cangjie
public init(rendererInfo: AudioRendererInfo, streamInfo: AudioStreamInfo, privacyType!: ?AudioPrivacyType = None)
```

**Function:** Constructor of AudioRendererOptions.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| rendererInfo | [AudioRendererInfo](#class-audiorendererinfo) | Yes | Audio renderer information. |
| streamInfo | [AudioStreamInfo](#class-audiostreaminfo) | Yes | Audio stream information. |
| privacyType | ?[AudioPrivacyType](#enum-audioprivacytype) | No | **Named parameter.** Specifies whether the audio stream can be recorded by other applications. The default argument is `None`. If omitted or set to `None`, the `privacyType` property is initialized to `AudioPrivacyType.PrivacyTypePublic`. |

**Example:**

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

**Function:** AudioRoutingManager is the device routing management module of the audio system. This module provides audio device routing management capabilities, including obtaining the audio device list, monitoring device connection state changes, and obtaining the preferred device. When developers need to select audio device routes in scenarios such as media recording and media playback, use the APIs of this module to complete related operations.

Before calling an AudioRoutingManager API, obtain an AudioRoutingManager instance through [getRoutingManager](#func-getroutingmanager).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### func getAvailableDevices(DeviceUsage)

```cangjie
public func getAvailableDevices(deviceUsage: DeviceUsage): ?AudioDeviceDescriptors
```

**Function:** Obtains the list of available audio devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| deviceUsage | [DeviceUsage](#enum-deviceusage) | Yes | Audio device type (classified by usage). |

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioDeviceDescriptors](#type-audiodevicedescriptors) | Returns the list of available audio devices. Returns `None` if the query fails, or `Some([])` if it succeeds with an empty result. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

**Example:**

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

**Function:** Obtains the list of audio devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| deviceFlag | [DeviceFlag](#enum-deviceflag) | Yes | Audio device type. |

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioDeviceDescriptors](#type-audiodevicedescriptors) | Returns the list of audio devices. Returns `None` if the query fails, or `Some([])` if it succeeds with an empty result. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

**Example:**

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

**Function:** Returns the input device with the highest priority based on the audio information.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| capturerInfo | [AudioCapturerInfo](#class-audiocapturerinfo) | Yes | Audio capturer information. |

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioDeviceDescriptors](#type-audiodevicedescriptors) | Returns the input device information with the highest priority. Returns `None` if the query fails, or `Some([])` if it succeeds with an empty result. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

**Example:**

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

**Function:** Returns the output device with the highest priority based on the audio information.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| rendererInfo | [AudioRendererInfo](#class-audiorendererinfo) | Yes | Audio renderer information. |

**Return Value:**

| Type | Description |
| :--- | :--- |
| [AudioDeviceDescriptors](#type-audiodevicedescriptors) | Returns the output device information with the highest priority. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

The API throws this exception if the stream usage cannot be converted or a device type, device role, or encoding type in the result is unrecognized.

**Example:**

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

**Function:** Unsubscribes from available audio device connection state change events.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | No | **Named parameter.** Callback function. When a callback function is passed, only the listening event corresponding to this callback is canceled, and the callback must be the same function bound in `onAvailableDeviceChange`. When no parameter is passed, all subscribed listening events of this event type are canceled. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from audio device connection change events.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | No | **Named parameter.** Callback function. When a callback function is passed, only the listening event corresponding to this callback is canceled, and the callback must be the same function bound in [`onDeviceChange()`](#func-ondevicechangedeviceflag-callback1argumentdevicechangeaction). When no parameter is passed, all subscribed listening events of this event type are canceled. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from highest-priority output audio device change events.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | No | **Named parameter.** Callback function. When a callback function is passed, only the listening event corresponding to this callback is canceled, and the callback must be the same function bound in `onPreferOutputDeviceChangeForRendererInfo`. When no parameter is passed, all subscribed listening events of this event type are canceled. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from highest-priority input audio device change events.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | No | **Named parameter.** Callback function. When a callback function is passed, only the listening event corresponding to this callback is canceled, and the callback must be the same function bound in `onPreferredInputDeviceChangeForCapturerInfo`. When no parameter is passed, all subscribed listening events of this event type are canceled. Default value: `None`. |

**Example:**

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

**Function:** Subscribes to available audio device connection state change events (triggered when the connection state of an available audio device changes).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| deviceUsage | [DeviceUsage](#enum-deviceusage) | Yes | Audio device type (classified by usage). |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | Yes | Callback function that returns the device update details. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

The API throws `6800101` if the enum value in the input cannot be converted and `6800301` if native callback registration fails.

**Example:**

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

**Function:** Subscribes to audio device connection change events (triggered when the audio device connection state changes).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| deviceFlag | [DeviceFlag](#enum-deviceflag) | Yes | Audio device type. |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | Yes | Callback function that returns the device update details. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

The API throws `6800101` if the enum value in the input cannot be converted and `6800301` if native callback registration fails.

**Example:**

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

**Function:** Subscribes to highest-priority output device change events (triggered when the highest-priority output device changes).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| rendererInfo | [AudioRendererInfo](#class-audiorendererinfo) | Yes | Audio renderer information. |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | Yes | Callback function that returns the output device information with the highest priority. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

The API throws `6800101` if the enum value in the input cannot be converted and `6800301` if native callback registration fails.

**Example:**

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

**Function:** Subscribes to highest-priority input device change events (triggered when the highest-priority input device changes).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| capturerInfo | [AudioCapturerInfo](#class-audiocapturerinfo) | Yes | Audio capturer information. |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioDeviceDescriptors](#type-audiodevicedescriptors)> | Yes | Callback function that returns the input device information with the highest priority. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

The API throws `6800101` if the enum value in the input cannot be converted and `6800301` if native callback registration fails.

**Example:**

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

**Function:** Audio session deactivated event.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop reason

```cangjie
public mut prop reason: AudioSessionDeactivatedReason
```

**Function:** Reason why the audio session is deactivated.

**Type:** [AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

## class AudioSessionManager

```cangjie
public class AudioSessionManager {}
```

**Function:** AudioSessionManager is the session management module of the audio system. This module provides audio session management capabilities, including activation and deactivation of audio sessions, audio focus control, audio device selection and switching, and audio scene setting. When developers need to coordinate the audio playback behavior of multiple applications and resolve audio focus conflicts, use the APIs of this module to complete related operations. It is applicable to scenarios requiring refined audio management, such as media playback, VoIP calls, and games.

Before calling an AudioSessionManager API, obtain an AudioSessionManager instance through [getSessionManager](#func-getsessionmanager).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### func activateAudioSession(AudioSessionStrategy, AsyncCallback\<Unit>)

```cangjie
public func activateAudioSession(strategy: AudioSessionStrategy, callback: AsyncCallback<Unit>): Unit
```

**Function:** Activates the audio session.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| strategy | [AudioSessionStrategy](#class-audiosessionstrategy) | Yes | Audio session strategy. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function that returns the operation result. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

The API throws `6800101` synchronously if the concurrency mode cannot be converted. If the session cannot be activated, for example because the focus request fails or the audio service process exits, the callback reports `6800301` in `err`.

**Example:**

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

**Function:** Deactivates the audio session.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Unit> | Yes | Callback function that returns the operation result. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

If the session cannot be deactivated, for example because it does not exist, has been released, or the audio service process exits, the callback reports this error in `err`.

**Example:**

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

**Function:** Checks whether the audio session is activated.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| Bool | Whether the audio session is activated. `true` indicates activated, and `false` indicates deactivated. |

**Example:**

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

**Function:** Unsubscribes from audio session deactivated events.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioSessionDeactivatedEvent](#class-audiosessiondeactivatedevent)> | No | **Named parameter.** Callback function. When a callback function is passed, only the listening event corresponding to this callback is canceled, and the callback must be the same function bound in `onAudioSessionDeactivated`. When no parameter is passed, all subscribed listening events of this event type are canceled. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from available audio device connection state change events.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | No | **Named parameter.** Callback function. When a callback function is passed, only the listening event corresponding to this callback is canceled, and the callback must be the same function bound in `onAvailableDeviceChange`. When no parameter is passed, all subscribed listening events of this event type are canceled. Default value: `None`. |

**Example:**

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

**Function:** Subscribes to audio session deactivated events (triggered when the audio session is deactivated).

If the audio service fails to register the listener, the system logs the error and does not add the listener.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioSessionDeactivatedEvent](#class-audiosessiondeactivatedevent)> | Yes | Callback function that returns the reason for audio session deactivation. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Subscribes to available audio device connection state change events (triggered when the connection state of an available audio device changes).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| deviceUsage | [DeviceUsage](#enum-deviceusage) | Yes | Audio device type (classified by usage). |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[DeviceChangeAction](#class-devicechangeaction)> | Yes | Callback function that returns the device update details. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

The API throws `6800101` if parameter validation fails and `6800301` if native callback registration fails.

**Example:**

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

**Function:** Audio session strategy.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop concurrencyMode

```cangjie
public mut prop concurrencyMode: AudioConcurrencyMode
```

**Function:** Audio concurrency mode.

**Type:** [AudioConcurrencyMode](#enum-audioconcurrencymode)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### init(AudioConcurrencyMode)

```cangjie
public init(concurrencyMode: AudioConcurrencyMode)
```

**Function:** Constructor of AudioSessionStrategy.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| concurrencyMode | [AudioConcurrencyMode](#enum-audioconcurrencymode) | Yes | Audio concurrency mode. |

**Example:**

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

**Function:** Event received by the application when the stream device changes.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop changeReason

```cangjie
public mut prop changeReason: AudioStreamDeviceChangeReason
```

**Function:** Reason for the stream device change.

**Type:** [AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop devices

```cangjie
public mut prop devices: AudioDeviceDescriptors
```

**Function:** Device information.

**Type:** [AudioDeviceDescriptors](#type-audiodevicedescriptors)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

## class AudioStreamInfo

```cangjie
public class AudioStreamInfo {
    public init(channels: AudioChannel, encodingType: AudioEncodingType, sampleFormat: AudioSampleFormat, samplingRate: AudioSamplingRate, channelLayout!: ?AudioChannelLayout = None)
}
```

**Function:** Audio stream information.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop channelLayout

```cangjie
public mut prop channelLayout: AudioChannelLayout
```

**Function:** Audio channel layout. The default value is `AudioChannelLayout.ChLayoutUnknown`.

**Type:** [AudioChannelLayout](#enum-audiochannellayout)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop channels

```cangjie
public mut prop channels: AudioChannel
```

**Function:** Number of channels of the audio file.

**Type:** [AudioChannel](#enum-audiochannel)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop encodingType

```cangjie
public mut prop encodingType: AudioEncodingType
```

**Function:** Audio encoding format.

**Type:** [AudioEncodingType](#enum-audioencodingtype)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop sampleFormat

```cangjie
public mut prop sampleFormat: AudioSampleFormat
```

**Function:** Audio sampling format.

**Type:** [AudioSampleFormat](#enum-audiosampleformat)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop samplingRate

```cangjie
public mut prop samplingRate: AudioSamplingRate
```

**Function:** Sampling rate of the audio file, in Hz. [AudioSamplingRate](#enum-audiosamplingrate) can be passed.

**Type:** [AudioSamplingRate](#enum-audiosamplingrate)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### init(AudioChannel, AudioEncodingType, AudioSampleFormat, AudioSamplingRate, ?AudioChannelLayout)

```cangjie
public init(channels: AudioChannel, encodingType: AudioEncodingType, sampleFormat: AudioSampleFormat, samplingRate: AudioSamplingRate, channelLayout!: ?AudioChannelLayout = None)
```

**Function:** Constructor of AudioStreamInfo.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| channels | [AudioChannel](#enum-audiochannel) | Yes | Number of channels of the audio file. |
| encodingType | [AudioEncodingType](#enum-audioencodingtype) | Yes | Audio encoding format. |
| sampleFormat | [AudioSampleFormat](#enum-audiosampleformat) | Yes | Audio sampling format. |
| samplingRate | [AudioSamplingRate](#enum-audiosamplingrate) | Yes | Sampling rate of the audio file, in Hz. [AudioSamplingRate](#enum-audiosamplingrate) can be passed. |
| channelLayout | ?[AudioChannelLayout](#enum-audiochannellayout) | No | **Named parameter.** Specifies the audio channel layout. The default argument is `None`. If omitted or set to `None`, the `channelLayout` property is initialized to `AudioChannelLayout.ChLayoutUnknown`. |

**Example:**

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

**Function:** AudioStreamManager is the audio stream management module of the audio system. This module provides audio stream lifecycle management capabilities, including information query of audio renderers and capturers, state monitoring, and audio effect mode management. When developers need to keep track of audio stream state changes in real time to optimize the user experience of audio applications, use the APIs of this module to complete related operations.

Before calling an AudioStreamManager API, obtain an AudioStreamManager instance through [getStreamManager](#func-getstreammanager).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### func getAudioEffectInfoArraySync(StreamUsage)

```cangjie
public func getAudioEffectInfoArraySync(usage: StreamUsage): ?AudioEffectInfoArray
```

**Function:** Obtains the information about the current audio effect mode.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| usage | [StreamUsage](#enum-streamusage) | Yes | Audio stream type. |

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioEffectInfoArray](#type-audioeffectinfoarray) | Returns the information about the current audio effect mode. Returns `None` if the query fails, or `Some([])` if it succeeds with an empty result. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |

**Example:**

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

**Function:** Obtains the information about the current audio capturers.

> **Note:**
>
> The audio capturer information returned by this API may include internal system audio recording streams, such as voice wakeup and cellular calls.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioCapturerChangeInfoArray](#type-audiocapturerchangeinfoarray) | Returns the current audio capturer information. Returns `None` if the query fails, or `Some([])` if it succeeds with an empty result. |

**Example:**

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

**Function:** Obtains the information about the current audio renderers.

> **Note:**
>
> The audio renderer information returned by this API may include internal system audio playback streams, such as cellular calls and ultrasound.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| ?[AudioRendererChangeInfoArray](#type-audiorendererchangeinfoarray) | Returns the current audio renderer information. Returns `None` if the query fails, or `Some([])` if it succeeds with an empty result. |

**Example:**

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

**Function:** Unsubscribes from recording stream configuration change events.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioCapturerChangeInfoArray](#type-audiocapturerchangeinfoarray)> | No | **Named parameter.** Callback function that returns the unsubscribed recording stream configuration or state change. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from audio renderer change events.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioRendererChangeInfoArray](#type-audiorendererchangeinfoarray)> | No | **Named parameter.** Callback function. When a callback function is passed, only the listening event corresponding to this callback is canceled, and the callback must be the same function bound in `onAudioRendererChange`. When no parameter is passed, all subscribed listening events of this event type are canceled. Default value: `None`. |

**Example:**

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

**Function:** Subscribes to recording stream configuration change events (triggered when the audio recording stream state or device changes). Subscription is implemented asynchronously and is not an exact callback. If a callback is registered at the same time the recording stream configuration changes, the returned result may vary.

If the audio service fails to register the listener, the system logs the error and does not add the listener.

**System Capability:** SystemCapability.Multimedia.Audio.Capturer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioCapturerChangeInfoArray](#type-audiocapturerchangeinfoarray)> | Yes | Callback function that returns the current configuration and state of the monitored recording stream when the recording stream configuration or state changes. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Subscribes to audio renderer change events (triggered when the audio playback stream state or device changes).

If the audio service fails to register the listener, the system logs the error and does not add the listener.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioRendererChangeInfoArray](#type-audiorendererchangeinfoarray)> | Yes | Callback function that returns the current audio renderer information. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Audio stream timestamp and current data frame position information.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop framePos

```cangjie
public prop framePos: Int64
```

**Function:** Data frame position of the current playback or recording.

**Type:** Int64

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### prop timestamp

```cangjie
public prop timestamp: Int64
```

**Function:** Timestamp corresponding to the current data frame position of playback or recording, in nanoseconds.

**Type:** Int64

**Read/Write Capability:** Read-only

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

## class AudioVolumeGroupManager

```cangjie
public class AudioVolumeGroupManager {}
```

**Function:** AudioVolumeGroupManager queries and monitors the ring mode and microphone state, checks whether volume is fixed, and queries the maximum amplitude of input and output devices.

Before calling an AudioVolumeGroupManager API, obtain an AudioVolumeGroupManager instance through [getVolumeGroupManagerSync](#func-getvolumegroupmanagersyncint32).

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

### func getMaxAmplitudeForInputDevice(AudioDeviceDescriptor, AsyncCallback\<Float32>)

```cangjie
public func getMaxAmplitudeForInputDevice(inputDevice: AudioDeviceDescriptor, callback: AsyncCallback<Float32>): Unit
```

**Function:** Obtains the maximum level of the input device audio stream. The value ranges from 0 to 1.

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| inputDevice | [AudioDeviceDescriptor](#class-audiodevicedescriptor) | Yes | Device information for obtaining the maximum level. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Float32> | Yes | Callback function that returns the maximum level. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

The callback reports `6800101` in `err` if the device is invalid and `6800301` if the volume group manager is unavailable or another error occurs during the query.

**Example:**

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

**Function:** Obtains the maximum level of the output device audio stream. The value ranges from 0 to 1.

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| outputDevice | [AudioDeviceDescriptor](#class-audiodevicedescriptor) | Yes | Device information for obtaining the maximum level. |
| callback | [AsyncCallback](../arkinterop/cj-api-business_exception.md#type-asynccallbackt)\<Float32> | Yes | Callback function that returns the maximum level. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

The callback reports `6800101` in `err` if the device is invalid and `6800301` if the volume group manager is unavailable or another error occurs during the query.

**Example:**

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

**Function:** Obtains the ring mode.

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| [AudioRingMode](#enum-audioringmode) | Returns the ring mode of the system. |

**Example:**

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

**Function:** Obtains the microphone mute state.

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| Bool | System microphone mute state. `true` indicates muted, and `false` indicates not muted. |

**Example:**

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

**Function:** Obtains the switch state of the fixed volume mode. When this mode is enabled, the volume is fixed and cannot be adjusted.

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :--- | :--- |
| Bool | Switch state of the fixed volume mode. `true` indicates the fixed volume mode, and `false` indicates the non-fixed volume mode. |

**Example:**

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

**Function:** Unsubscribes from system microphone state change events.

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[MicStateChangeEvent](#class-micstatechangeevent)> | No | **Named parameter.** Callback function. When a callback function is passed, only the listening event corresponding to this callback is canceled, and the callback must be the same function bound in `onMicStateChange`. When no parameter is passed, all subscribed listening events of this event type are canceled. Default value: `None`. |

**Example:**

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

**Function:** Unsubscribes from ring mode change events.

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | ?[Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioRingMode](#enum-audioringmode)> | No | **Named parameter.** Callback function. When a callback function is passed, only the listening event corresponding to this callback is canceled, and the callback must be the same function bound in `onRingerModeChange`. When no parameter is passed, all subscribed listening events of this event type are canceled. Default value: `None`. |

**Example:**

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

**Function:** Subscribes to system microphone state change events (triggered when a system microphone state change is detected).

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[MicStateChangeEvent](#class-micstatechangeevent)> | Yes | Callback function that returns the changed microphone state. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** Subscribes to ring mode change events (triggered when [AudioRingMode](#enum-audioringmode) changes).

If the audio service fails to register the listener, the system logs the error and does not add the listener.

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| callback | [Callback1Argument](../arkinterop/cj-api-callback_invoke.md#class-callback1argumenta)\<[AudioRingMode](#enum-audioringmode)> | Yes | Callback function that returns the changed ring mode. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800301 | System error. |

The API throws this exception synchronously if the native object or callback bridge is unavailable.

**Example:**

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

**Function:** AudioVolumeManager obtains a manager for a specified volume group.

Before calling an AudioVolumeManager API, obtain an AudioVolumeManager instance through [getVolumeManager](#func-getvolumemanager).

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

### func getVolumeGroupManagerSync(Int32)

```cangjie
public func getVolumeGroupManagerSync(groupId: Int32): AudioVolumeGroupManager
```

**Function:** Obtains an audio group volume manager instance.

**System Capability:** SystemCapability.Multimedia.Audio.Volume

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| groupId | Int32 | Yes | Volume group ID. Pass `DEFAULT_VOLUME_GROUP_ID` to obtain the manager for the default volume group. |

**Return Value:**

| Type | Description |
| :--- | :--- |
| [AudioVolumeGroupManager](#class-audiovolumegroupmanager) | Audio group volume manager instance. |

**Exceptions:**

- [BusinessException](../arkinterop/cj-api-business_exception.md#class-businessexception): Corresponding error codes are listed below. For details, see [Audio Error Codes](./cj-errorcode-multimedia-audio.md).

  | Error Code ID | Error Message |
  | :--- | :--- |
  | 6800101 | Parameter verification failed. |
  | 6800301 | System error. |

The API throws `6800101` if the specified volume group is invalid or cannot be obtained, and `6800301` if the audio volume manager is unavailable.

**Example:**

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

**Function:** Describes the device connection state change and device information.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop deviceChangeType

```cangjie
public mut prop deviceChangeType: DeviceChangeType
```

**Function:** Device change type.

**Type:** [DeviceChangeType](#enum-devicechangetype)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop deviceDescriptors

```cangjie
public mut prop deviceDescriptors: AudioDeviceDescriptors
```

**Function:** Device information.

**Type:** [AudioDeviceDescriptors](#type-audiodevicedescriptors)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

## class InterruptEvent

```cangjie
public class InterruptEvent {}
```

**Function:** Interrupt event received by the application when audio is interrupted.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### prop eventType

```cangjie
public mut prop eventType: InterruptType
```

**Function:** Audio interrupt event type, indicating the start or end of the interrupt.

**Type:** [InterruptType](#enum-interrupttype)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### prop forceType

```cangjie
public mut prop forceType: InterruptForceType
```

**Function:** Whether the operation is forcibly executed by the system or executed by the application.

**Type:** [InterruptForceType](#enum-interruptforcetype)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### prop hintType

```cangjie
public mut prop hintType: InterruptHint
```

**Function:** Interrupt hint, used to provide related information about the interrupt event.

**Type:** [InterruptHint](#enum-interrupthint)

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

## class MicStateChangeEvent

```cangjie
public class MicStateChangeEvent {}
```

**Function:** Event received by the application when the microphone state changes.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### prop mute

```cangjie
public mut prop mute: Bool
```

**Function:** Whether the system microphone is muted. `true` indicates muted, and `false` indicates not muted.

**Type:** Bool

**Read/Write Capability:** Read/Write

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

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

**Function:** Enumeration of audio channels.

**Extended Types:**

- [extend AudioChannel <: Equatable\<AudioChannel>](#extend-audiochannel--equatableaudiochannel)
- [extend AudioChannel <: ToString](#extend-audiochannel--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel1

```cangjie
Channel1
```

**Function:** Mono.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel2

```cangjie
Channel2
```

**Function:** Two channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel3

```cangjie
Channel3
```

**Function:** Three channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel4

```cangjie
Channel4
```

**Function:** Four channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel5

```cangjie
Channel5
```

**Function:** Five channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel6

```cangjie
Channel6
```

**Function:** Six channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel7

```cangjie
Channel7
```

**Function:** Seven channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel8

```cangjie
Channel8
```

**Function:** Eight channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel9

```cangjie
Channel9
```

**Function:** Nine channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel10

```cangjie
Channel10
```

**Function:** Ten channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel12

```cangjie
Channel12
```

**Function:** Twelve channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel14

```cangjie
Channel14
```

**Function:** Fourteen channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Channel16

```cangjie
Channel16
```

**Function:** Sixteen channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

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

**Function:** Enumeration of audio file channel layout types.

**Extended Types:**

- [extend AudioChannelLayout <: Equatable\<AudioChannelLayout>](#extend-audiochannellayout--equatableaudiochannellayout)
- [extend AudioChannelLayout <: ToString](#extend-audiochannellayout--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutUnknown

```cangjie
ChLayoutUnknown
```

**Function:** Unknown channel layout.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0
### ChLayoutMono

```cangjie
ChLayoutMono
```

**Function:** The channel layout is MONO.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutStereo

```cangjie
ChLayoutStereo
```

**Function:** The channel layout is STEREO.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutStereoDownmix

```cangjie
ChLayoutStereoDownmix
```

**Function:** The channel layout is STEREO-DOWNMIX.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout2point1

```cangjie
ChLayout2point1
```

**Function:** The channel layout is 2.1.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout3point0

```cangjie
ChLayout3point0
```

**Function:** The channel layout is 3.0.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutSurround

```cangjie
ChLayoutSurround
```

**Function:** The channel layout is SURROUND.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout3point1

```cangjie
ChLayout3point1
```

**Function:** The channel layout is 3.1.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout4point0

```cangjie
ChLayout4point0
```

**Function:** The channel layout is 4.0.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutQuad

```cangjie
ChLayoutQuad
```

**Function:** The channel layout is QUAD.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutQuadSide

```cangjie
ChLayoutQuadSide
```

**Function:** The channel layout is QUAD-SIDE.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout2point0point2

```cangjie
ChLayout2point0point2
```

**Function:** The channel layout is 2.0.2.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutAmbOrder1AcnN3d

```cangjie
ChLayoutAmbOrder1AcnN3d
```

**Function:** First-order FOA file with the channel ordering AcnN3d (according to the ITU standard).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutAmbOrder1AcnSn3d

```cangjie
ChLayoutAmbOrder1AcnSn3d
```

**Function:** First-order FOA file with the channel ordering AcnSn3d (according to the ITU standard).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutAmbOrder1Fuma

```cangjie
ChLayoutAmbOrder1Fuma
```

**Function:** First-order FOA file with the channel ordering FUMA (according to the ITU standard).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout4point1

```cangjie
ChLayout4point1
```

**Function:** The channel layout is 4.1.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout5point0

```cangjie
ChLayout5point0
```

**Function:** The channel layout is 5.0.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout5point0Back

```cangjie
ChLayout5point0Back
```

**Function:** The channel layout is 5.0-BACK.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout2point1point2

```cangjie
ChLayout2point1point2
```

**Function:** The channel layout is 2.1.2.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout3point0point2

```cangjie
ChLayout3point0point2
```

**Function:** The channel layout is 3.0.2.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout5point1

```cangjie
ChLayout5point1
```

**Function:** The channel layout is 5.1.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout5point1Back

```cangjie
ChLayout5point1Back
```

**Function:** The channel layout is 5.1-BACK.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout6point0

```cangjie
ChLayout6point0
```

**Function:** The channel layout is 6.0.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutHexagonal

```cangjie
ChLayoutHexagonal
```

**Function:** The channel layout is HEXAGONAL.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout3point1point2

```cangjie
ChLayout3point1point2
```

**Function:** The channel layout is 3.1.2.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout6point0Front

```cangjie
ChLayout6point0Front
```

**Function:** The channel layout is 6.0-FRONT.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout6point1

```cangjie
ChLayout6point1
```

**Function:** The channel layout is 6.1.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout6point1Back

```cangjie
ChLayout6point1Back
```

**Function:** The channel layout is 6.1-BACK.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout6point1Front

```cangjie
ChLayout6point1Front
```

**Function:** The channel layout is 6.1-FRONT.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout7point0

```cangjie
ChLayout7point0
```

**Function:** The channel layout is 7.0.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout7point0Front

```cangjie
ChLayout7point0Front
```

**Function:** The channel layout is 7.0-FRONT.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout7point1

```cangjie
ChLayout7point1
```

**Function:** The channel layout is 7.1.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutOctagonal

```cangjie
ChLayoutOctagonal
```

**Function:** The channel layout is OCTAGONAL.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout5point1point2

```cangjie
ChLayout5point1point2
```

**Function:** The channel layout is 5.1.2.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout7point1Wide

```cangjie
ChLayout7point1Wide
```

**Function:** The channel layout is 7.1-WIDE.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout7point1WideBack

```cangjie
ChLayout7point1WideBack
```

**Function:** The channel layout is 7.1-WIDE-BACK.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutAmbOrder2AcnN3d

```cangjie
ChLayoutAmbOrder2AcnN3d
```

**Function:** Second-order HOA file with the channel ordering AcnN3d (according to the ITU standard).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutAmbOrder2AcnSn3d

```cangjie
ChLayoutAmbOrder2AcnSn3d
```

**Function:** Second-order HOA file with the channel ordering AcnSn3d (according to the ITU standard).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutAmbOrder2Fuma

```cangjie
ChLayoutAmbOrder2Fuma
```

**Function:** Second-order HOA file with the channel ordering FUMA (according to the ITU standard).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout5point1point4

```cangjie
ChLayout5point1point4
```

**Function:** The channel layout is 5.1.4.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout7point1point2

```cangjie
ChLayout7point1point2
```

**Function:** The channel layout is 7.1.2.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout7point1point4

```cangjie
ChLayout7point1point4
```

**Function:** The channel layout is 7.1.4.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout10point2

```cangjie
ChLayout10point2
```

**Function:** The channel layout is 10.2.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout9point1point4

```cangjie
ChLayout9point1point4
```

**Function:** The channel layout is 9.1.4.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayout9point1point6

```cangjie
ChLayout9point1point6
```

**Function:** The channel layout is 9.1.6.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutHexadecagonal

```cangjie
ChLayoutHexadecagonal
```

**Function:** The channel layout is HEXADECAGONAL.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutAmbOrder3AcnN3d

```cangjie
ChLayoutAmbOrder3AcnN3d
```

**Function:** Third-order HOA file with the channel ordering AcnN3d (according to the ITU standard).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutAmbOrder3AcnSn3d

```cangjie
ChLayoutAmbOrder3AcnSn3d
```

**Function:** Third-order HOA file with the channel ordering AcnSn3d (according to the ITU standard).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ChLayoutAmbOrder3Fuma

```cangjie
ChLayoutAmbOrder3Fuma
```

**Function:** Third-order HOA file with the channel ordering FUMA (according to the ITU standard).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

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

**Function:** Enumeration of audio concurrency modes.

**Extended Types:**

- [extend AudioConcurrencyMode <: Equatable\<AudioConcurrencyMode>](#extend-audioconcurrencymode--equatableaudioconcurrencymode)
- [extend AudioConcurrencyMode <: ToString](#extend-audioconcurrencymode--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ConcurrencyDefault

```cangjie
ConcurrencyDefault
```

**Function:** The system policy is used by default.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ConcurrencyDuckOthers

```cangjie
ConcurrencyDuckOthers
```

**Function:** Lowers the volume of other audio.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ConcurrencyMixWithOthers

```cangjie
ConcurrencyMixWithOthers
```

**Function:** Plays concurrently with other audio, that is, audio mixing.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ConcurrencyPauseOthers

```cangjie
ConcurrencyPauseOthers
```

**Function:** Pauses other audio.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

## enum AudioDataCallbackResult

```cangjie
public enum AudioDataCallbackResult {
    | Invalid
    | Valid
    | ...
}
```

**Function:** Enumeration of audio data callback results.

**Extended Types:**

- [extend AudioDataCallbackResult <: Equatable\<AudioDataCallbackResult>](#extend-audiodatacallbackresult--equatableaudiodatacallbackresult)
- [extend AudioDataCallbackResult <: ToString](#extend-audiodatacallbackresult--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Invalid

```cangjie
Invalid
```

**Function:** Indicates that the callback data is invalid.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### Valid

```cangjie
Valid
```

**Function:** Indicates that the callback data is valid.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

## enum AudioEffectMode

```cangjie
public enum AudioEffectMode {
    | EffectNone
    | EffectDefault
    | ...
}
```

**Function:** Enumeration of audio effect modes.

**Extended Types:**

- [extend AudioEffectMode <: Equatable\<AudioEffectMode>](#extend-audioeffectmode--equatableaudioeffectmode)
- [extend AudioEffectMode <: ToString](#extend-audioeffectmode--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### EffectDefault

```cangjie
EffectDefault
```

**Function:** Default audio effect.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### EffectNone

```cangjie
EffectNone
```

**Function:** Disables the audio effect.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

## enum AudioEncodingType

```cangjie
public enum AudioEncodingType {
    | EncodingTypeInvalid
    | EncodingTypeRaw
    | ...
}
```

**Function:** Enumeration of audio encoding types.

**Extended Types:**

- [extend AudioEncodingType <: Equatable\<AudioEncodingType>](#extend-audioencodingtype--equatableaudioencodingtype)
- [extend AudioEncodingType <: ToString](#extend-audioencodingtype--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### EncodingTypeInvalid

```cangjie
EncodingTypeInvalid
```

**Function:** Invalid.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### EncodingTypeRaw

```cangjie
EncodingTypeRaw
```

**Function:** PCM encoding.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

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

**Function:** Enumeration of audio error codes.

**Extended Types:**

- [extend AudioErrors <: Equatable\<AudioErrors>](#extend-audioerrors--equatableaudioerrors)
- [extend AudioErrors <: ToString](#extend-audioerrors--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ErrorIllegalState

```cangjie
ErrorIllegalState
```

**Function:** The state is not supported.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ErrorInvalidParam

```cangjie
ErrorInvalidParam
```

**Function:** Invalid input parameter.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ErrorNoMemory

```cangjie
ErrorNoMemory
```

**Function:** Failed to allocate memory.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ErrorStreamLimit

```cangjie
ErrorStreamLimit
```

**Function:** The number of audio streams reaches the limit.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ErrorSystem

```cangjie
ErrorSystem
```

**Function:** System processing exception.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ErrorTimeout

```cangjie
ErrorTimeout
```

**Function:** Processing timeout.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ErrorUnsupported

```cangjie
ErrorUnsupported
```

**Function:** The parameter option is not supported.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

## enum AudioPrivacyType

```cangjie
public enum AudioPrivacyType {
    | PrivacyTypePublic
    | PrivacyTypePrivate
    | ...
}
```

**Function:** Enumeration indicating whether the corresponding playback audio stream can be recorded by other applications.

**Extended Types:**

- [extend AudioPrivacyType <: Equatable\<AudioPrivacyType>](#extend-audioprivacytype--equatableaudioprivacytype)
- [extend AudioPrivacyType <: ToString](#extend-audioprivacytype--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.PlaybackCapture

**Since:** 26.1.0

### PrivacyTypePrivate

```cangjie
PrivacyTypePrivate
```

**Function:** Indicates that the audio stream cannot be recorded by other applications or screen projected.

**System Capability:** SystemCapability.Multimedia.Audio.PlaybackCapture

**Since:** 26.1.0

### PrivacyTypePublic

```cangjie
PrivacyTypePublic
```

**Function:** Indicates that the audio stream can be recorded by other applications or screen projected. Streams with the privacy type are not included.

**System Capability:** SystemCapability.Multimedia.Audio.PlaybackCapture

**Since:** 26.1.0

## enum AudioRendererRate

```cangjie
public enum AudioRendererRate {
    | RenderRateNormal
    | RenderRateDouble
    | RenderRateHalf
    | ...
}
```

**Function:** Enumeration of audio rendering rates.

**Extended Types:**

- [extend AudioRendererRate <: Equatable\<AudioRendererRate>](#extend-audiorendererrate--equatableaudiorendererrate)
- [extend AudioRendererRate <: ToString](#extend-audiorendererrate--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### RenderRateDouble

```cangjie
RenderRateDouble
```

**Function:** Double speed.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### RenderRateHalf

```cangjie
RenderRateHalf
```

**Function:** 0.5x speed.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### RenderRateNormal

```cangjie
RenderRateNormal
```

**Function:** Normal speed.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

## enum AudioRingMode

```cangjie
public enum AudioRingMode {
    | RingerModeSilent
    | RingerModeVibrate
    | RingerModeNormal
    | ...
}
```

**Function:** Enumeration of ring modes.

**Extended Types:**

- [extend AudioRingMode <: Equatable\<AudioRingMode>](#extend-audioringmode--equatableaudioringmode)
- [extend AudioRingMode <: ToString](#extend-audioringmode--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

### RingerModeNormal

```cangjie
RingerModeNormal
```

**Function:** Ring mode.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

### RingerModeSilent

```cangjie
RingerModeSilent
```

**Function:** Silent mode.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

### RingerModeVibrate

```cangjie
RingerModeVibrate
```

**Function:** Vibrate mode.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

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

**Function:** Enumeration of audio sampling formats.

**Extended Types:**

- [extend AudioSampleFormat <: Equatable\<AudioSampleFormat>](#extend-audiosampleformat--equatableaudiosampleformat)
- [extend AudioSampleFormat <: ToString](#extend-audiosampleformat--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleFormatF32le

```cangjie
SampleFormatF32le
```

**Function:** Signed 32-bit floating point number, little-endian. Due to system limitations, this sampling format is supported only by some devices. Use it based on the actual situation.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleFormatInvalid

```cangjie
SampleFormatInvalid
```

**Function:** Invalid format.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleFormatS16le

```cangjie
SampleFormatS16le
```

**Function:** Signed 16-bit integer, little-endian.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleFormatS24le

```cangjie
SampleFormatS24le
```

**Function:** Signed 24-bit integer, little-endian. Due to system limitations, this sampling format is supported only by some devices. Use it based on the actual situation.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleFormatS32le

```cangjie
SampleFormatS32le
```

**Function:** Signed 32-bit integer, little-endian. Due to system limitations, this sampling format is supported only by some devices. Use it based on the actual situation.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleFormatU8

```cangjie
SampleFormatU8
```

**Function:** Unsigned 8-bit integer.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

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

**Function:** Enumeration of audio sampling rates (the sampling rate specifications supported by specific devices may vary).

**Extended Types:**

- [extend AudioSamplingRate <: Equatable\<AudioSamplingRate>](#extend-audiosamplingrate--equatableaudiosamplingrate)
- [extend AudioSamplingRate <: ToString](#extend-audiosamplingrate--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate11025

```cangjie
SampleRate11025
```

**Function:** The sampling rate is 11025, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate12000

```cangjie
SampleRate12000
```

**Function:** The sampling rate is 12000, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate16000

```cangjie
SampleRate16000
```

**Function:** The sampling rate is 16000, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate176400

```cangjie
SampleRate176400
```

**Function:** The sampling rate is 176400, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate192000

```cangjie
SampleRate192000
```

**Function:** The sampling rate is 192000, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate22050

```cangjie
SampleRate22050
```

**Function:** The sampling rate is 22050, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate24000

```cangjie
SampleRate24000
```

**Function:** The sampling rate is 24000, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate32000

```cangjie
SampleRate32000
```

**Function:** The sampling rate is 32000, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate44100

```cangjie
SampleRate44100
```

**Function:** The sampling rate is 44100, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate48000

```cangjie
SampleRate48000
```

**Function:** The sampling rate is 48000, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate64000

```cangjie
SampleRate64000
```

**Function:** The sampling rate is 64000, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate8000

```cangjie
SampleRate8000
```

**Function:** The sampling rate is 8000, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate88200

```cangjie
SampleRate88200
```

**Function:** The sampling rate is 88200, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SampleRate96000

```cangjie
SampleRate96000
```

**Function:** The sampling rate is 96000, in Hz.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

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

**Function:** Enumeration of audio scenes.

**Extended Types:**

- [extend AudioScene <: Equatable\<AudioScene>](#extend-audioscene--equatableaudioscene)
- [extend AudioScene <: ToString](#extend-audioscene--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

### AudioSceneDefault

```cangjie
AudioSceneDefault
```

**Function:** Default audio scene.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

### AudioScenePhoneCall

```cangjie
AudioScenePhoneCall
```

**Function:** Phone call mode.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

### AudioSceneRinging

```cangjie
AudioSceneRinging
```

**Function:** Ringing mode.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

### AudioSceneVoiceChat

```cangjie
AudioSceneVoiceChat
```

**Function:** Voice chat mode.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0
## enum AudioSessionDeactivatedReason

```cangjie
public enum AudioSessionDeactivatedReason {
    | DeactivatedLowerPriority
    | DeactivatedTimeout
    | ...
}
```

**Function:** Enumeration of audio session deactivation reasons.

**Extended Types:**

- [extend AudioSessionDeactivatedReason <: Equatable\<AudioSessionDeactivatedReason>](#extend-audiosessiondeactivatedreason--equatableaudiosessiondeactivatedreason)
- [extend AudioSessionDeactivatedReason <: ToString](#extend-audiosessiondeactivatedreason--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### DeactivatedLowerPriority

```cangjie
DeactivatedLowerPriority
```

**Function:** The application focus is preempted.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### DeactivatedTimeout

```cangjie
DeactivatedTimeout
```

**Function:** The audio session wait times out.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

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

**Function:** Enumeration of audio states.

**Extended Types:**

- [extend AudioState <: Equatable\<AudioState>](#extend-audiostate--equatableaudiostate)
- [extend AudioState <: ToString](#extend-audiostate--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StateInvalid

```cangjie
StateInvalid
```

**Function:** Invalid state.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StateNew

```cangjie
StateNew
```

**Function:** A new instance is created.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StatePaused

```cangjie
StatePaused
```

**Function:** Paused state.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StatePrepared

```cangjie
StatePrepared
```

**Function:** Prepared state.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StateReleased

```cangjie
StateReleased
```

**Function:** Released state.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StateRunning

```cangjie
StateRunning
```

**Function:** Running state.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StateStopped

```cangjie
StateStopped
```

**Function:** Stopped state.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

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

**Function:** Enumeration of stream device change reasons.

**Extended Types:**

- [extend AudioStreamDeviceChangeReason <: Equatable\<AudioStreamDeviceChangeReason>](#extend-audiostreamdevicechangereason--equatableaudiostreamdevicechangereason)
- [extend AudioStreamDeviceChangeReason <: ToString](#extend-audiostreamdevicechangereason--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### ReasonNewDeviceAvailable

```cangjie
ReasonNewDeviceAvailable
```

**Function:** A new device is available.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### ReasonOldDeviceUnavailable

```cangjie
ReasonOldDeviceUnavailable
```

**Function:** The old device is unavailable. When this reason is reported, consider pausing audio playback.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### ReasonOverrode

```cangjie
ReasonOverrode
```

**Function:** Forcibly overridden.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### ReasonSessionActivated

```cangjie
ReasonSessionActivated
```

**Function:** The audio session is activated.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### ReasonStreamPriorityChanged

```cangjie
ReasonStreamPriorityChanged
```

**Function:** The system device is switched because an audio stream with a higher priority appears.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### ReasonUnknown

```cangjie
ReasonUnknown
```

**Function:** Unknown reason.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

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

**Function:** Enumeration of channel blend mode types.

**Extended Types:**

- [extend ChannelBlendMode <: Equatable\<ChannelBlendMode>](#extend-channelblendmode--equatablechannelblendmode)
- [extend ChannelBlendMode <: ToString](#extend-channelblendmode--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ModeAllLeft

```cangjie
ModeAllLeft
```

**Function:** Mixes from the left channel over to the right channel.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ModeAllRight

```cangjie
ModeAllRight
```

**Function:** Mixes from the right channel over to the left channel.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ModeBlendLr

```cangjie
ModeBlendLr
```

**Function:** Mixes the left and right channels.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### ModeDefault

```cangjie
ModeDefault
```

**Function:** No channel blending.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

## enum DeviceChangeType

```cangjie
public enum DeviceChangeType {
    | Connect
    | Disconnect
    | ...
}
```

**Function:** Enumeration of device connection state changes.

**Extended Types:**

- [extend DeviceChangeType <: Equatable\<DeviceChangeType>](#extend-devicechangetype--equatabledevicechangetype)
- [extend DeviceChangeType <: ToString](#extend-devicechangetype--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### Connect

```cangjie
Connect
```

**Function:** The device is connected.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### Disconnect

```cangjie
Disconnect
```

**Function:** The device is disconnected.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

## enum DeviceFlag

```cangjie
public enum DeviceFlag {
    | OutputDevicesFlag
    | InputDevicesFlag
    | AllDevicesFlag
    | ...
}
```

**Function:** Enumeration of audio device types.

**Extended Types:**

- [extend DeviceFlag <: Equatable\<DeviceFlag>](#extend-deviceflag--equatabledeviceflag)
- [extend DeviceFlag <: ToString](#extend-deviceflag--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### AllDevicesFlag

```cangjie
AllDevicesFlag
```

**Function:** All devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### InputDevicesFlag

```cangjie
InputDevicesFlag
```

**Function:** Input devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### OutputDevicesFlag

```cangjie
OutputDevicesFlag
```

**Function:** Output devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

## enum DeviceRole

```cangjie
public enum DeviceRole {
    | InputDevice
    | OutputDevice
    | ...
}
```

**Function:** Enumeration of device roles.

**Extended Types:**

- [extend DeviceRole <: Equatable\<DeviceRole>](#extend-devicerole--equatabledevicerole)
- [extend DeviceRole <: ToString](#extend-devicerole--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### InputDevice

```cangjie
InputDevice
```

**Function:** Input device role.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### OutputDevice

```cangjie
OutputDevice
```

**Function:** Output device role.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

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

**Function:** Enumeration of device types.

**Extended Types:**

- [extend DeviceType <: Equatable\<DeviceType>](#extend-devicetype--equatabledevicetype)
- [extend DeviceType <: ToString](#extend-devicetype--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### BluetoothA2dp

```cangjie
BluetoothA2dp
```

**Function:** Bluetooth device with A2DP (Advanced Audio Distribution Profile) connection.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### BluetoothSco

```cangjie
BluetoothSco
```

**Function:** Bluetooth device with SCO (Synchronous Connection Oriented) connection.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### Default

```cangjie
Default
```

**Function:** Default device type.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### DisplayPort

```cangjie
DisplayPort
```

**Function:** DisplayPort (DP), used for externally connected expansion devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### Earpiece

```cangjie
Earpiece
```

**Function:** Earpiece.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### Hdmi

```cangjie
Hdmi
```

**Function:** HDMI device (such as HDMI, ARC, and eARC).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### HearingAid

```cangjie
HearingAid
```

**Function:** Hearing aid device.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### Invalid

```cangjie
Invalid
```

**Function:** Invalid device.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### LineDigital

```cangjie
LineDigital
```

**Function:** Wired digital device (such as S/PDIF).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### Mic

```cangjie
Mic
```

**Function:** Microphone.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### Nearlink

```cangjie
Nearlink
```

**Function:** NearLink device.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### RemoteCast

```cangjie
RemoteCast
```

**Function:** The audio is cast by a system application to another remote device.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### RemoteDaudio

```cangjie
RemoteDaudio
```

**Function:** Distributed device.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### Speaker

```cangjie
Speaker
```

**Function:** Speaker.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### SystemPrivate

```cangjie
SystemPrivate
```

**Function:** System private device (because this device is private in the system, applications can ignore this device).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### UsbDevice

```cangjie
UsbDevice
```

**Function:** USB device (excluding USB headsets).

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### UsbHeadset

```cangjie
UsbHeadset
```

**Function:** USB headset with a microphone.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### WiredHeadphones

```cangjie
WiredHeadphones
```

**Function:** Wired headphones without a microphone.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### WiredHeadset

```cangjie
WiredHeadset
```

**Function:** Wired headset with a microphone.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0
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

**Function:** Enumeration of audio device types (classified by usage).

**Extended Types:**

- [extend DeviceUsage <: Equatable\<DeviceUsage>](#extend-deviceusage--equatabledeviceusage)
- [extend DeviceUsage <: ToString](#extend-deviceusage--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### AllCallDevices

```cangjie
AllCallDevices
```

**Function:** All call devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### AllMediaDevices

```cangjie
AllMediaDevices
```

**Function:** All media devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### CallInputDevices

```cangjie
CallInputDevices
```

**Function:** Call input devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### CallOutputDevices

```cangjie
CallOutputDevices
```

**Function:** Call output devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### MediaInputDevices

```cangjie
MediaInputDevices
```

**Function:** Media input devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

### MediaOutputDevices

```cangjie
MediaOutputDevices
```

**Function:** Media output devices.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

## enum InterruptForceType

```cangjie
public enum InterruptForceType {
    | InterruptForce
    | InterruptShare
    | ...
}
```

**Function:** This information is obtained when an audio interrupt is detected (that is, when an [InterruptEvent](#class-interruptevent) is received).

This type indicates whether the system enforced the audio interruption. Read [InterruptEvent.hintType](#prop-hinttype) to identify the operation, such as pausing or stopping playback. See [InterruptHint](#enum-interrupthint) for possible values.

**Extended Types:**

- [extend InterruptForceType <: Equatable\<InterruptForceType>](#extend-interruptforcetype--equatableinterruptforcetype)
- [extend InterruptForceType <: ToString](#extend-interruptforcetype--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### InterruptForce

```cangjie
InterruptForce
```

**Function:** Forced interrupt type, that is, the specific operation has been forcibly executed by the system.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### InterruptShare

```cangjie
InterruptShare
```

**Function:** Shared interrupt type, that is, the system does not execute the specific operation but suggests and prompts the operation through [InterruptHint](#enum-interrupthint), and the application can decide how to proceed.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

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

**Function:** This information is obtained when an audio interrupt event is detected (that is, when an [InterruptEvent](#class-interruptevent) is received).

This type indicates the specific operation to be performed on the audio stream according to the focus policy (such as pause or volume adjustment).

Check [InterruptEvent.forceType](#prop-forcetype) to determine whether the system enforced the operation. See [InterruptForceType](#enum-interruptforcetype) for possible values.

**Extended Types:**

- [extend InterruptHint <: Equatable\<InterruptHint>](#extend-interrupthint--equatableinterrupthint)
- [extend InterruptHint <: ToString](#extend-interrupthint--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### InterruptHintDuck

```cangjie
InterruptHintDuck
```

**Function:** Prompts that audio ducking starts, that is, playback at a lower volume.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### InterruptHintNone

```cangjie
InterruptHintNone
```

**Function:** No hint.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### InterruptHintPause

```cangjie
InterruptHintPause
```

**Function:** Prompts that audio is paused and the audio focus is temporarily lost. When the focus is available, an InterruptHintResume event is received.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### InterruptHintResume

```cangjie
InterruptHintResume
```

**Function:** Prompts that audio is resumed. The application can proactively trigger operations related to starting rendering or starting capture. This operation cannot be forcibly executed by the system, and its corresponding [InterruptForceType](#enum-interruptforcetype) must be `InterruptShare`.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### InterruptHintStop

```cangjie
InterruptHintStop
```

**Function:** Prompts that audio is stopped and the audio focus is completely lost.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### InterruptHintUnduck

```cangjie
InterruptHintUnduck
```

**Function:** Prompts that audio ducking ends, that is, playback at the restored volume.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

## enum InterruptMode

```cangjie
public enum InterruptMode {
    | ShareMode
    | IndependentMode
    | ...
}
```

**Function:** Enumeration of focus models.

**Extended Types:**

- [extend InterruptMode <: Equatable\<InterruptMode>](#extend-interruptmode--equatableinterruptmode)
- [extend InterruptMode <: ToString](#extend-interruptmode--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

### IndependentMode

```cangjie
IndependentMode
```

**Function:** Independent focus mode.

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

### ShareMode

```cangjie
ShareMode
```

**Function:** Shared focus mode.

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

## enum InterruptType

```cangjie
public enum InterruptType {
    | InterruptTypeBegin
    | InterruptTypeEnd
    | ...
}
```

**Function:** Enumeration of interrupt types.

**Extended Types:**

- [extend InterruptType <: Equatable\<InterruptType>](#extend-interrupttype--equatableinterrupttype)
- [extend InterruptType <: ToString](#extend-interrupttype--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### InterruptTypeBegin

```cangjie
InterruptTypeBegin
```

**Function:** The audio playback interrupt event starts.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

### InterruptTypeEnd

```cangjie
InterruptTypeEnd
```

**Function:** The audio playback interrupt event ends.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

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

**Function:** Enumeration of recording audio stream types.

**Extended Types:**

- [extend SourceType <: Equatable\<SourceType>](#extend-sourcetype--equatablesourcetype)
- [extend SourceType <: ToString](#extend-sourcetype--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SourceTypeCamcorder

```cangjie
SourceTypeCamcorder
```

**Function:** Audio source of video recording.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SourceTypeInvalid

```cangjie
SourceTypeInvalid
```

**Function:** Invalid audio source.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SourceTypeMic

```cangjie
SourceTypeMic
```

**Function:** Mic audio source.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SourceTypeVoiceCommunication

```cangjie
SourceTypeVoiceCommunication
```

**Function:** Audio source of the voice call scenario. Starting recording with this stream type triggers the 3A algorithm.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SourceTypeVoiceMessage

```cangjie
SourceTypeVoiceMessage
```

**Function:** Audio source of short voice messages.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### SourceTypeVoiceRecognition

```cangjie
SourceTypeVoiceRecognition
```

**Function:** Voice recognition source.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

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

**Function:** Enumeration of playback audio stream types.

**Extended Types:**

- [extend StreamUsage <: Equatable\<StreamUsage>](#extend-streamusage--equatablestreamusage)
- [extend StreamUsage <: ToString](#extend-streamusage--tostring)

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageAccessibility

```cangjie
StreamUsageAccessibility
```

**Function:** Accessibility.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageAlarm

```cangjie
StreamUsageAlarm
```

**Function:** Alarm.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageAudiobook

```cangjie
StreamUsageAudiobook
```

**Function:** Audiobooks (including audiobooks, crosstalk, and storytelling), news, podcasts, and more.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageGame

```cangjie
StreamUsageGame
```

**Function:** Games.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageMovie

```cangjie
StreamUsageMovie
```

**Function:** Movies or videos.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageMusic

```cangjie
StreamUsageMusic
```

**Function:** Music.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageNavigation

```cangjie
StreamUsageNavigation
```

**Function:** Navigation.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageNotification

```cangjie
StreamUsageNotification
```

**Function:** Notification tone.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageRingtone

```cangjie
StreamUsageRingtone
```

**Function:** Ringtone.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageUnknown

```cangjie
StreamUsageUnknown
```

**Function:** Unknown type.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageVideoCommunication

```cangjie
StreamUsageVideoCommunication
```

**Function:** VoIP video call (starting playback with this stream type triggers the 3A algorithm).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageVoiceAssistant

```cangjie
StreamUsageVoiceAssistant
```

**Function:** Voice announcement.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageVoiceCommunication

```cangjie
StreamUsageVoiceCommunication
```

**Function:** VoIP voice call (starting playback with this stream type triggers the 3A algorithm).

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

### StreamUsageVoiceMessage

```cangjie
StreamUsageVoiceMessage
```

**Function:** Voice message.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

## type AudioCapturerChangeInfoArray

```cangjie
public type AudioCapturerChangeInfoArray = Array<AudioCapturerChangeInfo>
```

**Function:** Array type. An array of AudioCapturerChangeInfo. Read-only.

**Type:** Array\<[AudioCapturerChangeInfo](#class-audiocapturerchangeinfo)>

## type AudioDeviceDescriptors

```cangjie
public type AudioDeviceDescriptors = Array<AudioDeviceDescriptor>
```

**Function:** Device attribute array type. An array of [AudioDeviceDescriptor](#class-audiodevicedescriptor). Read-only.

**Type:** Array\<[AudioDeviceDescriptor](#class-audiodevicedescriptor)>

## type AudioEffectInfoArray

```cangjie
public type AudioEffectInfoArray = Array<AudioEffectMode>
```

**Function:** Audio effect mode array type for the combination of ContentType and StreamUsage. An array of [AudioEffectMode](#enum-audioeffectmode). Read-only.

**Type:** Array\<[AudioEffectMode](#enum-audioeffectmode)>

## type AudioRendererChangeInfoArray

```cangjie
public type AudioRendererChangeInfoArray = Array<AudioRendererChangeInfo>
```

**Function:** Array type. An array of AudioRendererChangeInfo. Read-only.

**Type:** Array\<[AudioRendererChangeInfo](#class-audiorendererchangeinfo)>

## type AudioRendererWriteDataCallback

```cangjie
public type AudioRendererWriteDataCallback = Callback1ArgumentWithReturn<ArrayBuffer, ?AudioDataCallbackResult>
```

**Function:** Callback function type used for data writing of the audio renderer. After the callback function ends, the audio service places the data pointed to by `data` into the queue for playback. Therefore, do not modify the data pointed to by `data` again outside the callback, and make sure to fill `data` with the data to be played. Otherwise, noise occurs during audio playback.

**Type:** Callback1ArgumentWithReturn\<[ArrayBuffer](../arkinterop/cj-api-array_buffer.md#class-arraybuffer), ?[AudioDataCallbackResult](#enum-audiodatacallbackresult)>
## extend AudioChannel <: Equatable\<AudioChannel>

```cangjie
extend AudioChannel <: Equatable<AudioChannel>
```

**Function:** Extends the Equatable\<AudioChannel> interface for the AudioChannel type to support equality comparison.

**Extended Type:**

- [AudioChannel](#enum-audiochannel)

**Extended Interface:**

- Equatable\<[AudioChannel](#enum-audiochannel)>

### func ==(AudioChannel)

```cangjie
public operator func ==(other: AudioChannel): Bool
```

**Function:** Determines whether two AudioChannel values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioChannel](#enum-audiochannel) | Yes | The AudioChannel object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioChannel values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioChannel values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioChannel](#enum-audiochannel) | Yes | The AudioChannel object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioChannel values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioChannel type to support string conversion.

**Extended Type:**

- [AudioChannel](#enum-audiochannel)

**Extended Interface:**

- [ToString](#extend-audiochannel--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioChannelLayout> interface for the AudioChannelLayout type to support equality comparison.

**Extended Type:**

- [AudioChannelLayout](#enum-audiochannellayout)

**Extended Interface:**

- Equatable\<[AudioChannelLayout](#enum-audiochannellayout)>

### func ==(AudioChannelLayout)

```cangjie
public operator func ==(other: AudioChannelLayout): Bool
```

**Function:** Determines whether two AudioChannelLayout values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioChannelLayout](#enum-audiochannellayout) | Yes | The AudioChannelLayout object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioChannelLayout values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioChannelLayout values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioChannelLayout](#enum-audiochannellayout) | Yes | The AudioChannelLayout object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioChannelLayout values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioChannelLayout type to support string conversion.

**Extended Type:**

- [AudioChannelLayout](#enum-audiochannellayout)

**Extended Interface:**

- [ToString](#extend-audiochannellayout--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioConcurrencyMode> interface for the AudioConcurrencyMode type to support equality comparison.

**Extended Type:**

- [AudioConcurrencyMode](#enum-audioconcurrencymode)

**Extended Interface:**

- Equatable\<[AudioConcurrencyMode](#enum-audioconcurrencymode)>

### func ==(AudioConcurrencyMode)

```cangjie
public operator func ==(other: AudioConcurrencyMode): Bool
```

**Function:** Determines whether two AudioConcurrencyMode values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioConcurrencyMode](#enum-audioconcurrencymode) | Yes | The AudioConcurrencyMode object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioConcurrencyMode values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioConcurrencyMode values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioConcurrencyMode](#enum-audioconcurrencymode) | Yes | The AudioConcurrencyMode object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioConcurrencyMode values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioConcurrencyMode type to support string conversion.

**Extended Type:**

- [AudioConcurrencyMode](#enum-audioconcurrencymode)

**Extended Interface:**

- [ToString](#extend-audioconcurrencymode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioDataCallbackResult> interface for the AudioDataCallbackResult type to support equality comparison.

**Extended Type:**

- [AudioDataCallbackResult](#enum-audiodatacallbackresult)

**Extended Interface:**

- Equatable\<[AudioDataCallbackResult](#enum-audiodatacallbackresult)>

### func ==(AudioDataCallbackResult)

```cangjie
public operator func ==(other: AudioDataCallbackResult): Bool
```

**Function:** Determines whether two AudioDataCallbackResult values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioDataCallbackResult](#enum-audiodatacallbackresult) | Yes | The AudioDataCallbackResult object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioDataCallbackResult values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioDataCallbackResult values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioDataCallbackResult](#enum-audiodatacallbackresult) | Yes | The AudioDataCallbackResult object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioDataCallbackResult values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioDataCallbackResult type to support string conversion.

**Extended Type:**

- [AudioDataCallbackResult](#enum-audiodatacallbackresult)

**Extended Interface:**

- [ToString](#extend-audiodatacallbackresult--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioEffectMode> interface for the AudioEffectMode type to support equality comparison.

**Extended Type:**

- [AudioEffectMode](#enum-audioeffectmode)

**Extended Interface:**

- Equatable\<[AudioEffectMode](#enum-audioeffectmode)>

### func ==(AudioEffectMode)

```cangjie
public operator func ==(other: AudioEffectMode): Bool
```

**Function:** Determines whether two AudioEffectMode values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioEffectMode](#enum-audioeffectmode) | Yes | The AudioEffectMode object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioEffectMode values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioEffectMode values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioEffectMode](#enum-audioeffectmode) | Yes | The AudioEffectMode object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioEffectMode values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioEffectMode type to support string conversion.

**Extended Type:**

- [AudioEffectMode](#enum-audioeffectmode)

**Extended Interface:**

- [ToString](#extend-audioeffectmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioEncodingType> interface for the AudioEncodingType type to support equality comparison.

**Extended Type:**

- [AudioEncodingType](#enum-audioencodingtype)

**Extended Interface:**

- Equatable\<[AudioEncodingType](#enum-audioencodingtype)>

### func ==(AudioEncodingType)

```cangjie
public operator func ==(other: AudioEncodingType): Bool
```

**Function:** Determines whether two AudioEncodingType values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioEncodingType](#enum-audioencodingtype) | Yes | The AudioEncodingType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioEncodingType values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioEncodingType values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioEncodingType](#enum-audioencodingtype) | Yes | The AudioEncodingType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioEncodingType values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioEncodingType type to support string conversion.

**Extended Type:**

- [AudioEncodingType](#enum-audioencodingtype)

**Extended Interface:**

- [ToString](#extend-audioencodingtype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioErrors> interface for the AudioErrors type to support equality comparison.

**Extended Type:**

- [AudioErrors](#enum-audioerrors)

**Extended Interface:**

- Equatable\<[AudioErrors](#enum-audioerrors)>

### func ==(AudioErrors)

```cangjie
public operator func ==(other: AudioErrors): Bool
```

**Function:** Determines whether two AudioErrors values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioErrors](#enum-audioerrors) | Yes | The AudioErrors object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioErrors values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioErrors values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioErrors](#enum-audioerrors) | Yes | The AudioErrors object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioErrors values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioErrors type to support string conversion.

**Extended Type:**

- [AudioErrors](#enum-audioerrors)

**Extended Interface:**

- [ToString](#extend-audioerrors--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioPrivacyType> interface for the AudioPrivacyType type to support equality comparison.

**Extended Type:**

- [AudioPrivacyType](#enum-audioprivacytype)

**Extended Interface:**

- Equatable\<[AudioPrivacyType](#enum-audioprivacytype)>

### func ==(AudioPrivacyType)

```cangjie
public operator func ==(other: AudioPrivacyType): Bool
```

**Function:** Determines whether two AudioPrivacyType values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.PlaybackCapture

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioPrivacyType](#enum-audioprivacytype) | Yes | The AudioPrivacyType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioPrivacyType values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioPrivacyType values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.PlaybackCapture

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioPrivacyType](#enum-audioprivacytype) | Yes | The AudioPrivacyType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioPrivacyType values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioPrivacyType type to support string conversion.

**Extended Type:**

- [AudioPrivacyType](#enum-audioprivacytype)

**Extended Interface:**

- [ToString](#extend-audioprivacytype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.PlaybackCapture

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioRendererRate> interface for the AudioRendererRate type to support equality comparison.

**Extended Type:**

- [AudioRendererRate](#enum-audiorendererrate)

**Extended Interface:**

- Equatable\<[AudioRendererRate](#enum-audiorendererrate)>

### func ==(AudioRendererRate)

```cangjie
public operator func ==(other: AudioRendererRate): Bool
```

**Function:** Determines whether two AudioRendererRate values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioRendererRate](#enum-audiorendererrate) | Yes | The AudioRendererRate object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioRendererRate values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioRendererRate values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioRendererRate](#enum-audiorendererrate) | Yes | The AudioRendererRate object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioRendererRate values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioRendererRate type to support string conversion.

**Extended Type:**

- [AudioRendererRate](#enum-audiorendererrate)

**Extended Interface:**

- [ToString](#extend-audiorendererrate--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioRingMode> interface for the AudioRingMode type to support equality comparison.

**Extended Type:**

- [AudioRingMode](#enum-audioringmode)

**Extended Interface:**

- Equatable\<[AudioRingMode](#enum-audioringmode)>

### func ==(AudioRingMode)

```cangjie
public operator func ==(other: AudioRingMode): Bool
```

**Function:** Determines whether two AudioRingMode values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioRingMode](#enum-audioringmode) | Yes | The AudioRingMode object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioRingMode values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioRingMode values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioRingMode](#enum-audioringmode) | Yes | The AudioRingMode object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioRingMode values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioRingMode type to support string conversion.

**Extended Type:**

- [AudioRingMode](#enum-audioringmode)

**Extended Interface:**

- [ToString](#extend-audioringmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioSampleFormat> interface for the AudioSampleFormat type to support equality comparison.

**Extended Type:**

- [AudioSampleFormat](#enum-audiosampleformat)

**Extended Interface:**

- Equatable\<[AudioSampleFormat](#enum-audiosampleformat)>

### func ==(AudioSampleFormat)

```cangjie
public operator func ==(other: AudioSampleFormat): Bool
```

**Function:** Determines whether two AudioSampleFormat values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioSampleFormat](#enum-audiosampleformat) | Yes | The AudioSampleFormat object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioSampleFormat values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioSampleFormat values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioSampleFormat](#enum-audiosampleformat) | Yes | The AudioSampleFormat object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioSampleFormat values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioSampleFormat type to support string conversion.

**Extended Type:**

- [AudioSampleFormat](#enum-audiosampleformat)

**Extended Interface:**

- [ToString](#extend-audiosampleformat--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioSamplingRate> interface for the AudioSamplingRate type to support equality comparison.

**Extended Type:**

- [AudioSamplingRate](#enum-audiosamplingrate)

**Extended Interface:**

- Equatable\<[AudioSamplingRate](#enum-audiosamplingrate)>

### func ==(AudioSamplingRate)

```cangjie
public operator func ==(other: AudioSamplingRate): Bool
```

**Function:** Determines whether two AudioSamplingRate values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioSamplingRate](#enum-audiosamplingrate) | Yes | The AudioSamplingRate object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioSamplingRate values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioSamplingRate values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioSamplingRate](#enum-audiosamplingrate) | Yes | The AudioSamplingRate object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioSamplingRate values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioSamplingRate type to support string conversion.

**Extended Type:**

- [AudioSamplingRate](#enum-audiosamplingrate)

**Extended Interface:**

- [ToString](#extend-audiosamplingrate--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioScene> interface for the AudioScene type to support equality comparison.

**Extended Type:**

- [AudioScene](#enum-audioscene)

**Extended Interface:**

- Equatable\<[AudioScene](#enum-audioscene)>

### func ==(AudioScene)

```cangjie
public operator func ==(other: AudioScene): Bool
```

**Function:** Determines whether two AudioScene values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioScene](#enum-audioscene) | Yes | The AudioScene object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioScene values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioScene values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioScene](#enum-audioscene) | Yes | The AudioScene object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioScene values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioScene type to support string conversion.

**Extended Type:**

- [AudioScene](#enum-audioscene)

**Extended Interface:**

- [ToString](#extend-audioscene--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Communication

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioSessionDeactivatedReason> interface for the AudioSessionDeactivatedReason type to support equality comparison.

**Extended Type:**

- [AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason)

**Extended Interface:**

- Equatable\<[AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason)>

### func ==(AudioSessionDeactivatedReason)

```cangjie
public operator func ==(other: AudioSessionDeactivatedReason): Bool
```

**Function:** Determines whether two AudioSessionDeactivatedReason values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason) | Yes | The AudioSessionDeactivatedReason object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioSessionDeactivatedReason values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioSessionDeactivatedReason values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason) | Yes | The AudioSessionDeactivatedReason object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioSessionDeactivatedReason values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioSessionDeactivatedReason type to support string conversion.

**Extended Type:**

- [AudioSessionDeactivatedReason](#enum-audiosessiondeactivatedreason)

**Extended Interface:**

- [ToString](#extend-audiosessiondeactivatedreason--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioState> interface for the AudioState type to support equality comparison.

**Extended Type:**

- [AudioState](#enum-audiostate)

**Extended Interface:**

- Equatable\<[AudioState](#enum-audiostate)>

### func ==(AudioState)

```cangjie
public operator func ==(other: AudioState): Bool
```

**Function:** Determines whether two AudioState values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioState](#enum-audiostate) | Yes | The AudioState object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioState values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioState values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioState](#enum-audiostate) | Yes | The AudioState object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioState values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioState type to support string conversion.

**Extended Type:**

- [AudioState](#enum-audiostate)

**Extended Interface:**

- [ToString](#extend-audiostate--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<AudioStreamDeviceChangeReason> interface for the AudioStreamDeviceChangeReason type to support equality comparison.

**Extended Type:**

- [AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason)

**Extended Interface:**

- Equatable\<[AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason)>

### func ==(AudioStreamDeviceChangeReason)

```cangjie
public operator func ==(other: AudioStreamDeviceChangeReason): Bool
```

**Function:** Determines whether two AudioStreamDeviceChangeReason values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason) | Yes | The AudioStreamDeviceChangeReason object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioStreamDeviceChangeReason values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two AudioStreamDeviceChangeReason values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason) | Yes | The AudioStreamDeviceChangeReason object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two AudioStreamDeviceChangeReason values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the AudioStreamDeviceChangeReason type to support string conversion.

**Extended Type:**

- [AudioStreamDeviceChangeReason](#enum-audiostreamdevicechangereason)

**Extended Interface:**

- [ToString](#extend-audiostreamdevicechangereason--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<ChannelBlendMode> interface for the ChannelBlendMode type to support equality comparison.

**Extended Type:**

- [ChannelBlendMode](#enum-channelblendmode)

**Extended Interface:**

- Equatable\<[ChannelBlendMode](#enum-channelblendmode)>

### func ==(ChannelBlendMode)

```cangjie
public operator func ==(other: ChannelBlendMode): Bool
```

**Function:** Determines whether two ChannelBlendMode values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [ChannelBlendMode](#enum-channelblendmode) | Yes | The ChannelBlendMode object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two ChannelBlendMode values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two ChannelBlendMode values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [ChannelBlendMode](#enum-channelblendmode) | Yes | The ChannelBlendMode object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two ChannelBlendMode values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the ChannelBlendMode type to support string conversion.

**Extended Type:**

- [ChannelBlendMode](#enum-channelblendmode)

**Extended Interface:**

- [ToString](#extend-channelblendmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<DeviceChangeType> interface for the DeviceChangeType type to support equality comparison.

**Extended Type:**

- [DeviceChangeType](#enum-devicechangetype)

**Extended Interface:**

- Equatable\<[DeviceChangeType](#enum-devicechangetype)>

### func ==(DeviceChangeType)

```cangjie
public operator func ==(other: DeviceChangeType): Bool
```

**Function:** Determines whether two DeviceChangeType values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [DeviceChangeType](#enum-devicechangetype) | Yes | The DeviceChangeType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two DeviceChangeType values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two DeviceChangeType values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [DeviceChangeType](#enum-devicechangetype) | Yes | The DeviceChangeType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two DeviceChangeType values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the DeviceChangeType type to support string conversion.

**Extended Type:**

- [DeviceChangeType](#enum-devicechangetype)

**Extended Interface:**

- [ToString](#extend-devicechangetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<DeviceFlag> interface for the DeviceFlag type to support equality comparison.

**Extended Type:**

- [DeviceFlag](#enum-deviceflag)

**Extended Interface:**

- Equatable\<[DeviceFlag](#enum-deviceflag)>

### func ==(DeviceFlag)

```cangjie
public operator func ==(other: DeviceFlag): Bool
```

**Function:** Determines whether two DeviceFlag values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [DeviceFlag](#enum-deviceflag) | Yes | The DeviceFlag object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two DeviceFlag values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two DeviceFlag values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [DeviceFlag](#enum-deviceflag) | Yes | The DeviceFlag object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two DeviceFlag values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the DeviceFlag type to support string conversion.

**Extended Type:**

- [DeviceFlag](#enum-deviceflag)

**Extended Interface:**

- [ToString](#extend-deviceflag--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<DeviceRole> interface for the DeviceRole type to support equality comparison.

**Extended Type:**

- [DeviceRole](#enum-devicerole)

**Extended Interface:**

- Equatable\<[DeviceRole](#enum-devicerole)>

### func ==(DeviceRole)

```cangjie
public operator func ==(other: DeviceRole): Bool
```

**Function:** Determines whether two DeviceRole values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [DeviceRole](#enum-devicerole) | Yes | The DeviceRole object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two DeviceRole values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two DeviceRole values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [DeviceRole](#enum-devicerole) | Yes | The DeviceRole object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two DeviceRole values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the DeviceRole type to support string conversion.

**Extended Type:**

- [DeviceRole](#enum-devicerole)

**Extended Interface:**

- [ToString](#extend-devicerole--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<DeviceType> interface for the DeviceType type to support equality comparison.

**Extended Type:**

- [DeviceType](#enum-devicetype)

**Extended Interface:**

- Equatable\<[DeviceType](#enum-devicetype)>

### func ==(DeviceType)

```cangjie
public operator func ==(other: DeviceType): Bool
```

**Function:** Determines whether two DeviceType values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [DeviceType](#enum-devicetype) | Yes | The DeviceType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two DeviceType values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two DeviceType values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [DeviceType](#enum-devicetype) | Yes | The DeviceType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two DeviceType values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the DeviceType type to support string conversion.

**Extended Type:**

- [DeviceType](#enum-devicetype)

**Extended Interface:**

- [ToString](#extend-devicetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<DeviceUsage> interface for the DeviceUsage type to support equality comparison.

**Extended Type:**

- [DeviceUsage](#enum-deviceusage)

**Extended Interface:**

- Equatable\<[DeviceUsage](#enum-deviceusage)>

### func ==(DeviceUsage)

```cangjie
public operator func ==(other: DeviceUsage): Bool
```

**Function:** Determines whether two DeviceUsage values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [DeviceUsage](#enum-deviceusage) | Yes | The DeviceUsage object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two DeviceUsage values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two DeviceUsage values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [DeviceUsage](#enum-deviceusage) | Yes | The DeviceUsage object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two DeviceUsage values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the DeviceUsage type to support string conversion.

**Extended Type:**

- [DeviceUsage](#enum-deviceusage)

**Extended Interface:**

- [ToString](#extend-deviceusage--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Device

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<InterruptForceType> interface for the InterruptForceType type to support equality comparison.

**Extended Type:**

- [InterruptForceType](#enum-interruptforcetype)

**Extended Interface:**

- Equatable\<[InterruptForceType](#enum-interruptforcetype)>

### func ==(InterruptForceType)

```cangjie
public operator func ==(other: InterruptForceType): Bool
```

**Function:** Determines whether two InterruptForceType values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [InterruptForceType](#enum-interruptforcetype) | Yes | The InterruptForceType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two InterruptForceType values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two InterruptForceType values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [InterruptForceType](#enum-interruptforcetype) | Yes | The InterruptForceType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two InterruptForceType values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the InterruptForceType type to support string conversion.

**Extended Type:**

- [InterruptForceType](#enum-interruptforcetype)

**Extended Interface:**

- [ToString](#extend-interruptforcetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<InterruptHint> interface for the InterruptHint type to support equality comparison.

**Extended Type:**

- [InterruptHint](#enum-interrupthint)

**Extended Interface:**

- Equatable\<[InterruptHint](#enum-interrupthint)>

### func ==(InterruptHint)

```cangjie
public operator func ==(other: InterruptHint): Bool
```

**Function:** Determines whether two InterruptHint values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [InterruptHint](#enum-interrupthint) | Yes | The InterruptHint object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two InterruptHint values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two InterruptHint values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [InterruptHint](#enum-interrupthint) | Yes | The InterruptHint object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two InterruptHint values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the InterruptHint type to support string conversion.

**Extended Type:**

- [InterruptHint](#enum-interrupthint)

**Extended Interface:**

- [ToString](#extend-interrupthint--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<InterruptMode> interface for the InterruptMode type to support equality comparison.

**Extended Type:**

- [InterruptMode](#enum-interruptmode)

**Extended Interface:**

- Equatable\<[InterruptMode](#enum-interruptmode)>

### func ==(InterruptMode)

```cangjie
public operator func ==(other: InterruptMode): Bool
```

**Function:** Determines whether two InterruptMode values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [InterruptMode](#enum-interruptmode) | Yes | The InterruptMode object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two InterruptMode values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two InterruptMode values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [InterruptMode](#enum-interruptmode) | Yes | The InterruptMode object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two InterruptMode values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the InterruptMode type to support string conversion.

**Extended Type:**

- [InterruptMode](#enum-interruptmode)

**Extended Interface:**

- [ToString](#extend-interruptmode--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Interrupt

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<InterruptType> interface for the InterruptType type to support equality comparison.

**Extended Type:**

- [InterruptType](#enum-interrupttype)

**Extended Interface:**

- Equatable\<[InterruptType](#enum-interrupttype)>

### func ==(InterruptType)

```cangjie
public operator func ==(other: InterruptType): Bool
```

**Function:** Determines whether two InterruptType values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [InterruptType](#enum-interrupttype) | Yes | The InterruptType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two InterruptType values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two InterruptType values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [InterruptType](#enum-interrupttype) | Yes | The InterruptType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two InterruptType values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the InterruptType type to support string conversion.

**Extended Type:**

- [InterruptType](#enum-interrupttype)

**Extended Interface:**

- [ToString](#extend-interrupttype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Renderer

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<SourceType> interface for the SourceType type to support equality comparison.

**Extended Type:**

- [SourceType](#enum-sourcetype)

**Extended Interface:**

- Equatable\<[SourceType](#enum-sourcetype)>

### func ==(SourceType)

```cangjie
public operator func ==(other: SourceType): Bool
```

**Function:** Determines whether two SourceType values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [SourceType](#enum-sourcetype) | Yes | The SourceType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two SourceType values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two SourceType values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [SourceType](#enum-sourcetype) | Yes | The SourceType object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two SourceType values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the SourceType type to support string conversion.

**Extended Type:**

- [SourceType](#enum-sourcetype)

**Extended Interface:**

- [ToString](#extend-sourcetype--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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

**Function:** Extends the Equatable\<StreamUsage> interface for the StreamUsage type to support equality comparison.

**Extended Type:**

- [StreamUsage](#enum-streamusage)

**Extended Interface:**

- Equatable\<[StreamUsage](#enum-streamusage)>

### func ==(StreamUsage)

```cangjie
public operator func ==(other: StreamUsage): Bool
```

**Function:** Determines whether two StreamUsage values are equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [StreamUsage](#enum-streamusage) | Yes | The StreamUsage object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two StreamUsage values are equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Determines whether two StreamUsage values are not equal.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| other | [StreamUsage](#enum-streamusage) | Yes | The StreamUsage object to compare. |

**Return Value:**

| Type | Description |
| :---- | :---- |
| Bool | Returns `true` if the two StreamUsage values are not equal; otherwise, returns `false`. |

**Example:**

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

**Function:** Extends the ToString interface for the StreamUsage type to support string conversion.

**Extended Type:**

- [StreamUsage](#enum-streamusage)

**Extended Interface:**

- [ToString](#extend-streamusage--tostring)

### func toString()

```cangjie
public func toString(): String
```

**Function:** Obtains the value of the enumeration.

**System Capability:** SystemCapability.Multimedia.Audio.Core

**Since:** 26.1.0

**Return Value:**

| Type | Description |
| :---- | :---- |
| String | Description of the enumeration. |

**Example:**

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
