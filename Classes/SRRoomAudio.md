# SRRoomAudio Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Declared in** SRRoomAudio.h<br />  
SRRoomAudio.m  

## Tasks

### Other Methods

[&ndash;&nbsp;initWithTuple:](#//api/name/initWithTuple:)  

[&ndash;&nbsp;setAudioPrep:](#//api/name/setAudioPrep:)  

[&ndash;&nbsp;removeAudioPrep:](#//api/name/removeAudioPrep:)  

[&ndash;&nbsp;enableMic](#//api/name/enableMic)  

[&ndash;&nbsp;unableMic](#//api/name/unableMic)  

[&ndash;&nbsp;enableSpeaker](#//api/name/enableSpeaker)  

[&ndash;&nbsp;unableSpeaker](#//api/name/unableSpeaker)  

[&ndash;&nbsp;muteWithIdArr:](#//api/name/muteWithIdArr:)  

[&ndash;&nbsp;muteWithId:](#//api/name/muteWithId:)  

[&ndash;&nbsp;unMuteWithIdArr:](#//api/name/unMuteWithIdArr:)  

[&ndash;&nbsp;unMuteWithId:](#//api/name/unMuteWithId:)  

[&ndash;&nbsp;startPullSpecificWithModel:](#//api/name/startPullSpecificWithModel:)  

[&ndash;&nbsp;stopPullSpecificWithModel:](#//api/name/stopPullSpecificWithModel:)  

[&ndash;&nbsp;isPullingSignal](#//api/name/isPullingSignal)  

[&ndash;&nbsp;isPublishingSignal](#//api/name/isPublishingSignal)  

[&ndash;&nbsp;isPullingWithId:](#//api/name/isPullingWithId:)  

[&ndash;&nbsp;pullingAccIdSet](#//api/name/pullingAccIdSet)  

[&ndash;&nbsp;startPublish](#//api/name/startPublish)  

[&ndash;&nbsp;stopPublish](#//api/name/stopPublish)  

[&ndash;&nbsp;startPullAllId](#//api/name/startPullAllId)  

[&ndash;&nbsp;stopPullAllId](#//api/name/stopPullAllId)  

[&ndash;&nbsp;startPullWithId:](#//api/name/startPullWithId:)  

[&ndash;&nbsp;startPullWithIdArr:](#//api/name/startPullWithIdArr:)  

[&ndash;&nbsp;stopPullWithId:](#//api/name/stopPullWithId:)  

[&ndash;&nbsp;stopPullWithIdArr:](#//api/name/stopPullWithIdArr:)  

[&ndash;&nbsp;setReverbMode:](#//api/name/setReverbMode:)  

[&ndash;&nbsp;disableLoopback](#//api/name/disableLoopback)  

[&ndash;&nbsp;muteStreamUserWithModel:](#//api/name/muteStreamUserWithModel:)  

[&ndash;&nbsp;unMuteStreamUserWithModel:](#//api/name/unMuteStreamUserWithModel:)  

[&ndash;&nbsp;volumeSubject](#//api/name/volumeSubject)  

[&ndash;&nbsp;disconnectSubject](#//api/name/disconnectSubject)  

[&ndash;&nbsp;reconnectSubject](#//api/name/reconnectSubject)  

[&ndash;&nbsp;voiceApertureSubject](#//api/name/voiceApertureSubject)  

[&ndash;&nbsp;publishEventCallback](#//api/name/publishEventCallback)  

[&ndash;&nbsp;getCaptureVolume](#//api/name/getCaptureVolume)  

[&ndash;&nbsp;setCaptureVolume:](#//api/name/setCaptureVolume:)  

[&ndash;&nbsp;setLoopbackVolume:](#//api/name/setLoopbackVolume:)  

[&ndash;&nbsp;setStreamRenderView:](#//api/name/setStreamRenderView:)  

[&ndash;&nbsp;updateConfigWithModel:](#//api/name/updateConfigWithModel:)  

[&ndash;&nbsp;videoFirstRenderCallback](#//api/name/videoFirstRenderCallback)  

[&ndash;&nbsp;onKictOutRoom](#//api/name/onKictOutRoom)  

[&ndash;&nbsp;switchToVideo:](#//api/name/switchToVideo:)  

[&ndash;&nbsp;switchToAudio](#//api/name/switchToAudio)  

[&ndash;&nbsp;onPullStreamFail](#//api/name/onPullStreamFail)  

[&ndash;&nbsp;onPullStreamSuccess](#//api/name/onPullStreamSuccess)  

[&ndash;&nbsp;onPublishStreamFail](#//api/name/onPublishStreamFail)  

[&ndash;&nbsp;onPublishStreamSuccess](#//api/name/onPublishStreamSuccess)  

[&ndash;&nbsp;sendSEIMessageWithDataDict:](#//api/name/sendSEIMessageWithDataDict:)  

[&ndash;&nbsp;setDeviceMode:](#//api/name/setDeviceMode:)  

### Other Methods

[&nbsp;&nbsp;isOnlyCurrent](#//api/name/isOnlyCurrent) *property* 

### Extension Methods

[&nbsp;&nbsp;isPublishByRisk](#//api/name/isPublishByRisk) *property* 

[&nbsp;&nbsp;streamId](#//api/name/streamId) *property* 

## Properties

<a name="//api/name/isOnlyCurrent" title="isOnlyCurrent"></a>
### isOnlyCurrent

是否只拉取当前房间内流
默认为NO, 可跨房间拉流连麦
设置为YES时, 只拉取本房间流

`@property (nonatomic, assign) BOOL isOnlyCurrent`

#### Discussion
是否只拉取当前房间内流
默认为NO, 可跨房间拉流连麦
设置为YES时, 只拉取本房间流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/isPublishByRisk" title="isPublishByRisk"></a>
### isPublishByRisk

是否可以由风控消息开启推流

`@property (nonatomic, assign) BOOL isPublishByRisk`

#### Discussion
是否可以由风控消息开启推流

#### Declared In
* `SRRoomAudio.m`

<a name="//api/name/streamId" title="streamId"></a>
### streamId

推流用stream id

`@property (nonatomic, copy) NSString *streamId`

#### Discussion
推流用stream id

#### Declared In
* `SRRoomAudio.m`

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/disableLoopback" title="disableLoopback"></a>
### disableLoopback

关闭耳返(仅支持有线耳机)

`- (BOOL)disableLoopback`

#### Return Value
是否成功

#### Discussion
关闭耳返(仅支持有线耳机)

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/disconnectSubject" title="disconnectSubject"></a>
### disconnectSubject

音频断开连接

`- (RACSubject *)disconnectSubject`

#### Discussion
音频断开连接

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/enableMic" title="enableMic"></a>
### enableMic

开麦克

`- (RACSignal *)enableMic`

#### Return Value
返回<a href="../Constants/SNCode.html">SNCode</a>

#### Discussion
开麦克

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/enableSpeaker" title="enableSpeaker"></a>
### enableSpeaker

使用扬声器

`- (RACSignal *)enableSpeaker`

#### Discussion
使用扬声器

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/getCaptureVolume" title="getCaptureVolume"></a>
### getCaptureVolume

获取采集音量，范围[0, 200]，默认100

`- (NSInteger)getCaptureVolume`

#### Discussion
获取采集音量，范围[0, 200]，默认100

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/initWithTuple:" title="initWithTuple:"></a>
### initWithTuple:

初始化方法

`- (instancetype)initWithTuple:(RACTuple *)*tuple*`

#### Parameters

*tuple*  
&nbsp;&nbsp;&nbsp;初始化元组， 包含sdk与config model  

#### Return Value
实例

#### Discussion
初始化方法

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/isPublishingSignal" title="isPublishingSignal"></a>
### isPublishingSignal

是否正在推流

`- (RACSignal *)isPublishingSignal`

#### Discussion
是否正在推流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/isPullingSignal" title="isPullingSignal"></a>
### isPullingSignal

是否正在拉流

`- (RACSignal *)isPullingSignal`

#### Discussion
是否正在拉流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/isPullingWithId:" title="isPullingWithId:"></a>
### isPullingWithId:

是否正在拉取该流

`- (BOOL)isPullingWithId:(NSString *)*idStr*`

#### Parameters

*idStr*  
&nbsp;&nbsp;&nbsp;流id  

#### Discussion
是否正在拉取该流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/muteStreamUserWithModel:" title="muteStreamUserWithModel:"></a>
### muteStreamUserWithModel:

网络请求
根据accId静音指定用户, 后台发送消息到房间内其他用户, 同时静音

`- (RACSignal *)muteStreamUserWithModel:(SRMuteStreamUserModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数model  

#### Discussion
网络请求
根据accId静音指定用户, 后台发送消息到房间内其他用户, 同时静音

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/muteWithId:" title="muteWithId:"></a>
### muteWithId:

静音流

`- (RACSignal *)muteWithId:(NSString *)*idStr*`

#### Parameters

*idStr*  
&nbsp;&nbsp;&nbsp;流Id  

#### Return Value
返回<a href="../Constants/SNCode.html">SNCode</a>

#### Discussion
静音流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/muteWithIdArr:" title="muteWithIdArr:"></a>
### muteWithIdArr:

静音流

`- (RACSignal *)muteWithIdArr:(NSArray&lt;NSString*&gt; *)*idArr*`

#### Parameters

*idArr*  
&nbsp;&nbsp;&nbsp;stream 流Id数组  

#### Discussion
静音流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/onKictOutRoom" title="onKictOutRoom"></a>
### onKictOutRoom

用户被踢出房间

`- (RACSubject *)onKictOutRoom`

#### Return Value
踢出房间的错误code

#### Discussion
用户被踢出房间

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/onPublishStreamFail" title="onPublishStreamFail"></a>
### onPublishStreamFail

推流失败，内部已经尝试重试但无法恢复，需要调用方主动发起重试。

`- (RACSubject *)onPublishStreamFail`

#### Return Value
元组，第一个值为sdkCode，
第二个值为一个json对象：streamId: 流id

#### Discussion
推流失败，内部已经尝试重试但无法恢复，需要调用方主动发起重试。

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/onPublishStreamSuccess" title="onPublishStreamSuccess"></a>
### onPublishStreamSuccess

推流成功

`- (RACSubject *)onPublishStreamSuccess`

#### Return Value
<a href="#//api/name/streamId">streamId</a>

#### Discussion
推流成功

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/onPullStreamFail" title="onPullStreamFail"></a>
### onPullStreamFail

拉流失败，内部已经尝试重试但无法恢复，需要调用方主动发起重试。

`- (RACSubject *)onPullStreamFail`

#### Return Value
元组，第一个值为sdkCode，
第二个值为一个json对象：streamType: 流类型(1：混流，2：单流)
streamId: 流id

#### Discussion
拉流失败，内部已经尝试重试但无法恢复，需要调用方主动发起重试。

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/onPullStreamSuccess" title="onPullStreamSuccess"></a>
### onPullStreamSuccess

拉流成功

`- (RACSubject *)onPullStreamSuccess`

#### Return Value
<a href="#//api/name/streamId">streamId</a>

#### Discussion
拉流成功

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/publishEventCallback" title="publishEventCallback"></a>
### publishEventCallback

推流时间回调，事件参考 <a href="../Constants/SNPublishEvent.html">SNPublishEvent</a>

`- (RACSubject *)publishEventCallback`

#### Discussion
推流时间回调，事件参考 <a href="../Constants/SNPublishEvent.html">SNPublishEvent</a>

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/pullingAccIdSet" title="pullingAccIdSet"></a>
### pullingAccIdSet

获取正在拉取流的accId 集合

`- (NSSet&lt;NSString*&gt; *)pullingAccIdSet`

#### Discussion
获取正在拉取流的accId 集合

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/reconnectSubject" title="reconnectSubject"></a>
### reconnectSubject

音频重新连接成功

`- (RACSubject *)reconnectSubject`

#### Discussion
音频重新连接成功

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/removeAudioPrep:" title="removeAudioPrep:"></a>
### removeAudioPrep:

移除音频预处理

`- (void)removeAudioPrep:(id&lt;SNAudioPrepProtocol&gt;)*processor*`

#### Discussion
移除音频预处理

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/sendSEIMessageWithDataDict:" title="sendSEIMessageWithDataDict:"></a>
### sendSEIMessageWithDataDict:

发送SEI信令消息

`- (void)sendSEIMessageWithDataDict:(NSDictionary *)*dataDict*`

#### Discussion
发送SEI信令消息

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/setAudioPrep:" title="setAudioPrep:"></a>
### setAudioPrep:

设置音频预处理类

`- (void)setAudioPrep:(id&lt;SNAudioPrepProtocol&gt;)*processor*`

#### Parameters

*processor*  
&nbsp;&nbsp;&nbsp;必须实现 <a href="../Protocols/SNAudioPrepProtocol.html">SNAudioPrepProtocol</a>
需保证在"推拉流/媒体播放器播放"前设置，推拉流后再次设置无效  

#### Discussion
设置音频预处理类

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/setCaptureVolume:" title="setCaptureVolume:"></a>
### setCaptureVolume:

设置采集音量，范围[0, 200]

`- (void)setCaptureVolume:(NSInteger)*volume*`

#### Discussion
设置采集音量，范围[0, 200]

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/setDeviceMode:" title="setDeviceMode:"></a>
### setDeviceMode:

设置上麦模式

`- (void)setDeviceMode:(SRDeviceMode)*mode*`

#### Parameters

*mode*  
&nbsp;&nbsp;&nbsp;模式，参见 <a href="../Constants/SRDeviceMode.html"><code>SRDeviceMode</code></a>，默认是 SRDeviceModeGeneral  

#### Discussion
设置上麦模式

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/setLoopbackVolume:" title="setLoopbackVolume:"></a>
### setLoopbackVolume:

设置耳返音量，范围[0, 200]

`- (void)setLoopbackVolume:(NSInteger)*volume*`

#### Discussion
设置耳返音量，范围[0, 200]

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/setReverbMode:" title="setReverbMode:"></a>
### setReverbMode:

设置音效

`- (BOOL)setReverbMode:(SNVoiceReverbMode)*mode*`

#### Parameters

*mode*  
&nbsp;&nbsp;&nbsp;参考 <a href="../Constants/SNVoiceReverbMode.html">SNVoiceReverbMode</a>  

#### Return Value
是否设置成功

#### Discussion
设置音效

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/setStreamRenderView:" title="setStreamRenderView:"></a>
### setStreamRenderView:

设置拉流时渲染视频的 view
可以为空，为空时，代表不再渲染视频
NOTE: 内部不会强持有该 view

`- (void)setStreamRenderView:(UIView *)*view*`

#### Discussion
设置拉流时渲染视频的 view
可以为空，为空时，代表不再渲染视频
NOTE: 内部不会强持有该 view

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/startPublish" title="startPublish"></a>
### startPublish

开始推流
返回推流 id

`- (RACSignal *)startPublish`

#### Discussion
开始推流
返回推流 id

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/startPullAllId" title="startPullAllId"></a>
### startPullAllId

拉取房间内所有流

`- (RACSignal *)startPullAllId`

#### Discussion
拉取房间内所有流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/startPullSpecificWithModel:" title="startPullSpecificWithModel:"></a>
### startPullSpecificWithModel:

网络请求
指定用户拉取指定流

`- (RACSignal *)startPullSpecificWithModel:(SRSpecificStreamModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;流模型  

#### Discussion
网络请求
指定用户拉取指定流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/startPullWithId:" title="startPullWithId:"></a>
### startPullWithId:

开始拉流

`- (RACSignal *)startPullWithId:(NSString *)*idStr*`

#### Parameters

*idStr*  
&nbsp;&nbsp;&nbsp;streamId或accId  

#### Discussion
开始拉流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/startPullWithIdArr:" title="startPullWithIdArr:"></a>
### startPullWithIdArr:

拉多条流

`- (RACSignal *)startPullWithIdArr:(NSArray&lt;NSString*&gt; *)*idArr*`

#### Parameters

*idArr*  
&nbsp;&nbsp;&nbsp;id数组  

#### Return Value
返回<a href="../Constants/SNCode.html">SNCode</a>

#### Discussion
拉多条流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/stopPublish" title="stopPublish"></a>
### stopPublish

停止推流

`- (RACSignal *)stopPublish`

#### Discussion
停止推流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/stopPullAllId" title="stopPullAllId"></a>
### stopPullAllId

停止所有现正在拉取流

`- (RACSignal *)stopPullAllId`

#### Discussion
停止所有现正在拉取流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/stopPullSpecificWithModel:" title="stopPullSpecificWithModel:"></a>
### stopPullSpecificWithModel:

网络请求
指定用户不拉取指定流

`- (RACSignal *)stopPullSpecificWithModel:(SRSpecificNotStreamModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;流模型  

#### Discussion
网络请求
指定用户不拉取指定流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/stopPullWithId:" title="stopPullWithId:"></a>
### stopPullWithId:

停止拉流

`- (RACSignal *)stopPullWithId:(NSString *)*idStr*`

#### Parameters

*idStr*  
&nbsp;&nbsp;&nbsp;streamId或accId  

#### Return Value
返回<a href="../Constants/SNCode.html">SNCode</a>

#### Discussion
停止拉流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/stopPullWithIdArr:" title="stopPullWithIdArr:"></a>
### stopPullWithIdArr:

停止拉多条流

`- (RACSignal *)stopPullWithIdArr:(NSArray&lt;NSString*&gt; *)*idArr*`

#### Parameters

*idArr*  
&nbsp;&nbsp;&nbsp;id数组  

#### Return Value
返回<a href="../Constants/SNCode.html">SNCode</a>

#### Discussion
停止拉多条流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/switchToAudio" title="switchToAudio"></a>
### switchToAudio

将推流模式设置为纯音频

`- (RACSignal *)switchToAudio`

#### Discussion
将推流模式设置为纯音频

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/switchToVideo:" title="switchToVideo:"></a>
### switchToVideo:

将推流模式设置为视频模式

`- (RACSignal *)switchToVideo:(CGSize)*size*`

#### Parameters

*size*  
&nbsp;&nbsp;&nbsp;视频宽高，不能为 0  

#### Discussion
将推流模式设置为视频模式

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/unMuteStreamUserWithModel:" title="unMuteStreamUserWithModel:"></a>
### unMuteStreamUserWithModel:

网络请求
根据accId取消静音指定用户, 后台发送消息到房间内其他用户, 同时取消静音

`- (RACSignal *)unMuteStreamUserWithModel:(SRUnMuteStreamUserModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;静音用户模型  

#### Discussion
网络请求
根据accId取消静音指定用户, 后台发送消息到房间内其他用户, 同时取消静音

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/unMuteWithId:" title="unMuteWithId:"></a>
### unMuteWithId:

取消静音流

`- (RACSignal *)unMuteWithId:(NSString *)*idStr*`

#### Parameters

*idStr*  
&nbsp;&nbsp;&nbsp;流Id  

#### Return Value
返回<a href="../Constants/SNCode.html">SNCode</a>

#### Discussion
取消静音流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/unMuteWithIdArr:" title="unMuteWithIdArr:"></a>
### unMuteWithIdArr:

取消静音流

`- (RACSignal *)unMuteWithIdArr:(NSArray&lt;NSString*&gt; *)*idArr*`

#### Parameters

*idArr*  
&nbsp;&nbsp;&nbsp;stream 流Id数组  

#### Return Value
返回<a href="../Constants/SNCode.html">SNCode</a>

#### Discussion
取消静音流

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/unableMic" title="unableMic"></a>
### unableMic

关麦克

`- (RACSignal *)unableMic`

#### Return Value
返回<a href="../Constants/SNCode.html">SNCode</a>

#### Discussion
关麦克

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/unableSpeaker" title="unableSpeaker"></a>
### unableSpeaker

关闭扬声器, 使用听筒

`- (RACSignal *)unableSpeaker`

#### Discussion
关闭扬声器, 使用听筒

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/updateConfigWithModel:" title="updateConfigWithModel:"></a>
### updateConfigWithModel:

更新配置

`- (void)updateConfigWithModel:(SNConfigModel *)*model*`

#### Discussion
更新配置

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/videoFirstRenderCallback" title="videoFirstRenderCallback"></a>
### videoFirstRenderCallback

视频模式下，第一次开始渲染视频时的回调

`- (RACSubject *)videoFirstRenderCallback`

#### Discussion
视频模式下，第一次开始渲染视频时的回调

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/voiceApertureSubject" title="voiceApertureSubject"></a>
### voiceApertureSubject

他人说话光圈回调

`- (RACSignal *)voiceApertureSubject`

#### Discussion
他人说话光圈回调

#### Declared In
* `SRRoomAudio.h`

<a name="//api/name/volumeSubject" title="volumeSubject"></a>
### volumeSubject

推流音量回调

`- (RACSubject *)volumeSubject`

#### Discussion
推流音量回调

#### Declared In
* `SRRoomAudio.h`

