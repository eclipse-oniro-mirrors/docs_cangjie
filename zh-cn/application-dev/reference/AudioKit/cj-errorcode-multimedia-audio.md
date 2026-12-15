# Audio 错误码

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

以下错误码可通过 `BusinessException.code` 读取。例如，创建录音对象失败时，可在 `createAudioCapturer()` 的完成回调读取错误码。查询单个接口可能返回的错误码时，请参见 [Audio API 参考](cj-apis-multimedia-audio.md)。

通用错误码请参见[通用错误码说明](../cj-errorcode-universal.md)。

## 6800101 无效入参

**错误信息**

Parameter verification failed.

参数校验失败。检查必填参数、枚举值和数值范围。

## 6800102 分配内存失败

**错误信息**

Memory allocation failure.

系统未能分配所需内存。释放不再使用的资源后，再按业务需要重试。

## 6800103 状态不支持

**错误信息**

Unsupported state.

当前状态不允许执行该操作。通过 `state` 查询状态，并在前一个生命周期操作完成后调用后续接口。

## 6800104 参数值不受支持

**错误信息**

Unsupported parameter value.

参数值超出接口支持范围，或者当前设备或音频流不支持该选项。检查接口的参数说明和实际设备能力。

## 6800105 处理超时

**错误信息**

Processing timeout.

音频操作在预期时间内未完成。查询当前状态并检查系统日志，再决定是否重试。

## 6800201 音频流数量达到上限

**错误信息**

Too many audio streams.

活动音频流数量达到系统上限。释放不再使用的录音或播放实例后再创建。

## 6800301 系统处理异常

**错误信息**

System error.

音频操作失败，可能涉及参数校验、权限、音频状态、焦点申请或底层服务处理。以接口的错误码说明和系统日志为准。例如，创建录音流时传入 `SourceTypeInvalid`，或麦克风权限未授予，都可能通过完成回调返回此错误。请检查录音源、PCM 参数和授权状态。
