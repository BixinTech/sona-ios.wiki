# SNZGAudio Class Reference

&nbsp;&nbsp;**Inherits from** <a href="../Classes/SNAudio.html">SNAudio</a> :   
NSObject  
&nbsp;&nbsp;**Declared in** SNZGAudio.h<br />  
SNZGAudio.mm  

## Tasks

### Other Methods

[&ndash;&nbsp;initWithConfigModel:](#//api/name/initWithConfigModel:)  

[&ndash;&nbsp;updateConfigModel:](#//api/name/updateConfigModel:)  

[&ndash;&nbsp;enter](#//api/name/enter)  

[&ndash;&nbsp;beenEntered](#//api/name/beenEntered)  

[&ndash;&nbsp;reEnter](#//api/name/reEnter)  

[&ndash;&nbsp;leave](#//api/name/leave)  

[&ndash;&nbsp;startPublishWithId:](#//api/name/startPublishWithId:)  

[&ndash;&nbsp;stopPublish](#//api/name/stopPublish)  

[&ndash;&nbsp;startPullWithId:](#//api/name/startPullWithId:)  

[&ndash;&nbsp;startPullWithIdArr:](#//api/name/startPullWithIdArr:)  

[&ndash;&nbsp;startPullAllId](#//api/name/startPullAllId)  

[&ndash;&nbsp;stopPullWithId:](#//api/name/stopPullWithId:)  

[&ndash;&nbsp;stopPullWithIdArr:](#//api/name/stopPullWithIdArr:)  

[&ndash;&nbsp;stopPullAllId](#//api/name/stopPullAllId)  

[&ndash;&nbsp;enableMic](#//api/name/enableMic)  

[&ndash;&nbsp;unableMic](#//api/name/unableMic)  

[&ndash;&nbsp;enableSpeaker](#//api/name/enableSpeaker)  

[&ndash;&nbsp;unableSpeaker](#//api/name/unableSpeaker)  

[&ndash;&nbsp;muteWithId:](#//api/name/muteWithId:)  

[&ndash;&nbsp;unMuteWithId:](#//api/name/unMuteWithId:)  

[&ndash;&nbsp;muteWithIdArr:](#//api/name/muteWithIdArr:)  

[&ndash;&nbsp;unMuteWithIdArr:](#//api/name/unMuteWithIdArr:)  

[&ndash;&nbsp;isPullingWithId:](#//api/name/isPullingWithId:)  

[&ndash;&nbsp;pullingAccIdSet](#//api/name/pullingAccIdSet)  

[&ndash;&nbsp;allStreamSet](#//api/name/allStreamSet)  

[&ndash;&nbsp;isPullingSignal](#//api/name/isPullingSignal)  

[&ndash;&nbsp;isPublishingSignal](#//api/name/isPublishingSignal)  

[&ndash;&nbsp;isPublishing](#//api/name/isPublishing)  

[&ndash;&nbsp;enableLoopback](#//api/name/enableLoopback)  

[&ndash;&nbsp;disableLoopback](#//api/name/disableLoopback)  

[&ndash;&nbsp;setReverbMode:](#//api/name/setReverbMode:)  

[&ndash;&nbsp;setStreamRenderView:](#//api/name/setStreamRenderView:)  

[&ndash;&nbsp;setCaptureVolume:](#//api/name/setCaptureVolume:)  

[&ndash;&nbsp;getCaptureVolume](#//api/name/getCaptureVolume)  

[&ndash;&nbsp;setLoopbackVolume:](#//api/name/setLoopbackVolume:)  

[&ndash;&nbsp;uploadSDKLog](#//api/name/uploadSDKLog)  

[&ndash;&nbsp;setDeviceMode:](#//api/name/setDeviceMode:)  

[&ndash;&nbsp;setAudioPrep:](#//api/name/setAudioPrep:)  

[&ndash;&nbsp;removeAudioPrep:](#//api/name/removeAudioPrep:)  

[&ndash;&nbsp;sendSEIMessageWithDataDict:](#//api/name/sendSEIMessageWithDataDict:)  

[&ndash;&nbsp;volumeSubject](#//api/name/volumeSubject)  

[&ndash;&nbsp;disconnectSubject](#//api/name/disconnectSubject)  

[&ndash;&nbsp;reconnectSubject](#//api/name/reconnectSubject)  

[&ndash;&nbsp;voiceApertureSubject](#//api/name/voiceApertureSubject)  

[&ndash;&nbsp;publishEventCallback](#//api/name/publishEventCallback)  

[&ndash;&nbsp;onReceiveMediaSideInfo](#//api/name/onReceiveMediaSideInfo)  

[&ndash;&nbsp;videoFirstRenderCallback](#//api/name/videoFirstRenderCallback)  

[&ndash;&nbsp;onPullStreamFail](#//api/name/onPullStreamFail)  

[&ndash;&nbsp;onKickOutRoom](#//api/name/onKickOutRoom)  

[&ndash;&nbsp;onPullStreamSuccess](#//api/name/onPullStreamSuccess)  

[&ndash;&nbsp;onPublishStreamSuccess](#//api/name/onPublishStreamSuccess)  

[&ndash;&nbsp;onNeedCheckConfig](#//api/name/onNeedCheckConfig)  

### Extension Methods

[&nbsp;&nbsp;entered](#//api/name/entered) *property* 

[&nbsp;&nbsp;loginRoom](#//api/name/loginRoom) *property* 

[&nbsp;&nbsp;loginingRoom](#//api/name/loginingRoom) *property* 

[&nbsp;&nbsp;volumeSubject](#//api/name/volumeSubject) *property* 

[&nbsp;&nbsp;disconnectSubject](#//api/name/disconnectSubject) *property* 

[&nbsp;&nbsp;reconnectSubject](#//api/name/reconnectSubject) *property* 

[&nbsp;&nbsp;voiceApertureSubject](#//api/name/voiceApertureSubject) *property* 

[&nbsp;&nbsp;publishEventCallback](#//api/name/publishEventCallback) *property* 

[&nbsp;&nbsp;videoFirstRenderCallback](#//api/name/videoFirstRenderCallback) *property* 

[&nbsp;&nbsp;onPublishStreamSuccess](#//api/name/onPublishStreamSuccess) *property* 

[&nbsp;&nbsp;onPullStreamFail](#//api/name/onPullStreamFail) *property* 

[&nbsp;&nbsp;onPullStreamSuccess](#//api/name/onPullStreamSuccess) *property* 

[&nbsp;&nbsp;onKickOutRoom](#//api/name/onKickOutRoom) *property* 

[&nbsp;&nbsp;onNeedCheckConfig](#//api/name/onNeedCheckConfig) *property* 

[&nbsp;&nbsp;onReceiveMediaSideInfo](#//api/name/onReceiveMediaSideInfo) *property* 

## Properties

<a name="//api/name/disconnectSubject" title="disconnectSubject"></a>
### disconnectSubject

音频断开连接

`@property (nonatomic, strong) RACSubject *disconnectSubject`

#### Discussion
音频断开连接

#### Declared In
* `SNAudio.h`

<a name="//api/name/entered" title="entered"></a>
### entered

是否在sonaRoom。不一定登录了zegoRoom，拉混流的情况下，未登录zego也是true

`@property (nonatomic, assign) BOOL entered`

#### Discussion
是否在sonaRoom。不一定登录了zegoRoom，拉混流的情况下，未登录zego也是true

#### Declared In
* `SNZGAudio.mm`

<a name="//api/name/loginRoom" title="loginRoom"></a>
### loginRoom

是否登录了zegoRoom

`@property (nonatomic, assign, getter=isLoginRoom) BOOL loginRoom`

#### Discussion
是否登录了zegoRoom

#### Declared In
* `SNZGAudio.mm`

<a name="//api/name/loginingRoom" title="loginingRoom"></a>
### loginingRoom

正在登录房间

`@property (nonatomic, assign, getter=isLoginingRoom) BOOL loginingRoom`

#### Discussion
正在登录房间

#### Declared In
* `SNZGAudio.mm`

<a name="//api/name/onKickOutRoom" title="onKickOutRoom"></a>
### onKickOutRoom

被踢出房间

`@property (nonatomic, strong) RACSubject *onKickOutRoom`

#### Discussion
被踢出房间

#### Declared In
* `SNAudio.h`

<a name="//api/name/onNeedCheckConfig" title="onNeedCheckConfig"></a>
### onNeedCheckConfig

拉流出错时，内部判定需要检查当前配置的回调。

`@property (nonatomic, strong) RACSubject *onNeedCheckConfig`

#### Return Value
true

#### Discussion
拉流出错时，内部判定需要检查当前配置的回调。

#### Declared In
* `SNAudio.h`

<a name="//api/name/onPublishStreamSuccess" title="onPublishStreamSuccess"></a>
### onPublishStreamSuccess

推流成功

`@property (nonatomic, strong) RACSubject *onPublishStreamSuccess`

#### Return Value
streamId

#### Discussion
推流成功

#### Declared In
* `SNAudio.h`

<a name="//api/name/onPullStreamFail" title="onPullStreamFail"></a>
### onPullStreamFail

拉流失败，内部已经尝试重试但无法恢复，需要调用方主动发起重试。

`@property (nonatomic, strong) RACSubject *onPullStreamFail`

#### Return Value
元组，第一个值为sdkCode，
              第二个值为一个json对象：streamType: 流类型(1：混流，2：单流)
                                 streamId: 流id

#### Discussion
拉流失败，内部已经尝试重试但无法恢复，需要调用方主动发起重试。

#### Declared In
* `SNAudio.h`

<a name="//api/name/onPullStreamSuccess" title="onPullStreamSuccess"></a>
### onPullStreamSuccess

拉流成功

`@property (nonatomic, strong) RACSubject *onPullStreamSuccess`

#### Return Value
streamId

#### Discussion
拉流成功

#### Declared In
* `SNAudio.h`

<a name="//api/name/onReceiveMediaSideInfo" title="onReceiveMediaSideInfo"></a>
### onReceiveMediaSideInfo

收到 SEI 消息回调

`@property (nonatomic, strong) RACSubject *onReceiveMediaSideInfo`

#### Discussion
收到 SEI 消息回调

#### Declared In
* `SNAudio.h`

<a name="//api/name/publishEventCallback" title="publishEventCallback"></a>
### publishEventCallback

推流事件回调，事件参考 @see <a href="../Constants/SNPublishEvent.html">SNPublishEvent</a>

`@property (nonatomic, strong) RACSubject *publishEventCallback`

#### Discussion
推流事件回调，事件参考 @see <a href="../Constants/SNPublishEvent.html">SNPublishEvent</a>

#### Declared In
* `SNAudio.h`

<a name="//api/name/reconnectSubject" title="reconnectSubject"></a>
### reconnectSubject

音频重新连接成功

`@property (nonatomic, strong) RACSubject *reconnectSubject`

#### Discussion
音频重新连接成功

#### Declared In
* `SNAudio.h`

<a name="//api/name/videoFirstRenderCallback" title="videoFirstRenderCallback"></a>
### videoFirstRenderCallback

视频模式下，第一次开始渲染视频时的回调

`@property (nonatomic, strong) RACSubject *videoFirstRenderCallback`

#### Discussion
视频模式下，第一次开始渲染视频时的回调

#### Declared In
* `SNAudio.h`

<a name="//api/name/voiceApertureSubject" title="voiceApertureSubject"></a>
### voiceApertureSubject

他人说话光圈回调

`@property (nonatomic, strong) RACSubject *voiceApertureSubject`

#### Discussion
他人说话光圈回调

#### Declared In
* `SNAudio.h`

<a name="//api/name/volumeSubject" title="volumeSubject"></a>
### volumeSubject

推流音量回调

`@property (nonatomic, strong) RACSubject *volumeSubject`

#### Discussion
推流音量回调

#### Declared In
* `SNAudio.h`

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/allStreamSet" title="allStreamSet"></a>
### allStreamSet

获取房间内所有流集合

`- (NSSet&lt;NSString*&gt; *)allStreamSet`

#### Discussion
获取房间内所有流集合

#### Declared In
* `SNAudio.h`

<a name="//api/name/beenEntered" title="beenEntered"></a>
### beenEntered

是否在语聊房房间中

`- (BOOL)beenEntered`

#### Discussion
是否在语聊房房间中

#### Declared In
* `SNAudio.h`

<a name="//api/name/disableLoopback" title="disableLoopback"></a>
### disableLoopback

关闭耳返(仅支持有线耳机)

`- (BOOL)disableLoopback`

#### Discussion
关闭耳返(仅支持有线耳机)

#### Declared In
* `SNAudio.h`

<a name="//api/name/disconnectSubject" title="disconnectSubject"></a>
### disconnectSubject

音频断开连接

`- (RACSubject *)disconnectSubject`

#### Discussion
音频断开连接

#### Declared In
* `SNAudio.h`

<a name="//api/name/enableLoopback" title="enableLoopback"></a>
### enableLoopback

打开耳返(仅支持有线耳机)

`- (BOOL)enableLoopback`

#### Discussion
打开耳返(仅支持有线耳机)

#### Declared In
* `SNAudio.h`

<a name="//api/name/enableMic" title="enableMic"></a>
### enableMic

打开麦克风

`- (RACSignal *)enableMic`

#### Discussion
打开麦克风

#### Declared In
* `SNAudio.h`

<a name="//api/name/enableSpeaker" title="enableSpeaker"></a>
### enableSpeaker

使用扬声器

`- (RACSignal *)enableSpeaker`

#### Discussion
使用扬声器

#### Declared In
* `SNAudio.h`

<a name="//api/name/enter" title="enter"></a>
### enter

进入音视频房间

`- (RACSignal *)enter`

#### Discussion
进入音视频房间

#### Declared In
* `SNAudio.h`

<a name="//api/name/getCaptureVolume" title="getCaptureVolume"></a>
### getCaptureVolume

获取采集音量，范围[0, 200]，默认100

`- (NSInteger)getCaptureVolume`

#### Discussion
获取采集音量，范围[0, 200]，默认100

#### Declared In
* `SNAudio.h`

<a name="//api/name/initWithConfigModel:" title="initWithConfigModel:"></a>
### initWithConfigModel:

初始化配置

`- (instancetype)initWithConfigModel:(SNConfigModel *)*configModel*`

#### Parameters

*configModel*  
&nbsp;&nbsp;&nbsp;后台下发配置， @see <a href="../Classes/SNConfigModel.html">SNConfigModel</a>  

#### Discussion
初始化配置

#### Declared In
* `SNAudio.h`

<a name="//api/name/isPublishing" title="isPublishing"></a>
### isPublishing

是否正在推流，同步回调

`- (BOOL)isPublishing`

#### Discussion
是否正在推流，同步回调

#### Declared In
* `SNAudio.h`

<a name="//api/name/isPublishingSignal" title="isPublishingSignal"></a>
### isPublishingSignal

是否正在推流，异步回调

`- (RACSignal *)isPublishingSignal`

#### Discussion
是否正在推流，异步回调

#### Declared In
* `SNAudio.h`

<a name="//api/name/isPullingSignal" title="isPullingSignal"></a>
### isPullingSignal

是否正在拉流

`- (RACSignal *)isPullingSignal`

#### Discussion
是否正在拉流

#### Declared In
* `SNAudio.h`

<a name="//api/name/isPullingWithId:" title="isPullingWithId:"></a>
### isPullingWithId:

是否正在拉取该流

`- (BOOL)isPullingWithId:(NSString *)*stream*`

#### Parameters

*idStr*  
&nbsp;&nbsp;&nbsp;流id  

#### Discussion
是否正在拉取该流

#### Declared In
* `SNAudio.h`

<a name="//api/name/leave" title="leave"></a>
### leave

离开音视频频房间

`- (RACSignal *)leave`

#### Discussion
离开音视频频房间

#### Declared In
* `SNAudio.h`

<a name="//api/name/muteWithId:" title="muteWithId:"></a>
### muteWithId:

静音某条流

`- (RACSignal *)muteWithId:(NSString *)*stream*`

#### Parameters

*idStr*  
&nbsp;&nbsp;&nbsp;Id  

#### Discussion
静音某条流

#### Declared In
* `SNAudio.h`

<a name="//api/name/muteWithIdArr:" title="muteWithIdArr:"></a>
### muteWithIdArr:

静音多条流

`- (RACSignal *)muteWithIdArr:(NSArray&lt;NSString*&gt; *)*streamArr*`

#### Parameters

*idArr*  
&nbsp;&nbsp;&nbsp;streamId 或 accId  

#### Discussion
静音多条流

#### Declared In
* `SNAudio.h`

<a name="//api/name/onKickOutRoom" title="onKickOutRoom"></a>
### onKickOutRoom

被踢出房间

`- (RACSubject *)onKickOutRoom`

#### Discussion
被踢出房间

#### Declared In
* `SNAudio.h`

<a name="//api/name/onNeedCheckConfig" title="onNeedCheckConfig"></a>
### onNeedCheckConfig

拉流出错时，内部判定需要检查当前配置的回调。

`- (RACSubject *)onNeedCheckConfig`

#### Return Value
true

#### Discussion
拉流出错时，内部判定需要检查当前配置的回调。

#### Declared In
* `SNAudio.h`

<a name="//api/name/onPublishStreamSuccess" title="onPublishStreamSuccess"></a>
### onPublishStreamSuccess

推流成功

`- (RACSubject *)onPublishStreamSuccess`

#### Return Value
streamId

#### Discussion
推流成功

#### Declared In
* `SNAudio.h`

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
* `SNAudio.h`

<a name="//api/name/onPullStreamSuccess" title="onPullStreamSuccess"></a>
### onPullStreamSuccess

拉流成功

`- (RACSubject *)onPullStreamSuccess`

#### Return Value
streamId

#### Discussion
拉流成功

#### Declared In
* `SNAudio.h`

<a name="//api/name/onReceiveMediaSideInfo" title="onReceiveMediaSideInfo"></a>
### onReceiveMediaSideInfo

收到 SEI 消息回调

`- (RACSubject *)onReceiveMediaSideInfo`

#### Discussion
收到 SEI 消息回调

#### Declared In
* `SNAudio.h`

<a name="//api/name/publishEventCallback" title="publishEventCallback"></a>
### publishEventCallback

推流事件回调，事件参考 @see <a href="../Constants/SNPublishEvent.html">SNPublishEvent</a>

`- (RACSubject *)publishEventCallback`

#### Discussion
推流事件回调，事件参考 @see <a href="../Constants/SNPublishEvent.html">SNPublishEvent</a>

#### Declared In
* `SNAudio.h`

<a name="//api/name/pullingAccIdSet" title="pullingAccIdSet"></a>
### pullingAccIdSet

获取正在拉取流的accId 集合

`- (NSSet&lt;NSString*&gt; *)pullingAccIdSet`

#### Discussion
获取正在拉取流的accId 集合

#### Declared In
* `SNAudio.h`

<a name="//api/name/reEnter" title="reEnter"></a>
### reEnter

重新进入音频房间

`- (RACSignal *)reEnter`

#### Discussion
重新进入音频房间

#### Declared In
* `SNAudio.h`

<a name="//api/name/reconnectSubject" title="reconnectSubject"></a>
### reconnectSubject

音频重新连接成功

`- (RACSubject *)reconnectSubject`

#### Discussion
音频重新连接成功

#### Declared In
* `SNAudio.h`

<a name="//api/name/removeAudioPrep:" title="removeAudioPrep:"></a>
### removeAudioPrep:

移除音频预处理

`- (void)removeAudioPrep:(id&lt;SNAudioPrepProtocol&gt;)*processor*`

#### Discussion
移除音频预处理

#### Declared In
* `SNAudio.h`

<a name="//api/name/sendSEIMessageWithDataDict:" title="sendSEIMessageWithDataDict:"></a>
### sendSEIMessageWithDataDict:

发送 SEI 信令消息

`- (void)sendSEIMessageWithDataDict:(NSDictionary *)*dataDict*`

#### Parameters

*dataDict*  
&nbsp;&nbsp;&nbsp;消息内容  

#### Discussion
发送 SEI 信令消息

#### Declared In
* `SNAudio.h`

<a name="//api/name/setAudioPrep:" title="setAudioPrep:"></a>
### setAudioPrep:

设置音频预处理类

`- (void)setAudioPrep:(id&lt;SNAudioPrepProtocol&gt;)*processor*`

#### Parameters

*processor*  
&nbsp;&nbsp;&nbsp;必须实现 @see <a href="../Protocols/SNAudioPrepProtocol.html">SNAudioPrepProtocol</a>
需保证在"推拉流/媒体播放器播放"前设置，推拉流后再次设置无效  

#### Discussion
设置音频预处理类

#### Declared In
* `SNAudio.h`

<a name="//api/name/setCaptureVolume:" title="setCaptureVolume:"></a>
### setCaptureVolume:

设置采集音量，范围[0, 200]

`- (void)setCaptureVolume:(NSInteger)*volume*`

#### Discussion
设置采集音量，范围[0, 200]

#### Declared In
* `SNAudio.h`

<a name="//api/name/setDeviceMode:" title="setDeviceMode:"></a>
### setDeviceMode:

设置上麦模式

`- (void)setDeviceMode:(SRDeviceMode)*mode*`

#### Parameters

*mode*  
&nbsp;&nbsp;&nbsp;模式，参见 @see <a href="../Constants/SRDeviceMode.html"><code>SRDeviceMode</code></a>，默认是 SRDeviceModeGeneral  

#### Discussion
设置上麦模式

#### Declared In
* `SNAudio.h`

<a name="//api/name/setLoopbackVolume:" title="setLoopbackVolume:"></a>
### setLoopbackVolume:

设置耳返音量，范围[0, 200]

`- (void)setLoopbackVolume:(NSInteger)*volume*`

#### Discussion
设置耳返音量，范围[0, 200]

#### Declared In
* `SNAudio.h`

<a name="//api/name/setReverbMode:" title="setReverbMode:"></a>
### setReverbMode:

设置音效

`- (BOOL)setReverbMode:(SNVoiceReverbMode)*mode*`

#### Parameters

*mode*  
&nbsp;&nbsp;&nbsp;参考  @see <a href="../Constants/SNVoiceReverbMode.html">SNVoiceReverbMode</a>  

#### Return Value
是否设置成功

#### Discussion
设置音效

#### Declared In
* `SNAudio.h`

<a name="//api/name/setStreamRenderView:" title="setStreamRenderView:"></a>
### setStreamRenderView:

设置拉流时渲染视频的 view
    可以为空，为空时，代表不再渲染视频
    Note: 内部不会强持有该 view，外部需自己做好生命周期管理

`- (void)setStreamRenderView:(UIView *)*view*`

#### Discussion
设置拉流时渲染视频的 view
    可以为空，为空时，代表不再渲染视频
    Note: 内部不会强持有该 view，外部需自己做好生命周期管理

#### Declared In
* `SNAudio.h`

<a name="//api/name/startPublishWithId:" title="startPublishWithId:"></a>
### startPublishWithId:

开始推流

`- (RACSignal *)startPublishWithId:(NSString *)*stream*`

#### Parameters

*idStr*  
&nbsp;&nbsp;&nbsp;streamId或accId  

#### Discussion
开始推流

#### Declared In
* `SNAudio.h`

<a name="//api/name/startPullAllId" title="startPullAllId"></a>
### startPullAllId

拉取所有 streamId 或 accId

`- (RACSignal *)startPullAllId`

#### Discussion
拉取所有 streamId 或 accId

#### Declared In
* `SNAudio.h`

<a name="//api/name/startPullWithId:" title="startPullWithId:"></a>
### startPullWithId:

开始拉流

`- (RACSignal *)startPullWithId:(NSString *)*stream*`

#### Parameters

*idStr*  
&nbsp;&nbsp;&nbsp;streamId或accId  

#### Discussion
开始拉流

#### Declared In
* `SNAudio.h`

<a name="//api/name/startPullWithIdArr:" title="startPullWithIdArr:"></a>
### startPullWithIdArr:

拉多条流

`- (RACSignal *)startPullWithIdArr:(NSArray&lt;NSString*&gt; *)*streamArr*`

#### Parameters

*idArr*  
&nbsp;&nbsp;&nbsp;streamId或accIds  

#### Discussion
拉多条流

#### Declared In
* `SNAudio.h`

<a name="//api/name/stopPublish" title="stopPublish"></a>
### stopPublish

停止推流

`- (RACSignal *)stopPublish`

#### Discussion
停止推流

#### Declared In
* `SNAudio.h`

<a name="//api/name/stopPullAllId" title="stopPullAllId"></a>
### stopPullAllId

停止所有现正在拉取流

`- (RACSignal *)stopPullAllId`

#### Discussion
停止所有现正在拉取流

#### Declared In
* `SNAudio.h`

<a name="//api/name/stopPullWithId:" title="stopPullWithId:"></a>
### stopPullWithId:

停止拉流

`- (RACSignal *)stopPullWithId:(NSString *)*stream*`

#### Parameters

*idStr*  
&nbsp;&nbsp;&nbsp;streamId或accId  

#### Discussion
停止拉流

#### Declared In
* `SNAudio.h`

<a name="//api/name/stopPullWithIdArr:" title="stopPullWithIdArr:"></a>
### stopPullWithIdArr:

停止拉多条流

`- (RACSignal *)stopPullWithIdArr:(NSArray&lt;NSString*&gt; *)*streamsArr*`

#### Parameters

*idArr*  
&nbsp;&nbsp;&nbsp;streamId或accId  

#### Discussion
停止拉多条流

#### Declared In
* `SNAudio.h`

<a name="//api/name/unMuteWithId:" title="unMuteWithId:"></a>
### unMuteWithId:

取消静音流

`- (RACSignal *)unMuteWithId:(NSString *)*stream*`

#### Parameters

*idStr*  
&nbsp;&nbsp;&nbsp;streamId或accId  

#### Discussion
取消静音流

#### Declared In
* `SNAudio.h`

<a name="//api/name/unMuteWithIdArr:" title="unMuteWithIdArr:"></a>
### unMuteWithIdArr:

取消静音多条流

`- (RACSignal *)unMuteWithIdArr:(NSArray&lt;NSString*&gt; *)*streamArr*`

#### Parameters

*idArr*  
&nbsp;&nbsp;&nbsp;streamId或accId数组  

#### Discussion
取消静音多条流

#### Declared In
* `SNAudio.h`

<a name="//api/name/unableMic" title="unableMic"></a>
### unableMic

关闭麦克风

`- (RACSignal *)unableMic`

#### Discussion
关闭麦克风

#### Declared In
* `SNAudio.h`

<a name="//api/name/unableSpeaker" title="unableSpeaker"></a>
### unableSpeaker

关闭扬声器, 使用听筒

`- (RACSignal *)unableSpeaker`

#### Discussion
关闭扬声器, 使用听筒

#### Declared In
* `SNAudio.h`

<a name="//api/name/updateConfigModel:" title="updateConfigModel:"></a>
### updateConfigModel:

更新配置

`- (RACSignal *)updateConfigModel:(SNConfigModel *)*configModel*`

#### Parameters

*configModel*  
&nbsp;&nbsp;&nbsp;配置，@see <a href="../Classes/SNConfigModel.html">SNConfigModel</a>  

#### Discussion
更新配置

#### Declared In
* `SNAudio.h`

<a name="//api/name/uploadSDKLog" title="uploadSDKLog"></a>
### uploadSDKLog

上传第三方sdk log

`- (RACSignal *)uploadSDKLog`

#### Discussion
上传第三方sdk log

#### Declared In
* `SNAudio.h`

<a name="//api/name/videoFirstRenderCallback" title="videoFirstRenderCallback"></a>
### videoFirstRenderCallback

视频模式下，第一次开始渲染视频时的回调

`- (RACSubject *)videoFirstRenderCallback`

#### Discussion
视频模式下，第一次开始渲染视频时的回调

#### Declared In
* `SNAudio.h`

<a name="//api/name/voiceApertureSubject" title="voiceApertureSubject"></a>
### voiceApertureSubject

他人说话光圈回调

`- (RACSignal *)voiceApertureSubject`

#### Discussion
他人说话光圈回调

#### Declared In
* `SNAudio.h`

<a name="//api/name/volumeSubject" title="volumeSubject"></a>
### volumeSubject

推流音量回调

`- (RACSubject *)volumeSubject`

#### Discussion
推流音量回调

#### Declared In
* `SNAudio.h`

