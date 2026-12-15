# Audio Error Codes

<!--Del-->
> **NOTE**
>
> This feature is in beta.
<!--DelEnd-->

Read these codes from `BusinessException.code`. For example, when audio capture creation fails, read the error in the `createAudioCapturer()` completion callback. See the [Audio API reference](cj-apis-multimedia-audio.md) for the errors each API can report.

See [Universal Error Codes](../cj-errorcode-universal.md) for common error codes.

## 6800101 Invalid Parameter

**Error Message**

Parameter verification failed.

Parameter validation failed. Check the required arguments, enum values, and numeric ranges.

## 6800102 Memory Allocation Failure

**Error Message**

Memory allocation failure.

The required memory could not be allocated. Release unused resources before retrying if needed.

## 6800103 Unsupported State

**Error Message**

Unsupported state.

The operation is unavailable in the current state. Check `state` and wait for the preceding lifecycle operation to complete.

## 6800104 Unsupported Parameter Value

**Error Message**

Unsupported parameter value.

The value is outside the supported range or the current device or audio stream does not support the option. Check the API parameter description and device capabilities.

## 6800105 Processing Timeout

**Error Message**

Processing timeout.

The audio operation did not finish within the expected time. Check the current state and system logs before deciding whether to retry.

## 6800201 Too Many Audio Streams

**Error Message**

Too many audio streams.

The system limit for audio streams has been reached. Release unused capture or playback instances before creating another.

## 6800301 System Error

**Error Message**

System error.

The audio operation failed. Possible causes include parameter validation, permissions, stream state, audio focus, or an underlying service error. Check the API's error description and the system logs. For example, if `SourceTypeInvalid` is passed or microphone permission has not been granted, creating a capture stream can report this error in its completion callback. Verify the source, PCM settings, and permission status.
