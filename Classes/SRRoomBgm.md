# SRRoomBgm Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Declared in** SRRoomBgm.h<br />  
SRRoomBgm.m  

## Tasks

### 

[&ndash;&nbsp;updateConfigWithModel:](#//api/name/updateConfigWithModel:)  

[&ndash;&nbsp;auxPlayer](#//api/name/auxPlayer)  

[&ndash;&nbsp;localPlayer](#//api/name/localPlayer)  

[&ndash;&nbsp;musicPlayer](#//api/name/musicPlayer)  

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/auxPlayer" title="auxPlayer"></a>
### auxPlayer

混流播放器，播放的同时，会将数据推到流中

`- (id&lt;SNMediaPlayer&gt;)auxPlayer`

#### Discussion
混流播放器，播放的同时，会将数据推到流中

#### Declared In
* `SRRoomBgm.h`

<a name="//api/name/localPlayer" title="localPlayer"></a>
### localPlayer

本地播放器，不会将播放的数据混入流中

`- (id&lt;SNMediaPlayer&gt;)localPlayer`

#### Discussion
本地播放器，不会将播放的数据混入流中

#### Declared In
* `SRRoomBgm.h`

<a name="//api/name/musicPlayer" title="musicPlayer"></a>
### musicPlayer

版权音乐播放器。详情见 <a href="../Protocols/SNCopyrightedMediaPlayer.html"><code>SNCopyrightedMediaPlayer</code></a>

`- (id&lt;SNCopyrightedMediaPlayer&gt;)musicPlayer`

#### Discussion
版权音乐播放器。详情见 <a href="../Protocols/SNCopyrightedMediaPlayer.html"><code>SNCopyrightedMediaPlayer</code></a>

#### Declared In
* `SRRoomBgm.h`

<a name="//api/name/updateConfigWithModel:" title="updateConfigWithModel:"></a>
### updateConfigWithModel:

更新配置

`- (void)updateConfigWithModel:(SNConfigModel *)*model*`

#### Discussion
更新配置

#### Declared In
* `SRRoomBgm.h`

