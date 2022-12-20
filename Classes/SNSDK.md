# SNSDK Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Declared in** SNSDK.h<br />  
SNSDK.m  

## Tasks

### Other Methods

[&ndash;&nbsp;initWithConfigModel:](#//api/name/initWithConfigModel:)  

[&ndash;&nbsp;updateConfigModel:](#//api/name/updateConfigModel:)  

[&ndash;&nbsp;enterRoom](#//api/name/enterRoom)  

[&ndash;&nbsp;leaveRoom](#//api/name/leaveRoom)  

### Other Methods

[&nbsp;&nbsp;conn](#//api/name/conn) *property* 

[&nbsp;&nbsp;audio](#//api/name/audio) *property* 

## Properties

<a name="//api/name/audio" title="audio"></a>
### audio

音频

`@property (nonatomic, strong, readonly) SNAudio *audio`

#### Discussion
音频

#### Declared In
* `SNSDK.h`

<a name="//api/name/conn" title="conn"></a>
### conn

长连模块

`@property (nonatomic, strong, readonly) SNConnection *conn`

#### Discussion
长连模块

#### Declared In
* `SNSDK.h`

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/enterRoom" title="enterRoom"></a>
### enterRoom

进入房间
该回调会触发多次，因为内部会根据配置进入多个不同的房间。
房间类型参考 <a href="../Constants/SRRoomEnterResult.html">SRRoomEnterResult</a>

`- (RACSignal *)enterRoom`

#### Discussion
进入房间
该回调会触发多次，因为内部会根据配置进入多个不同的房间。
房间类型参考 <a href="../Constants/SRRoomEnterResult.html">SRRoomEnterResult</a>

#### Declared In
* `SNSDK.h`

<a name="//api/name/initWithConfigModel:" title="initWithConfigModel:"></a>
### initWithConfigModel:

初始化SDK方法

`- (instancetype)initWithConfigModel:(SNConfigModel *)*configModel*`

#### Parameters

*configModel*  
&nbsp;&nbsp;&nbsp;设置model  

#### Return Value
实例

#### Discussion
初始化SDK方法

#### Declared In
* `SNSDK.h`

<a name="//api/name/leaveRoom" title="leaveRoom"></a>
### leaveRoom

离开房间
该回调会触发多次，因为内部会根据配置离开不同的房间。
房间类型参考 <a href="../Constants/SRRoomLeaveResult.html">SRRoomLeaveResult</a>

`- (RACSignal *)leaveRoom`

#### Discussion
离开房间
该回调会触发多次，因为内部会根据配置离开不同的房间。
房间类型参考 <a href="../Constants/SRRoomLeaveResult.html">SRRoomLeaveResult</a>

#### Declared In
* `SNSDK.h`

<a name="//api/name/updateConfigModel:" title="updateConfigModel:"></a>
### updateConfigModel:

更新配置

`- (RACSignal *)updateConfigModel:(SNConfigModel *)*configModel*`

#### Parameters

*configModel*  
&nbsp;&nbsp;&nbsp;配置  

#### Discussion
更新配置

#### Declared In
* `SNSDK.h`

