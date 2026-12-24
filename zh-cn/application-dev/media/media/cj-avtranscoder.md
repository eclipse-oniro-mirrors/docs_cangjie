# 使用AVTranscoder转码音视频

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

使用AVTranscoder可以将源媒体文件转码为指定编码格式和容器格式的输出文件。转码过程中可以调整视频分辨率、码率以及音视频编码格式。

转码的全流程包含：创建AVTranscoder实例，设置源文件描述符和目标文件描述符，配置转码参数，准备转码，开始转码，暂停/恢复/取消转码，释放资源。

## 开发步骤及注意事项

详细的API说明请参见[AVTranscoder API参考](../../reference/MediaKit/cj-apis-multimedia_media.md#class-avtranscoder)。

1. 使用createAVTranscoder()创建实例，创建完成后AVTranscoder进入Idle状态。

2. 设置监听事件。

   - onComplete：必要事件，监听转码完成。转码完成后需要调用release()释放实例。
   - onError：必要事件，监听转码错误。
   - onProgressUpdate：可选事件，监听转码进度，进度值为0到100的整数。

3. 设置源资源和目标资源：fdSrc使用AVFileDescriptor指定源媒体文件描述符，并保证offset和length与源文件一致；fdDst为目标媒体文件描述符，类型为Int32。

4. 配置转码参数：创建AVTranscoderConfig对象，设置输出文件的容器格式。视频和音频编码格式、码率、输出分辨率均为可选参数，未设置时使用默认值。

   > **说明：**
   >
   > - 当前输出容器格式支持MP4（视频转码）与M4A（纯音频转码），视频编码支持AVC和HEVC，音频编码支持AAC。
   >
   > - 输出文件需要在调用prepare()之前创建并保持打开状态，转码完成后才能关闭文件描述符。

5. 准备转码：调用prepare()，准备完成后才能调用start()。

6. 开始转码：调用start()。转码过程中可以调用pause()和resume()暂停和恢复，也可以调用cancel()取消本次转码。

7. 释放资源：转码完成或取消后调用release()销毁实例，并关闭输入输出文件描述符。

## 完整示例

参考以下示例，将HAP资源中的视频转码后写入应用沙箱。示例中的context为UIAbilityContext，获取方式请参见[获取UIAbility的上下文信息](../../application-models/cj-uiability-usage.md#获取uiability的上下文信息)。

<!-- compile -->

```cangjie
// index.cj
import kit.MediaKit.*
import kit.AbilityKit.UIAbilityContext
import kit.CoreFileKit.File
import kit.CoreFileKit.FileIo
import kit.CoreFileKit.OpenMode
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

var avTranscoder: ?AVTranscoder = None
var outputFile: ?File = None

class TranscoderCompleteCallback <: Callback0Argument {
    public init() {}

    public open func invoke(err: ?BusinessException): Unit {
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "transcode complete error: ${e.message}")
            return
        }
        Hilog.info(0, "MediaDemo", "transcode completed")
        releaseTranscoder()
    }
}

class TranscoderErrorCallback <: Callback0Argument {
    public init() {}

    public open func invoke(err: ?BusinessException): Unit {
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "transcoder error: ${e.code}, ${e.message}")
        }
    }
}

class TranscoderProgressCallback <: Callback1Argument<Int32> {
    public init() {}

    public open func invoke(err: ?BusinessException, progress: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "transcode progress: ${progress}")
        }
    }
}

func releaseTranscoder(): Unit {
    if (let Some(transcoder) <- avTranscoder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "release failed: ${e.message}")
                return
            }
            if (let Some(file) <- outputFile) {
                try {
                    FileIo.close(file)
                } catch (e: BusinessException) {
                    Hilog.error(0, "MediaDemo", "close file failed: ${e.message}")
                }
                outputFile = None
            }
            avTranscoder = None
            Hilog.info(0, "MediaDemo", "release transcoder succeeded")
        }
        transcoder.release(callback)
    }
}

func pauseTranscoding(): Unit {
    if (let Some(transcoder) <- avTranscoder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "pause failed: ${e.message}")
            }
        }
        transcoder.pause(callback)
    }
}

func resumeTranscoding(): Unit {
    if (let Some(transcoder) <- avTranscoder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "resume failed: ${e.message}")
            }
        }
        transcoder.resume(callback)
    }
}

func cancelTranscoding(): Unit {
    if (let Some(transcoder) <- avTranscoder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "cancel failed: ${e.message}")
            }
        }
        transcoder.cancel(callback)
    }
}

func startTranscoding(context: UIAbilityContext): Unit {
    try {
        outputFile = FileIo.open(context.filesDir + '/transcoded_example.mp4',
            mode: OpenMode.READ_WRITE | OpenMode.CREATE)
    } catch (e: BusinessException) {
        Hilog.error(0, "MediaDemo", "open output file failed: ${e.message}")
        return
    }
    let callback: AsyncCallback<AVTranscoder> = { err: Option<BusinessException>, data: Option<AVTranscoder> =>
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "createAVTranscoder failed: ${e.message}")
        } else if (let Some(transcoder) <- data) {
            avTranscoder = transcoder
            transcoder.onComplete(TranscoderCompleteCallback())
            transcoder.onError(TranscoderErrorCallback())
            transcoder.onProgressUpdate(TranscoderProgressCallback())
            try {
                let rawFd = context.resourceManager.getRawFd('input.mp4')
                transcoder.fdSrc = AVFileDescriptor(rawFd.fd, offset: rawFd.offset, length: rawFd.length)
                if (let Some(file) <- outputFile) {
                    transcoder.fdDst = file.fd
                }
            } catch (e: BusinessException) {
                Hilog.error(0, "MediaDemo", "set transcoder fd failed: ${e.message}")
            }
            let config = AVTranscoderConfig(
                fileFormat: Some(ContainerFormatType.CftMpeg4),
                videoCodec: Some(CodecMimeType.VideoAvc),
                audioCodec: Some(CodecMimeType.AudioAac)
            )
            let prepareCallback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
                if (let Some(e) <- err) {
                    Hilog.error(0, "MediaDemo", "prepare failed: ${e.message}")
                } else {
                    startTranscodeInternal()
                }
            }
            transcoder.prepare(config, prepareCallback)
        }
    }
    createAVTranscoder(callback)
}

func startTranscodeInternal(): Unit {
    if (let Some(transcoder) <- avTranscoder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "start failed: ${e.message}")
            } else {
                Hilog.info(0, "MediaDemo", "start transcoding succeeded")
            }
        }
        transcoder.start(callback)
    }
}
```
