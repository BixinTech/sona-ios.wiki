# SNLocalLogger Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Conforms to** <a href="../Protocols/SNLoggerProtocol.html">SNLoggerProtocol</a>  
&nbsp;&nbsp;**Declared in** SNLocalLogger.h<br />  
SNLocalLogger.m  

## Overview

本地日志，content 只接受 string 类型的 content，其他信息请放在 ext中。

## Tasks

### 

[&ndash;&nbsp;logWithContent:ext:](#//api/name/logWithContent:ext:)  

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/logWithContent:ext:" title="logWithContent:ext:"></a>
### logWithContent:ext:

日志内容，具体类型要求由各个日志系统自行定义并解析

`- (void)logWithContent:(NSString *)*content* ext:(NSDictionary *)*ext*`

#### Parameters

*content*  
&nbsp;&nbsp;&nbsp;日志内容，具体类型要求由各个日志系统自行定义并解析  

*ext*  
&nbsp;&nbsp;&nbsp;扩展字段，统一为字典类型  

#### Declared In
* `SNLoggerProtocol.h`

