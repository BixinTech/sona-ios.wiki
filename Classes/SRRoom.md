# SRRoom Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Declared in** SRRoom.h<br />  
SRRoom.m  

## Tasks

### Other Methods

[&ndash;&nbsp;enterRoom:](#//api/name/enterRoom:)  

[&ndash;&nbsp;leaveRoom](#//api/name/leaveRoom)  

[&ndash;&nbsp;onKickOutRoom](#//api/name/onKickOutRoom)  

[&ndash;&nbsp;createRoomWithModel:](#//api/name/createRoomWithModel:)  

[&ndash;&nbsp;openRoomWithModel:](#//api/name/openRoomWithModel:)  

[&ndash;&nbsp;closeRoomWithModel:](#//api/name/closeRoomWithModel:)  

[&ndash;&nbsp;registerWithPlugin:](#//api/name/registerWithPlugin:)  

[&ndash;&nbsp;unregisterWithPlugin:](#//api/name/unregisterWithPlugin:)  

[&ndash;&nbsp;getPluginWith:](#//api/name/getPluginWith:)  

[&ndash;&nbsp;registerWithSDKPlugin:](#//api/name/registerWithSDKPlugin:)  

[&ndash;&nbsp;unregisterWithSDKPlugin:](#//api/name/unregisterWithSDKPlugin:)  

[&ndash;&nbsp;registerWithSDKPluginClass:](#//api/name/registerWithSDKPluginClass:)  

[&ndash;&nbsp;unregisterWithSDKPluginClass:](#//api/name/unregisterWithSDKPluginClass:)  

[&ndash;&nbsp;getSDKPluginWith:](#//api/name/getSDKPluginWith:)  

[&ndash;&nbsp;updateConfigWithModel:](#//api/name/updateConfigWithModel:)  

[&ndash;&nbsp;setDeviceMode:](#//api/name/setDeviceMode:)  

### Other Methods

[&nbsp;&nbsp;conn](#//api/name/conn) *property* 

[&nbsp;&nbsp;audio](#//api/name/audio) *property* 

[&nbsp;&nbsp;bgm](#//api/name/bgm) *property* 

[&nbsp;&nbsp;admin](#//api/name/admin) *property* 

[&nbsp;&nbsp;configModel](#//api/name/configModel) *property* 

[&nbsp;&nbsp;defaultDeviceMode](#//api/name/defaultDeviceMode) *property* 

## Properties

<a name="//api/name/admin" title="admin"></a>
### admin

房间管理相关操作

`@property (nonatomic, strong, readonly) SRRoomAdmin *admin`

#### Discussion
房间管理相关操作

#### Declared In
* `SRRoom.h`

<a name="//api/name/audio" title="audio"></a>
### audio

房间流相关操作

`@property (nonatomic, strong, readonly) SRRoomAudio *audio`

#### Discussion
房间流相关操作

#### Declared In
* `SRRoom.h`

<a name="//api/name/bgm" title="bgm"></a>
### bgm

房间bgm相关操作

`@property (nonatomic, strong, readonly) SRRoomBgm *bgm`

#### Discussion
房间bgm相关操作

#### Declared In
* `SRRoom.h`

<a name="//api/name/configModel" title="configModel"></a>
### configModel

房间配置

`@property (nonatomic, strong, readonly) SNConfigModel *configModel`

#### Discussion
房间配置

#### Declared In
* `SRRoom.h`

<a name="//api/name/conn" title="conn"></a>
### conn

/ 房间消息相关操作

`@property (nonatomic, strong, readonly) SRRoomConn *conn`

#### Discussion
/ 房间消息相关操作

#### Declared In
* `SRRoom.h`

<a name="//api/name/defaultDeviceMode" title="defaultDeviceMode"></a>
### defaultDeviceMode

设置初始 DeviceMode，默认是 SRDeviceModeGeneral
如果想在推流过程中更改 deviceModel，可以通过 setDeivceMode: 来设置

`@property (nonatomic, assign) SRDeviceMode defaultDeviceMode`

#### Discussion
设置初始 DeviceMode，默认是 SRDeviceModeGeneral
如果想在推流过程中更改 deviceModel，可以通过 setDeivceMode: 来设置

#### Declared In
* `SRRoom.h`

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/closeRoomWithModel:" title="closeRoomWithModel:"></a>
### closeRoomWithModel:

关闭房间

`- (RACSignal *)closeRoomWithModel:(SRCloseRoomModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数模型, @see <a href="../Classes/SRCloseRoomModel.html">SRCloseRoomModel</a>  

#### Discussion
关闭房间

#### Declared In
* `SRRoom.h`

<a name="//api/name/createRoomWithModel:" title="createRoomWithModel:"></a>
### createRoomWithModel:

创建房间

`- (RACSignal *)createRoomWithModel:(SRCreateRoomModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数模型。  

#### Return Value
返回创建房间结果，成功时的具体参数参见 @see <a href="../Classes/SNConfigModel.html">SNConfigModel</a>

#### Discussion
创建房间

#### Declared In
* `SRRoom.h`

<a name="//api/name/enterRoom:" title="enterRoom:"></a>
### enterRoom:

进入房间

`- (RACSignal *)enterRoom:(SREnterRoomModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;进房数据模型， @see <a href="../Classes/SREnterRoomModel.html">SREnterRoomModel</a>  

#### Return Value
进房结果，这里会以 code 来区分房间类型(IM or Audio), @see <a href="../Constants/SRRoomEnterResult.html">SRRoomEnterResult</a>

#### Discussion
进入房间

#### Declared In
* `SRRoom.h`

<a name="//api/name/getPluginWith:" title="getPluginWith:"></a>
### getPluginWith:

获取业务plugin

`- (id&lt;SRRoomPluginProtocol&gt;)getPluginWith:(Class)*cls*`

#### Parameters

*cls*  
&nbsp;&nbsp;&nbsp;类名  

#### Return Value
与 cls 匹配的 plugin

#### Discussion
获取业务plugin

#### Declared In
* `SRRoom.h`

<a name="//api/name/getSDKPluginWith:" title="getSDKPluginWith:"></a>
### getSDKPluginWith:

获取<a href="#//api/name/sdk">sdk</a> plugin

`- (id&lt;SNSDKPluginProtocol&gt;)getSDKPluginWith:(SNSDKPluginType)*pluginType*`

#### Discussion
获取<a href="#//api/name/sdk">sdk</a> plugin

#### Declared In
* `SRRoom.h`

<a name="//api/name/leaveRoom" title="leaveRoom"></a>
### leaveRoom

离开房间

`- (RACSignal *)leaveRoom`

#### Return Value
离开房间结果，这里会以 code 来区分房间类型(IM or Audio), @see <a href="../Constants/SRRoomLeaveResult.html">SRRoomLeaveResult</a>

#### Discussion
离开房间

#### Declared In
* `SRRoom.h`

<a name="//api/name/onKickOutRoom" title="onKickOutRoom"></a>
### onKickOutRoom

用户被踢出房间

`- (RACSubject *)onKickOutRoom`

#### Return Value
踢出房间的错误，<code>RACTuple</code>类型，元素均为 <code>NSNumber</code> 类型.
         第一个元素为被踢出的原因(枚举值，详见 @see <a href="../Constants/SRRoomBeKickedType.html">SRRoomBeKickedType</a>);
         第二个元素为具体的 code.

#### Discussion
用户被踢出房间

#### Declared In
* `SRRoom.h`

<a name="//api/name/openRoomWithModel:" title="openRoomWithModel:"></a>
### openRoomWithModel:

开启房间

`- (RACSignal *)openRoomWithModel:(SROpenRoomModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数模型，@see SROpenRoomModel  

#### Discussion
开启房间

#### Declared In
* `SRRoom.h`

<a name="//api/name/registerWithPlugin:" title="registerWithPlugin:"></a>
### registerWithPlugin:

注册业务plugin

`- (void)registerWithPlugin:(id&lt;SRRoomPluginProtocol&gt;)*plugin*`

#### Parameters

*plugin*  
&nbsp;&nbsp;&nbsp;需要实现的协议  

#### Discussion
注册业务plugin

#### Declared In
* `SRRoom.h`

<a name="//api/name/registerWithSDKPlugin:" title="registerWithSDKPlugin:"></a>
### registerWithSDKPlugin:

注册 <a href="#//api/name/sdk">sdk</a> plugin

`- (void)registerWithSDKPlugin:(id&lt;SNSDKPluginProtocol&gt;)*plugin*`

#### Discussion
注册 <a href="#//api/name/sdk">sdk</a> plugin

#### Declared In
* `SRRoom.h`

<a name="//api/name/registerWithSDKPluginClass:" title="registerWithSDKPluginClass:"></a>
### registerWithSDKPluginClass:

注册<a href="#//api/name/sdk">sdk</a> plugin Class

`- (void)registerWithSDKPluginClass:(Class&lt;SNSDKPluginProtocol&gt;)*pluginClass*`

#### Discussion
注册<a href="#//api/name/sdk">sdk</a> plugin Class

#### Declared In
* `SRRoom.h`

<a name="//api/name/setDeviceMode:" title="setDeviceMode:"></a>
### setDeviceMode:

设置上麦模式，请确保在 SonaRoom 进入成功后调用（即 enterRoom 方法回调 SRRoomEnterAudioSuccess 后）

`- (void)setDeviceMode:(SRDeviceMode)*mode*`

#### Parameters

*mode*  
&nbsp;&nbsp;&nbsp;模式，参见 @see SRDeviceMode，默认是 SRDeviceModeGeneral  

#### Discussion
设置上麦模式，请确保在 SonaRoom 进入成功后调用（即 enterRoom 方法回调 SRRoomEnterAudioSuccess 后）

#### Declared In
* `SRRoom.h`

<a name="//api/name/unregisterWithPlugin:" title="unregisterWithPlugin:"></a>
### unregisterWithPlugin:

注销业务plugin

`- (void)unregisterWithPlugin:(id&lt;SRRoomPluginProtocol&gt;)*plugin*`

#### Parameters

*plugin*  
&nbsp;&nbsp;&nbsp;需要实现的协议  

#### Discussion
注销业务plugin

#### Declared In
* `SRRoom.h`

<a name="//api/name/unregisterWithSDKPlugin:" title="unregisterWithSDKPlugin:"></a>
### unregisterWithSDKPlugin:

注销<a href="#//api/name/sdk">sdk</a> plugin

`- (void)unregisterWithSDKPlugin:(id&lt;SNSDKPluginProtocol&gt;)*plugin*`

#### Discussion
注销<a href="#//api/name/sdk">sdk</a> plugin

#### Declared In
* `SRRoom.h`

<a name="//api/name/unregisterWithSDKPluginClass:" title="unregisterWithSDKPluginClass:"></a>
### unregisterWithSDKPluginClass:

注销<a href="#//api/name/sdk">sdk</a> plugin Class

`- (void)unregisterWithSDKPluginClass:(Class&lt;SNSDKPluginProtocol&gt;)*pluginClass*`

#### Discussion
注销<a href="#//api/name/sdk">sdk</a> plugin Class

#### Declared In
* `SRRoom.h`

<a name="//api/name/updateConfigWithModel:" title="updateConfigWithModel:"></a>
### updateConfigWithModel:

更新配置

`- (void)updateConfigWithModel:(SNConfigModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;配置模型，@see <a href="../Classes/SNConfigModel.html">SNConfigModel</a>  

#### Discussion
更新配置

#### Declared In
* `SRRoom.h`

