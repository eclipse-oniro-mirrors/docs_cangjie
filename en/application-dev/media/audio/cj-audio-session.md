# Audio Session and Device Management

<!--Del-->
> **NOTE**
>
> This feature is in beta.
<!--DelEnd-->


Call [getAudioManager()](../../reference/AudioKit/cj-apis-multimedia-audio.md#func-getaudiomanager) to access audio session, routing, volume, and stream management.

## Development Steps

1. Call `getSessionManager()` to obtain the session manager. Set a concurrency mode with [AudioSessionStrategy](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiosessionstrategy) and call `activateAudioSession()`. For example, `ConcurrencyMixWithOthers` requests mixing with other streams that can play concurrently. The system handles focus, concurrency, and routing based on the current audio scenario and policy.
2. Call `onAudioSessionDeactivated()` to listen for session deactivation. Check the event's `reason` when handling focus preemption or a session timeout.
3. Call `getRoutingManager()` to obtain the routing manager. Use `getDevicesSync()` with a [DeviceFlag](../../reference/AudioKit/cj-apis-multimedia-audio.md#enum-deviceflag) to query input or output devices. Use `onDeviceChange()` to listen for device connections and disconnections. `DeviceChangeAction.deviceDescriptors` describes the devices involved in the change.
4. At the end of the operation, unsubscribe using the callback objects registered earlier and call `deactivateAudioSession()`. Omitting the callback argument from an `off…` method clears all listeners for the event.

Manager accessors and device queries can return `None`. Unwrap the result before using it.

## Complete Example

The example queries output devices and registers listeners for session deactivation and device changes. Keep the managers obtained from the same `AudioManager` and the listener objects so that you can remove the individual subscriptions later.

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.*
import kit.CangjieKit.{AsyncCallback, BusinessException, Callback1Argument}
import kit.PerformanceAnalysisKit.Hilog

func queryAudioInfo(manager: AudioManager): Unit {
    if (let Some(routing) <- manager.getRoutingManager() &&
        let Some(devices) <- routing.getDevicesSync(DeviceFlag.OutputDevicesFlag)) {
        for (device in devices) {
            Hilog.info(0, "AudioDemo", "Output device: ${device.deviceType}")
        }
    } else {
        Hilog.error(0, "AudioDemo", "Unable to query output devices")
    }
}

func activateSession(session: AudioSessionManager, routing: AudioRoutingManager,
    sessionListener: Callback1Argument<AudioSessionDeactivatedEvent>,
    deviceListener: Callback1Argument<DeviceChangeAction>, callback: AsyncCallback<Unit>): Unit {
    session.onAudioSessionDeactivated(sessionListener)
    routing.onDeviceChange(DeviceFlag.OutputDevicesFlag, deviceListener)
    let strategy = AudioSessionStrategy(AudioConcurrencyMode.ConcurrencyMixWithOthers)
    session.activateAudioSession(strategy, callback)
}

func deactivateSession(session: AudioSessionManager, routing: AudioRoutingManager,
    sessionListener: Callback1Argument<AudioSessionDeactivatedEvent>,
    deviceListener: Callback1Argument<DeviceChangeAction>, callback: AsyncCallback<Unit>): Unit {
    routing.offDeviceChange(callback: Some(deviceListener))
    session.offAudioSessionDeactivated(callback: Some(sessionListener))
    session.deactivateAudioSession(callback)
}
```
