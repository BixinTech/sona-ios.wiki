# SNAudioRetry Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Declared in** SNAudioRetry.h<br />  
SNAudioRetry.m  

## Tasks

### 

[&ndash;&nbsp;checkAndRetryToPullStream:isMixed:](#//api/name/checkAndRetryToPullStream:isMixed:)  

[&ndash;&nbsp;retryToPublishStream:](#//api/name/retryToPublishStream:)  

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/checkAndRetryToPullStream:isMixed:" title="checkAndRetryToPullStream:isMixed:"></a>
### checkAndRetryToPullStream:isMixed:

检查是否可以拉流重试，如果命中重试策略，内部会主动去重试拉流一次

`- (BOOL)checkAndRetryToPullStream:(NSString *)*streamId* isMixed:(BOOL)*isMixed*`

#### Parameters

*streamId*  
&nbsp;&nbsp;&nbsp;流id  

*isMixed*  
&nbsp;&nbsp;&nbsp;是否是混流  

#### Return Value
是否在重试

#### Discussion
检查是否可以拉流重试，如果命中重试策略，内部会主动去重试拉流一次

#### Declared In
* `SNAudioRetry.h`

<a name="//api/name/retryToPublishStream:" title="retryToPublishStream:"></a>
### retryToPublishStream:

检查是否可以推流重试，如果命中重试策略，内部会主动去重试推流一次

`- (BOOL)retryToPublishStream:(NSString *)*streamId*`

#### Parameters

*streamId*  
&nbsp;&nbsp;&nbsp;流id  

#### Return Value
是否在重试

#### Discussion
检查是否可以推流重试，如果命中重试策略，内部会主动去重试推流一次

#### Declared In
* `SNAudioRetry.h`

