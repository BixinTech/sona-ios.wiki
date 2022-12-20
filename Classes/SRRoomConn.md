# SRRoomConn Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Declared in** SRRoomConn.h<br />  
SRRoomConn.m  

## Tasks

### 

[&ndash;&nbsp;updateConfigWithModel:](#//api/name/updateConfigWithModel:)  

[&ndash;&nbsp;stopPollingTimer](#//api/name/stopPollingTimer)  

[&ndash;&nbsp;msgSubject](#//api/name/msgSubject)  

[&ndash;&nbsp;sendMessageWithModel:](#//api/name/sendMessageWithModel:)  

[&ndash;&nbsp;giftRewardWithModel:](#//api/name/giftRewardWithModel:)  

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/giftRewardWithModel:" title="giftRewardWithModel:"></a>
### giftRewardWithModel:

TODO:  self.<a href="#//api/name/configModel">configModel</a>.productConfig.imConfig.imSendType == 2

`- (RACSignal *)giftRewardWithModel:(SRGiftRewardModel *)*model*`

#### Discussion
TODO:  self.<a href="#//api/name/configModel">configModel</a>.productConfig.imConfig.imSendType == 2

#### Declared In
* `SRRoomConn.m`

<a name="//api/name/msgSubject" title="msgSubject"></a>
### msgSubject

透传消息接口
发送: RACTuple
接收方式: RACTupleUnpack(NSNumber *type, id msg) = tuple;

`- (RACSubject *)msgSubject`

#### Discussion
透传消息接口
发送: RACTuple
接收方式: RACTupleUnpack(NSNumber *type, id msg) = tuple;

#### Declared In
* `SRRoomConn.h`

<a name="//api/name/sendMessageWithModel:" title="sendMessageWithModel:"></a>
### sendMessageWithModel:

发送消息

`- (RACSignal *)sendMessageWithModel:(SRMsgSendModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;消息模型  

#### Return Value
resp 回调

#### Discussion
发送消息

#### Declared In
* `SRRoomConn.h`

<a name="//api/name/stopPollingTimer" title="stopPollingTimer"></a>
### stopPollingTimer

停止幂等轮询

`- (void)stopPollingTimer`

#### Discussion
停止幂等轮询

#### Declared In
* `SRRoomConn.h`

<a name="//api/name/updateConfigWithModel:" title="updateConfigWithModel:"></a>
### updateConfigWithModel:

更新配置

`- (void)updateConfigWithModel:(SNConfigModel *)*model*`

#### Discussion
更新配置

#### Declared In
* `SRRoomConn.h`

