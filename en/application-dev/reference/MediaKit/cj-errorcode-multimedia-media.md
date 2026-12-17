# Media Error Codes

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

> **Note:**
>
> The following describes only the module-specific error codes. For general error codes, please refer to the [Universal Error Code Documentation](../cj-errorcode-universal.md).

## 5400101 Memory Allocation Failed

**Error Message**

No memory.

**Error Description**

Failed to allocate memory.

**Possible Causes**

1. The number of instances exceeds 16.
2. A null pointer occurred due to failure in the `new` or `malloc` process.

**Resolution Steps**

Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5400102 Operation Not Allowed in Current State Machine

**Error Message**

Operation not allowed.

**Error Description**

The current operation is not permitted.

**Possible Causes**

The current state machine does not support this operation.

**Resolution Steps**

Verify whether the current state supports the operation. Switch the instance to the correct state to perform the proper operation.

## 5400103 I/O Error Occurred

**Error Message**

I/O error.

**Error Description**

An I/O error occurred.

**Possible Causes**

Data interaction issues between the media module and other modules (graphics, audio, network, HDI, camera).

**Resolution Steps**

Check if the network is functioning properly. Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5400104 Operation Timeout

**Error Message**

Operation timeout.

**Error Description**

The operation timed out.

**Possible Causes**

1. Network timeout. The default network timeout is 15 seconds, starting from the event reporting after buffering begins. This error is reported upon timeout.
2. Timeout when accessing other modules.

**Resolution Steps**

1. Check if the network is functioning properly.
2. Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5400105 Playback Service Died

**Error Message**

Service died.

**Error Description**

The playback service died.

**Possible Causes**

The playback service died.

**Resolution Steps**

Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5400106 Unsupported Format

**Error Message**

Unsupported format.

**Error Description**

The format is not supported.

**Possible Causes**

Unsupported file or format.

**Resolution Steps**

The currently used format is not supported. The user must switch to a supported format.

## 5400107 Audio Focus Conflict

**Error Message**

Audio interrupted.

**Error Description**

Recording failed due to audio focus conflict.

**Possible Causes**

Another process has occupied the audio focus, making it unavailable.

**Resolution Steps**

Destroy the current instance and check if another process is currently recording. If the occupying process can be stopped, recreate the instance.

## 5400108 Parameter Value Out of Range

**Error Message**

The parameter check failed, parameter value out of range.

**Error Description**

The parameter check fails because the value is beyond the allowable range.

**Possible Causes**

The value of the parameter exceeds the expected range.

**Resolution Steps**

Adjust the parameter value to fall within the acceptable range.

## 5410002 Seek in SEEK_CONTINUOUS Mode Is Not Supported

**Error Message**

Seek continuous is unsupported.

**Error Description**

The media source or device does not support the seek operation in SEEK_CONTINUOUS mode.

**Possible Causes**

The media source or device does not support the seek operation in SEEK_CONTINUOUS mode.

**Resolution Steps**

1. This error code informs the client of the behavior when seeking is not supported in SEEK_CONTINUOUS mode. The client does not need to handle this.

## 5410003 Super Resolution Is Not Supported

**Error Message**

Super resolution not supported.

**Error Description**

The media source or device does not support super resolution.

**Possible Causes**

Super resolution is available only for non-HDR and non-DRM videos with a resolution of 1080p or lower. If the media source does not meet the super resolution requirements or the current device does not support super resolution, this error is reported when an API related to super resolution is called.

**Resolution Steps**

Do not call super resolution related APIs for the media source on the current device.

## 5411001 Host Resolution or Connection Error

**Error Message**

Can not find host.

**Error Description**

Failed to resolve or connect to the server address.

**Possible Causes**

1. Incorrect server address.
2. Failed to resolve the server address.

**Resolution Steps**

The current server address is incorrect or cannot be resolved. Use a different server address.

## 5411002 Network Connection Timeout

**Error Message**

Connection time out.

**Error Description**

Network connection timed out.

**Possible Causes**

Network anomaly.

**Resolution Steps**

1. Check if the network is functioning properly.
2. Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5411003 Data or Link Anomaly Due to Network Issues

**Error Message**

NetWork abnormal.

**Error Description**

Data or link anomaly caused by network issues.

**Possible Causes**

Network anomaly.

**Resolution Steps**

Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5411004 Network Disabled

**Error Message**

NetWork unavailable.

**Error Description**

Error caused by disabled network.

**Possible Causes**

Network is disabled.

**Resolution Steps**

1. Check if the network is disabled.
2. Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5411005 No Permission, Access Denied

**Error Message**

No permission.

**Error Description**

No access permission.

**Possible Causes**

No access permission.

**Resolution Steps**

1. Verify if access permission is granted.
2. Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5411006 Client Request Parameter Error or Exceeds Processing Capacity

**Error Message**

Network access denied.

**Error Description**

Client request parameters are incorrect or exceed processing capacity.

**Possible Causes**

Client request parameters are incorrect or exceed processing capacity.

**Resolution Steps**

1. Verify if the request parameters are correct.
2. Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5411007 No Available Resources

**Error Message**

Cannot find available network resources.

**Error Description**

No available network resources.

**Possible Causes**

Server address anomaly.

**Resolution Steps**

1. Check if the server address is correct.
2. Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5411008 Server Failed to Validate Client Certificate

**Error Message**

SSL client cert needed.

**Error Description**

SSL client is untrusted. Server failed to validate the client certificate.

**Possible Causes**

No certificate provided, invalid certificate, or expired certificate.

**Resolution Steps**

1. Verify if the SSL certificate is valid.
2. Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5411009 SSL Connection Failed

**Error Message**

SSL connection failed.

**Error Description**

SSL connection failed.

**Possible Causes**

SSL connection failed.

**Resolution Steps**

1. Check if the SSL connection has expired.
2. Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5411010 Client Failed to Validate Server Certificate

**Error Message**

SSL server cert needed.

**Error Description**

SSL server is untrusted. Client failed to validate the server certificate.

**Possible Causes**

No certificate provided, invalid certificate, or expired certificate.

**Resolution Steps**

1. Verify if the SSL certificate is valid.
2. Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5411011 Request Not Supported Due to Network Protocol Issues

**Error Message**

Unsupported request.

**Error Description**

Client request parameters are incorrect or exceed processing capacity.

**Possible Causes**

Client request parameters are incorrect or exceed processing capacity.

**Resolution Steps**

1. Verify if the client request parameters are correct.
2. Destroy the current instance and recreate it. If recreation fails, stop the related operations.

## 5411012 Request Not Supported Due to HTTP Plaintext Interception

**Error Message**

Http cleartext traffic is not permitted.

**Error Description**

HTTP plaintext access is not allowed.

**Possible Causes**

The client has configured **forbidding HTTP plaintext access** for the related domain name in the **network_config.json** file.

**Resolution Steps**

1. Check whether HTTP plaintext access interception is performed for the related domain name in the **network_config.json** file.
2. If interception is not required, configure the domain name permission by referring to the plain text HTTP access permission configuration.
