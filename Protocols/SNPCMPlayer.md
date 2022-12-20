# SNPCMPlayer Protocol Reference

&nbsp;&nbsp;**Conforms to** NSObject  
&nbsp;&nbsp;**Declared in** SNPCMPlayer.h  

## Tasks

### 

[&nbsp;&nbsp;provider](#//api/name/provider) *property* *required method*

[&ndash;&nbsp;startPlay](#//api/name/startPlay)  *required method*

[&ndash;&nbsp;stopPlay](#//api/name/stopPlay)  *required method*

[&ndash;&nbsp;getPCMFormat](#//api/name/getPCMFormat)  *required method*

[&ndash;&nbsp;setVolume:](#//api/name/setVolume:)  *required method*

[&ndash;&nbsp;volume](#//api/name/volume)  *required method*

[&ndash;&nbsp;destroy](#//api/name/destroy)  *required method*

## Properties

<a name="//api/name/provider" title="provider"></a>
### provider

PCM 提供方

`@property (nonatomic, weak) id&lt;SNPCMPlayerProvider&gt; provider`

#### Discussion
PCM 提供方

#### Declared In
* `SNPCMPlayer.h`

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/destroy" title="destroy"></a>
### destroy

销毁播放器，再次使用时需要重新初始化

`- (void)destroy`

#### Discussion
销毁播放器，再次使用时需要重新初始化

#### Declared In
* `SNPCMPlayer.h`

<a name="//api/name/getPCMFormat" title="getPCMFormat"></a>
### getPCMFormat

通过该接口，可以获取当前房间内的PCM数据格式

`- (SNPCMFormat *)getPCMFormat`

#### Discussion
通过该接口，可以获取当前房间内的PCM数据格式

#### Declared In
* `SNPCMPlayer.h`

<a name="//api/name/setVolume:" title="setVolume:"></a>
### setVolume:

设置播放音量，默认 30

`- (void)setVolume:(int)*volume*`

#### Discussion
设置播放音量，默认 30

#### Declared In
* `SNPCMPlayer.h`

<a name="//api/name/startPlay" title="startPlay"></a>
### startPlay

开始播放

`- (void)startPlay`

#### Discussion
开始播放

#### Declared In
* `SNPCMPlayer.h`

<a name="//api/name/stopPlay" title="stopPlay"></a>
### stopPlay

停止播放

`- (void)stopPlay`

#### Discussion
停止播放

#### Declared In
* `SNPCMPlayer.h`

<a name="//api/name/volume" title="volume"></a>
### volume

获取播放音量

`- (int)volume`

#### Discussion
获取播放音量

#### Declared In
* `SNPCMPlayer.h`

