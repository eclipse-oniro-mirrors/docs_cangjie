# 使用 AudioRenderer 播放音频

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->


[AudioRenderer](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiorenderer) 用于播放应用提供的PCM音频数据。应用可以在送入音频流前自行解码或混音。

![AudioRenderer 常用状态转换](figures/audiorenderer-status-change.png)

## 开发步骤

1. 使用[AudioStreamInfo](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiostreaminfo)设置采样率、声道数、采样格式和编码类型。参数应与PCM数据一致。将它和包含播放用途的[AudioRendererInfo](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiorendererinfo)组装成[AudioRendererOptions](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiorendereroptions)，再调用`createAudioRenderer()`。创建成功时，完成回调收到音频渲染器，状态为`StatePrepared`。
2. 在调用`start()`前，通过`onWriteData()`注册数据回调。系统需要数据时会传入一个待填充的[ArrayBuffer](../../reference/arkinterop/cj-api-array_buffer.md#class-arraybuffer)，其长度为`data.byteLength`。填满后返回`Some(AudioDataCallbackResult.Valid)`。暂时没有数据时返回`Some(AudioDataCallbackResult.Invalid)`。
3. 在控制流程中调用`pause()`暂停，或调用`start()`恢复。需要等待已提交的数据播放完毕时调用`drain()`，需要清空缓冲区时调用`flush()`。根据完成回调的结果继续后续操作。
4. 播放结束后，在写数据回调之外依次停止播放和释放资源。`release()`成功后，原对象的`state`为`StateReleased`。

> **说明：**
>
> 写数据回调应尽快填充缓冲区并返回。将解码、文件读取以及停止或释放等播放控制操作安排在回调之外。若应用负责的PCM数据已耗尽，可通知控制流程，再由该流程决定是否等待缓冲区播完。

## 完整示例

以下代码播放应用已准备好的48 kHz、单声道、16位小端PCM数据。调用`startPlayback()`后，请保持`pcm`内容稳定。成功回调返回渲染器，业务结束时调用`stopPlayback()`。示例会用零填充最后一块PCM数据的剩余空间。

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.*
import kit.CangjieKit.{ArrayBuffer, AsyncCallback, BusinessException, UInt8Array}

class PcmWriter <: AudioRendererWriteDataCallback {
    private let pcm: ArrayBuffer
    private var offset: Int64 = 0

    init(pcm: ArrayBuffer) {
        this.pcm = pcm
    }

    public open func invoke(err: ?BusinessException, data: ArrayBuffer): ?AudioDataCallbackResult {
        if (err.isSome() || offset >= pcm.byteLength) {
            return Some(AudioDataCallbackResult.Invalid)
        }
        let output = UInt8Array(data)
        let input = UInt8Array(pcm)
        for (i in 0..data.byteLength) {
            if (offset < pcm.byteLength) {
                output[i] = input[offset]
                offset += 1
            } else {
                output[i] = 0
            }
        }
        Some(AudioDataCallbackResult.Valid)
    }
}

func startPlayback(pcm: ArrayBuffer, callback: AsyncCallback<AudioRenderer>): Unit {
    let stream = AudioStreamInfo(AudioChannel.Channel1, AudioEncodingType.EncodingTypeRaw,
        AudioSampleFormat.SampleFormatS16le, AudioSamplingRate.SampleRate48000)
    let info = AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)
    createAudioRenderer(AudioRendererOptions(info, stream)) { createError, data =>
        if (let Some(renderer) <- data) {
            try {
                renderer.onWriteData(PcmWriter(pcm))
                renderer.start { startError, _ =>
                    if (startError.isSome()) {
                        renderer.release { _, _ => () }
                        callback(startError, None)
                    } else {
                        callback(None, Some(renderer))
                    }
                }
            } catch (e: BusinessException) {
                renderer.release { _, _ => () }
                callback(Some(e), None)
            }
        } else {
            callback(createError, None)
        }
    }
}

func stopPlayback(renderer: AudioRenderer, callback: AsyncCallback<Unit>): Unit {
    renderer.stop { stopError, _ =>
        if (stopError.isSome()) {
            callback(stopError, None)
        } else {
            renderer.release(callback)
        }
    }
}
```
