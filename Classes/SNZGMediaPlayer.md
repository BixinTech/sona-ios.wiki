# SNZGMediaPlayer Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Declared in** SNZGMediaPlayer.h<br />  
SNZGMediaPlayer.m  

## Tasks

### 

[&ndash;&nbsp;localPlayer](#//api/name/localPlayer)  

[&ndash;&nbsp;auxPlayer](#//api/name/auxPlayer)  

[&ndash;&nbsp;pcmPlayer](#//api/name/pcmPlayer)  

[&ndash;&nbsp;destroyAuxPlayer](#//api/name/destroyAuxPlayer)  

[&ndash;&nbsp;destroyLocalPlayer](#//api/name/destroyLocalPlayer)  

[&ndash;&nbsp;destroyPCMPlayer](#//api/name/destroyPCMPlayer)  

[&ndash;&nbsp;destroyPlayer](#//api/name/destroyPlayer)  

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/auxPlayer" title="auxPlayer"></a>
### auxPlayer

本地播放器，播放时将媒体声音混入流中

`- (id&lt;SNMediaPlayer&gt;)auxPlayer`

#### Discussion
本地播放器，播放时将媒体声音混入流中

#### Declared In
* `SNZGMediaPlayer.h`

<a name="//api/name/destroyAuxPlayer" title="destroyAuxPlayer"></a>
### destroyAuxPlayer

销毁 aux player

`- (void)destroyAuxPlayer`

#### Discussion
销毁 aux player

#### Declared In
* `SNZGMediaPlayer.h`

<a name="//api/name/destroyLocalPlayer" title="destroyLocalPlayer"></a>
### destroyLocalPlayer

销毁 local player

`- (void)destroyLocalPlayer`

#### Discussion
销毁 local player

#### Declared In
* `SNZGMediaPlayer.h`

<a name="//api/name/destroyPCMPlayer" title="destroyPCMPlayer"></a>
### destroyPCMPlayer

销毁 pcm player

`- (void)destroyPCMPlayer`

#### Discussion
销毁 pcm player

#### Declared In
* `SNZGMediaPlayer.h`

<a name="//api/name/destroyPlayer" title="destroyPlayer"></a>
### destroyPlayer

销毁所有的 player

`- (void)destroyPlayer`

#### Discussion
销毁所有的 player

#### Declared In
* `SNZGMediaPlayer.h`

<a name="//api/name/localPlayer" title="localPlayer"></a>
### localPlayer

本地播放器，不会将媒声音混入流中

`- (id&lt;SNMediaPlayer&gt;)localPlayer`

#### Discussion
本地播放器，不会将媒声音混入流中

#### Declared In
* `SNZGMediaPlayer.h`

<a name="//api/name/pcmPlayer" title="pcmPlayer"></a>
### pcmPlayer

PCM 本地播放器

`- (id&lt;SNPCMPlayer&gt;)pcmPlayer`

#### Discussion
PCM 本地播放器

#### Declared In
* `SNZGMediaPlayer.h`

