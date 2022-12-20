# SNAudioMix Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Declared in** SNAudioMix.h<br />  
SNAudioMix.mm  

## Tasks

### Other Methods

[&ndash;&nbsp;processMix:bgmBuffer:mixedOutBuffer:](#//api/name/processMix:bgmBuffer:mixedOutBuffer:)  

### Other Methods

[&nbsp;&nbsp;micVolume](#//api/name/micVolume) *property* 

[&nbsp;&nbsp;bgmVolume](#//api/name/bgmVolume) *property* 

## Properties

<a name="//api/name/bgmVolume" title="bgmVolume"></a>
### bgmVolume

0 ~ 100
default is 100

`@property (nonatomic, assign) NSInteger bgmVolume`

#### Discussion
0 ~ 100
default is 100

#### Declared In
* `SNAudioMix.h`

<a name="//api/name/micVolume" title="micVolume"></a>
### micVolume

0 ~ 100
default is 100

`@property (nonatomic, assign) NSInteger micVolume`

#### Discussion
0 ~ 100
default is 100

#### Declared In
* `SNAudioMix.h`

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/processMix:bgmBuffer:mixedOutBuffer:" title="processMix:bgmBuffer:mixedOutBuffer:"></a>
### processMix:bgmBuffer:mixedOutBuffer:

mic的PCM数据

`- (void)processMix:(short *)*micBuf* bgmBuffer:(short *)*bgmBuf* mixedOutBuffer:(short **)*mixedOutBuf*`

#### Parameters

*micBuf*  
&nbsp;&nbsp;&nbsp;mic的PCM数据  

*bgmBuf*  
&nbsp;&nbsp;&nbsp;bgm的PCM数据  

*mixedOutBuf*  
&nbsp;&nbsp;&nbsp;混音后的PCM数据，内部会回传处理好的数组地址，外界无需关心内存管理  

#### Declared In
* `SNAudioMix.h`

