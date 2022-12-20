# SNMCRConnection Class Reference

&nbsp;&nbsp;**Inherits from** <a href="../Classes/SNConnection.html">SNConnection</a> :   
NSObject  
&nbsp;&nbsp;**Declared in** SNMCRConnection.h<br />  
SNMCRConnection.m  

## Tasks

### Other Methods

[&ndash;&nbsp;initWithConfigModel:](#//api/name/initWithConfigModel:)  

[&ndash;&nbsp;updateConfigModel:](#//api/name/updateConfigModel:)  

[&ndash;&nbsp;enter](#//api/name/enter)  

[&ndash;&nbsp;sendWithMsgModel:](#//api/name/sendWithMsgModel:)  

[&ndash;&nbsp;onRoomMessage:session:](#//api/name/onRoomMessage:session:)  

[&ndash;&nbsp;onNotificationMessage:session:](#//api/name/onNotificationMessage:session:)  

[&ndash;&nbsp;onConnectionStateChanged:session:](#//api/name/onConnectionStateChanged:session:)  

[&ndash;&nbsp;onRoomStateChanged:session:](#//api/name/onRoomStateChanged:session:)  

[&ndash;&nbsp;onKickRoom:result:session:](#//api/name/onKickRoom:result:session:)  

[&ndash;&nbsp;onEnterRoom:result:session:](#//api/name/onEnterRoom:result:session:)  

[&ndash;&nbsp;msgSubject](#//api/name/msgSubject)  

[&ndash;&nbsp;connectionStateChanged](#//api/name/connectionStateChanged)  

### Extension Methods

[&nbsp;&nbsp;msgSubject](#//api/name/msgSubject) *property* 

[&nbsp;&nbsp;connectionStateChanged](#//api/name/connectionStateChanged) *property* 

## Properties

<a name="//api/name/connectionStateChanged" title="connectionStateChanged"></a>
### connectionStateChanged

连接状态改变回调。
返回值参见 <a href="../Constants/SRConnState.html">SRConnState</a> 枚举

`@property (nonatomic, strong) RACSubject *connectionStateChanged`

#### Discussion
连接状态改变回调。
返回值参见 <a href="../Constants/SRConnState.html">SRConnState</a> 枚举

#### Declared In
* `SNConnection.h`

<a name="//api/name/msgSubject" title="msgSubject"></a>
### msgSubject

收到消息

`@property (nonatomic, strong) RACSubject *msgSubject`

#### Discussion
收到消息

#### Declared In
* `SNConnection.h`

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/connectionStateChanged" title="connectionStateChanged"></a>
### connectionStateChanged

连接状态改变回调。
返回值参见 <a href="../Constants/SRConnState.html">SRConnState</a> 枚举

`- (RACSubject *)connectionStateChanged`

#### Discussion
连接状态改变回调。
返回值参见 <a href="../Constants/SRConnState.html">SRConnState</a> 枚举

#### Declared In
* `SNConnection.h`

<a name="//api/name/enter" title="enter"></a>
### enter

进入长连房间

`- (RACSignal *)enter`

#### Discussion
进入长连房间

#### Declared In
* `SNConnection.h`

<a name="//api/name/initWithConfigModel:" title="initWithConfigModel:"></a>
### initWithConfigModel:

初始化配置

`- (instancetype)initWithConfigModel:(SNConfigModel *)*configModel*`

#### Parameters

*configModel*  
&nbsp;&nbsp;&nbsp;后台下发配置，@see <a href="../Classes/SNConfigModel.html">SNConfigModel</a>  

#### Discussion
初始化配置

#### Declared In
* `SNConnection.h`

<a name="//api/name/msgSubject" title="msgSubject"></a>
### msgSubject

收到消息

`- (RACSubject *)msgSubject`

#### Discussion
收到消息

#### Declared In
* `SNConnection.h`

<a name="//api/name/onConnectionStateChanged:session:" title="onConnectionStateChanged:session:"></a>
### onConnectionStateChanged:session:

连接状态

`- (void)onConnectionStateChanged:(MercuryStatus)*state* session:(nonnull MCRRoomSession *)*session*`

#### Parameters

*state*  
&nbsp;&nbsp;&nbsp;状态  

#### Discussion
连接状态

#### Declared In
* `SNMCRConnection.m`

<a name="//api/name/onEnterRoom:result:session:" title="onEnterRoom:result:session:"></a>
### onEnterRoom:result:session:

加入房间结果

`- (void)onEnterRoom:(NSString *)*roomid* result:(nullable NSError *)*result* session:(MCRRoomSession *)*session*`

#### Parameters

*roomid*  
&nbsp;&nbsp;&nbsp;房间ID  

*result*  
&nbsp;&nbsp;&nbsp;nil，表示成功。  

#### Discussion
加入房间结果

#### Declared In
* `SNMCRConnection.m`

<a name="//api/name/onKickRoom:result:session:" title="onKickRoom:result:session:"></a>
### onKickRoom:result:session:

被动退出房间

`- (void)onKickRoom:(NSString *)*roomid* result:(NSData *)*result* session:(nonnull MCRRoomSession *)*session*`

#### Parameters

*result*  
&nbsp;&nbsp;&nbsp;退出原因  

#### Discussion
被动退出房间

#### Declared In
* `SNMCRConnection.m`

<a name="//api/name/onNotificationMessage:session:" title="onNotificationMessage:session:"></a>
### onNotificationMessage:session:

收到IM指令消息

`- (void)onNotificationMessage:(MCRRoomModel *)*model* session:(nonnull MCRRoomSession *)*session*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;消息内容  

#### Discussion
收到IM指令消息

#### Declared In
* `SNMCRConnection.m`

<a name="//api/name/onRoomMessage:session:" title="onRoomMessage:session:"></a>
### onRoomMessage:session:

收到IM普通消息

`- (void)onRoomMessage:(MCRRoomModel *)*model* session:(nonnull MCRRoomSession *)*session*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;消息内容  

#### Discussion
收到IM普通消息

#### Declared In
* `SNMCRConnection.m`

<a name="//api/name/onRoomStateChanged:session:" title="onRoomStateChanged:session:"></a>
### onRoomStateChanged:session:

房间状态

`- (void)onRoomStateChanged:(MCRRoomSessionState)*state* session:(nonnull MCRRoomSession *)*session*`

#### Parameters

*state*  
&nbsp;&nbsp;&nbsp;状态  

#### Discussion
房间状态

#### Declared In
* `SNMCRConnection.m`

<a name="//api/name/sendWithMsgModel:" title="sendWithMsgModel:"></a>
### sendWithMsgModel:

未实现
发送消息

`- (RACSignal *)sendWithMsgModel:(SRMsgSendModel *)*msgModel*`

#### Parameters

*msgModel*  
&nbsp;&nbsp;&nbsp;消息  

#### Declared In
* `SNConnection.h`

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
* `SNConnection.h`

