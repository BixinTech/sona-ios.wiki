# SNTXAudioPrepProxy Class Reference

&nbsp;&nbsp;**Inherits from** NSObject  
&nbsp;&nbsp;**Conforms to** <a href="../Protocols/SNAudioPreprocessProxy.html">SNAudioPreprocessProxy</a><br />  
<a href="../Protocols/SNPCMPlayer.html">SNPCMPlayer</a><br />  
TRTCAudioFrameDelegate  
&nbsp;&nbsp;**Declared in** SNTXAudioPrepProxy.h<br />  
SNTXAudioPrepProxy.mm  

## Tasks

### 

[&ndash;&nbsp;enableAudioPreprocess:](#//api/name/enableAudioPreprocess:)  

[&ndash;&nbsp;disableAudioPreprocess:](#//api/name/disableAudioPreprocess:)  

[&ndash;&nbsp;closeAudioPreprocess](#//api/name/closeAudioPreprocess)  

[&ndash;&nbsp;startPlay](#//api/name/startPlay)  

[&ndash;&nbsp;stopPlay](#//api/name/stopPlay)  

[&ndash;&nbsp;getPCMFormat](#//api/name/getPCMFormat)  

[&ndash;&nbsp;setProvider:](#//api/name/setProvider:)  

[&ndash;&nbsp;destroy](#//api/name/destroy)  

[&ndash;&nbsp;setVolume:](#//api/name/setVolume:)  

[&ndash;&nbsp;volume](#//api/name/volume)  

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/closeAudioPreprocess" title="closeAudioPreprocess"></a>
### closeAudioPreprocess

关闭音频预处理

`- (void)closeAudioPreprocess`

#### Discussion
关闭音频预处理

#### Declared In
* `SNAudioPreprocessProxy.h`

<a name="//api/name/destroy" title="destroy"></a>
### destroy

销毁播放器，再次使用时需要重新初始化

`- (void)destroy`

#### Discussion
销毁播放器，再次使用时需要重新初始化

#### Declared In
* `SNPCMPlayer.h`

<a name="//api/name/disableAudioPreprocess:" title="disableAudioPreprocess:"></a>
### disableAudioPreprocess:

关闭指定的音频预处理

`- (void)disableAudioPreprocess:(id&lt;SNAudioPrepProtocol&gt;)*processor*`

#### Discussion
关闭指定的音频预处理

#### Declared In
* `SNAudioPreprocessProxy.h`

<a name="//api/name/enableAudioPreprocess:" title="enableAudioPreprocess:"></a>
### enableAudioPreprocess:

开启音频预处理

`- (void)enableAudioPreprocess:(id&lt;SNAudioPrepProtocol&gt;)*processor*`

#### Discussion
开启音频预处理

#### Declared In
* `SNAudioPreprocessProxy.h`

<a name="//api/name/getPCMFormat" title="getPCMFormat"></a>
### getPCMFormat

通过该接口，可以获取当前房间内的PCM数据格式

`- (SNPCMFormat *)getPCMFormat`

#### Discussion
通过该接口，可以获取当前房间内的PCM数据格式

#### Declared In
* `SNPCMPlayer.h`

<a name="//api/name/setProvider:" title="setProvider:"></a>
### setProvider:

PCM 提供方

`- (void)setProvider:(id&lt;SNPCMPlayerProvider&gt;)*provider*`

#### Discussion
PCM 提供方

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

