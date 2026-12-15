# 使用 AudioCapturer 录制音频

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->


[AudioCapturer](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiocapturer) 提供 PCM 音频数据。应用可将数据交给录音存储、编码或实时处理模块。

录音前，在应用的 `module.json5` 中[声明麦克风权限](../../security/AccessToken/cj-declare-permissions.md)，并[向用户申请授权](../../security/AccessToken/cj-request-user-authorization.md)。获得 `ohos.permission.MICROPHONE` 后再创建麦克风录音流。

![AudioCapturer 常用状态转换](figures/audiocapturer-status-change.png)

## 开发步骤

1. 使用 [AudioStreamInfo](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiostreaminfo) 指定采样率、声道数、采样格式和编码类型，用 [AudioCapturerInfo](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiocapturerinfo) 指定录音源。普通录音可选 `SourceTypeMic`。将它们组装为 [AudioCapturerOptions](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiocaptureroptions) 并调用 `createAudioCapturer()`。
2. 创建成功后，调用 `onReadData()` 注册数据回调，再通过 `start()` 启动录音。回调收到的 [ArrayBuffer](../../reference/arkinterop/cj-api-array_buffer.md#class-arraybuffer) 包含 PCM 数据，可通过 `data.byteLength` 获取字节数。数据回调应尽快返回，将耗时处理交给其他任务。
3. 录音过程中，可通过 `getCurrentInputDevices()` 查询当前输入设备（查询失败时返回 `None`），通过 `getOverflowCountSync()` 查询溢出计数。停止和释放操作应在数据回调之外执行。
4. 录制结束后，先执行 `stop()`，再取消数据监听并调用 `release()`。释放成功后，原对象的 `state` 为 `StateReleased`。

## 完整示例

在麦克风权限已授予后，调用 `startRecording()` 启动录音。示例将每次回调收到的 PCM 数据传给调用方提供的 `onPcm`。调用方应尽快接收本轮数据，并在录制结束时从控制流程调用 `stopRecording()`。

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
