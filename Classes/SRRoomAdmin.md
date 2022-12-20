# SRRoomAdmin Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Declared in** SRRoomAdmin.h<br />  
SRRoomAdmin.m  

## Tasks

### 

[&ndash;&nbsp;muteMsgUserWithModel:](#//api/name/muteMsgUserWithModel:)  

[&ndash;&nbsp;muteMsgCancelUserWithModel:](#//api/name/muteMsgCancelUserWithModel:)  

[&ndash;&nbsp;blockUserWithModel:](#//api/name/blockUserWithModel:)  

[&ndash;&nbsp;blockCancelUserWithModel:](#//api/name/blockCancelUserWithModel:)  

[&ndash;&nbsp;kickUserWithModel:](#//api/name/kickUserWithModel:)  

[&ndash;&nbsp;adminUserWithModel:](#//api/name/adminUserWithModel:)  

[&ndash;&nbsp;adminCancelUserWithModel:](#//api/name/adminCancelUserWithModel:)  

[&ndash;&nbsp;getOnlineNumWithRoomId:](#//api/name/getOnlineNumWithRoomId:)  

[&ndash;&nbsp;getOnlineListWithModel:](#//api/name/getOnlineListWithModel:)  

[&ndash;&nbsp;modifyPassword:](#//api/name/modifyPassword:)  

[&ndash;&nbsp;updateConfigWithModel:](#//api/name/updateConfigWithModel:)  

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/adminCancelUserWithModel:" title="adminCancelUserWithModel:"></a>
### adminCancelUserWithModel:

取消用户管理权限

`- (RACSignal *)adminCancelUserWithModel:(SRAdminCancelModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数model  

#### Discussion
取消用户管理权限

#### Declared In
* `SRRoomAdmin.h`

<a name="//api/name/adminUserWithModel:" title="adminUserWithModel:"></a>
### adminUserWithModel:

添加用户管理权限

`- (RACSignal *)adminUserWithModel:(SRAdminSetModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数model  

#### Discussion
添加用户管理权限

#### Declared In
* `SRRoomAdmin.h`

<a name="//api/name/blockCancelUserWithModel:" title="blockCancelUserWithModel:"></a>
### blockCancelUserWithModel:

取消拉黑

`- (RACSignal *)blockCancelUserWithModel:(SRBlockCancelUserModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数model  

#### Discussion
取消拉黑

#### Declared In
* `SRRoomAdmin.h`

<a name="//api/name/blockUserWithModel:" title="blockUserWithModel:"></a>
### blockUserWithModel:

拉黑用户

`- (RACSignal *)blockUserWithModel:(SRBlockUserModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数model  

#### Discussion
拉黑用户

#### Declared In
* `SRRoomAdmin.h`

<a name="//api/name/getOnlineListWithModel:" title="getOnlineListWithModel:"></a>
### getOnlineListWithModel:

获取房间人员列表

`- (RACSignal *)getOnlineListWithModel:(SROnlineListReqModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数model  

#### Return Value
<a href="../Classes/SROnlineListResItemModel.html">SROnlineListResItemModel</a> 成员列表模型

#### Discussion
获取房间人员列表

#### Declared In
* `SRRoomAdmin.h`

<a name="//api/name/getOnlineNumWithRoomId:" title="getOnlineNumWithRoomId:"></a>
### getOnlineNumWithRoomId:

获取房间内人数

`- (RACSignal *)getOnlineNumWithRoomId:(NSString *)*roomId*`

#### Parameters

*roomId*  
&nbsp;&nbsp;&nbsp;房间 Id  

#### Return Value
integer

#### Discussion
获取房间内人数

#### Declared In
* `SRRoomAdmin.h`

<a name="//api/name/kickUserWithModel:" title="kickUserWithModel:"></a>
### kickUserWithModel:

从房间内踢出用户

`- (RACSignal *)kickUserWithModel:(SRKickUserModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数model  

#### Discussion
从房间内踢出用户

#### Declared In
* `SRRoomAdmin.h`

<a name="//api/name/modifyPassword:" title="modifyPassword:"></a>
### modifyPassword:

修改房间密码

`- (RACSignal *)modifyPassword:(SRModifyPasswordModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数 model  

#### Return Value
true or false

#### Discussion
修改房间密码

#### Declared In
* `SRRoomAdmin.h`

<a name="//api/name/muteMsgCancelUserWithModel:" title="muteMsgCancelUserWithModel:"></a>
### muteMsgCancelUserWithModel:

取消禁止用户发消息

`- (RACSignal *)muteMsgCancelUserWithModel:(SRMuteMsgCancelUserModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数model  

#### Discussion
取消禁止用户发消息

#### Declared In
* `SRRoomAdmin.h`

<a name="//api/name/muteMsgUserWithModel:" title="muteMsgUserWithModel:"></a>
### muteMsgUserWithModel:

禁止用户发消息

`- (RACSignal *)muteMsgUserWithModel:(SRMuteMsgUserModel *)*model*`

#### Parameters

*model*  
&nbsp;&nbsp;&nbsp;参数model  

#### Discussion
禁止用户发消息

#### Declared In
* `SRRoomAdmin.h`

<a name="//api/name/updateConfigWithModel:" title="updateConfigWithModel:"></a>
### updateConfigWithModel:

更新配置

`- (void)updateConfigWithModel:(SNConfigModel *)*model*`

#### Discussion
更新配置

#### Declared In
* `SRRoomAdmin.h`

