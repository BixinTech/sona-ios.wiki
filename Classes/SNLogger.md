# SNLogger Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Declared in** SNLogger.h<br />  
SNLogger.m  

## Tasks

### 

[&ndash;&nbsp;registerLogger:forScene:](#//api/name/registerLogger:forScene:)  

[&ndash;&nbsp;unregisterLoggerWithScene:](#//api/name/unregisterLoggerWithScene:)  

[&ndash;&nbsp;logForScene:content:ext:](#//api/name/logForScene:content:ext:)  

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/logForScene:content:ext:" title="logForScene:content:ext:"></a>
### logForScene:content:ext:

log

`- (void)logForScene:(NSString *)*scene* content:(NSString *)*content* ext:(NSDictionary *)*ext*`

#### Discussion
log

#### Declared In
* `SNLogger.h`

<a name="//api/name/registerLogger:forScene:" title="registerLogger:forScene:"></a>
### registerLogger:forScene:

register logger

`- (void)registerLogger:(id&lt;SNLoggerProtocol&gt;)*logger* forScene:(NSString *)*scene*`

#### Discussion
register logger

#### Declared In
* `SNLogger.h`

<a name="//api/name/unregisterLoggerWithScene:" title="unregisterLoggerWithScene:"></a>
### unregisterLoggerWithScene:

unregister logger

`- (void)unregisterLoggerWithScene:(NSString *)*scene*`

#### Discussion
unregister logger

#### Declared In
* `SNLogger.h`

