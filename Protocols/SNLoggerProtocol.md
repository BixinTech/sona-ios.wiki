# SNLoggerProtocol Protocol Reference

&nbsp;&nbsp;**Conforms to** NSObject  
&nbsp;&nbsp;**Declared in** SNLoggerProtocol.h  

## Tasks

### 

[&ndash;&nbsp;logWithContent:ext:](#//api/name/logWithContent:ext:)  *required method*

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

