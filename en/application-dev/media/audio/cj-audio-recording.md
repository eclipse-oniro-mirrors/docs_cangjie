# Using AudioCapturer for Recording

<!--Del-->
> **NOTE**
>
> This feature is in beta.
<!--DelEnd-->


[AudioCapturer](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiocapturer) supplies PCM audio data. Applications can pass the data to a recording, encoding, or real-time processing component.

Before recording, [declare the microphone permission](../../security/AccessToken/cj-declare-permissions.md) in the application's `module.json5` and [request user authorization](../../security/AccessToken/cj-request-user-authorization.md). Create the microphone stream after `ohos.permission.MICROPHONE` is granted.

![Common AudioCapturer state transitions](figures/audiocapturer-status-change.png)

## Development Steps

1. Set the sampling rate, channel count, sample format, and encoding with [AudioStreamInfo](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiostreaminfo). Specify the source with [AudioCapturerInfo](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiocapturerinfo), using `SourceTypeMic` for ordinary microphone recording. Combine the two in [AudioCapturerOptions](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiocaptureroptions) and call `createAudioCapturer()`.
2. After creation succeeds, register a callback with `onReadData()` and start recording with `start()`. The callback receives PCM data in an [ArrayBuffer](../../reference/arkinterop/cj-api-array_buffer.md#class-arraybuffer) whose byte count is `data.byteLength`. Return promptly from the data callback and schedule time-consuming processing separately.
3. During recording, use `getCurrentInputDevices()` to query the current input devices (which returns `None` if the query fails) and `getOverflowCountSync()` to query the overflow count. Perform stop and release operations outside the data callback.
4. At the end of recording, call `stop()`, then unsubscribe from data events and call `release()`. After release succeeds, the original object's `state` is `StateReleased`.

## Complete Example

After microphone permission is granted, call `startRecording()` to start capture. The example passes each PCM block to the supplied `onPcm` function. The caller should accept each block promptly and call `stopRecording()` from its recording control flow when recording is complete.

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.*
import kit.CangjieKit.{ArrayBuffer, AsyncCallback, BusinessException, Callback1Argument}
class PcmReader <: Callback1Argument<ArrayBuffer> {
    private let onPcm: (ArrayBuffer) -> Unit

    init(onPcm: (ArrayBuffer) -> Unit) {
        this.onPcm = onPcm
    }

    public open func invoke(err: ?BusinessException, data: ArrayBuffer): Unit {
        if (err.isNone() && data.byteLength > 0) {
            onPcm(data)
        }
    }
}

func startRecording(onPcm: (ArrayBuffer) -> Unit, callback: AsyncCallback<AudioCapturer>): Unit {
    let stream = AudioStreamInfo(AudioChannel.Channel1, AudioEncodingType.EncodingTypeRaw,
        AudioSampleFormat.SampleFormatS16le, AudioSamplingRate.SampleRate48000)
    let info = AudioCapturerInfo(SourceType.SourceTypeMic, 0)
    createAudioCapturer(AudioCapturerOptions(info, stream)) { createError, data =>
        if (let Some(capturer) <- data) {
            try {
                capturer.onReadData(PcmReader(onPcm))
                capturer.start { startError, _ =>
                    if (startError.isSome()) {
                        capturer.release { _, _ => () }
                        callback(startError, None)
                    } else {
                        callback(None, Some(capturer))
                    }
                }
            } catch (e: BusinessException) {
                capturer.release { _, _ => () }
                callback(Some(e), None)
            }
        } else {
            callback(createError, None)
        }
    }
}

func stopRecording(capturer: AudioCapturer, callback: AsyncCallback<Unit>): Unit {
    capturer.stop { stopError, _ =>
        if (stopError.isSome()) {
            callback(stopError, None)
        } else {
            capturer.offReadData()
            capturer.release(callback)
        }
    }
}
```
