# SNConnection Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Declared in** SNConnection.h<br />  
SNConnection.m  

## Tasks

### 

[&ndash;&nbsp;initWithConfigModel:](#//api/name/initWithConfigModel:)  

[&ndash;&nbsp;updateConfigModel:](#//api/name/updateConfigModel:)  

[&ndash;&nbsp;enter](#//api/name/enter)  

[&ndash;&nbsp;msgSubject](#//api/name/msgSubject)  

[&ndash;&nbsp;sendWithMsgModel:](#//api/name/sendWithMsgModel:)  

[&ndash;&nbsp;connectionStateChanged](#//api/name/connectionStateChanged)  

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

