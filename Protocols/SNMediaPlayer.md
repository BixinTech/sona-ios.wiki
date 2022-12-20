# SNMediaPlayer Protocol Reference

&nbsp;&nbsp;**Conforms to** NSObject  
&nbsp;&nbsp;**Declared in** SNMediaPlayer.h  

## Overview

多媒体播放器, 支持aac, mp3, m4a, mp4

## Tasks

### 

[&ndash;&nbsp;playWithPath:isRepeat:](#//api/name/playWithPath:isRepeat:)  *required method*

[&ndash;&nbsp;playVideoWithPath:isRepeat:inView:](#//api/name/playVideoWithPath:isRepeat:inView:)  *required method*

[&ndash;&nbsp;stop](#//api/name/stop)  *required method*

[&ndash;&nbsp;pause](#//api/name/pause)  *required method*

[&ndash;&nbsp;resume](#//api/name/resume)  *required method*

[&ndash;&nbsp;setVolume:](#//api/name/setVolume:)  *required method*

[&ndash;&nbsp;volume](#//api/name/volume)  *required method*

[&ndash;&nbsp;duration](#//api/name/duration)  *required method*

[&ndash;&nbsp;duration:](#//api/name/duration:)  *required method*

[&ndash;&nbsp;seekTo:](#//api/name/seekTo:)  *required method*

[&ndash;&nbsp;onPlayProgress](#//api/name/onPlayProgress)  *required method*

[&ndash;&nbsp;onPlayBegin](#//api/name/onPlayBegin)  *required method*

[&ndash;&nbsp;onPlayEnd](#//api/name/onPlayEnd)  *required method*

[&ndash;&nbsp;onBufferBegin](#//api/name/onBufferBegin)  *required method*

[&ndash;&nbsp;onBufferEnd](#//api/name/onBufferEnd)  *required method*

[&ndash;&nbsp;onPlayError](#//api/name/onPlayError)  *required method*

[&ndash;&nbsp;playerIdentifier](#//api/name/playerIdentifier)  *required method*

[&ndash;&nbsp;setView:](#//api/name/setView:)  *required method*

[&ndash;&nbsp;getAudioStreamCount](#//api/name/getAudioStreamCount)  *required method*

[&ndash;&nbsp;setAudioStream:](#//api/name/setAudioStream:)  *required method*

[&ndash;&nbsp;destroy](#//api/name/destroy)  *required method*

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/destroy" title="destroy"></a>
### destroy

`- (void)destroy`

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/duration" title="duration"></a>
### duration

获取当前长度

`- (RACSignal *)duration`

#### Return Value
bgm 时长，单位毫秒

#### Discussion
获取当前长度

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/duration:" title="duration:"></a>
### duration:

获取指定路径长度

`- (RACSignal *)duration:(NSString *)*path*`

#### Return Value
bgm 时长，单位毫秒

#### Discussion
获取指定路径长度

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/getAudioStreamCount" title="getAudioStreamCount"></a>
### getAudioStreamCount

获取音轨数量

`- (NSInteger)getAudioStreamCount`

#### Discussion
获取音轨数量

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/onBufferBegin" title="onBufferBegin"></a>
### onBufferBegin

开始缓冲回调

`- (RACSubject *)onBufferBegin`

#### Discussion
开始缓冲回调

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/onBufferEnd" title="onBufferEnd"></a>
### onBufferEnd

结束缓冲回调

`- (RACSubject *)onBufferEnd`

#### Discussion
结束缓冲回调

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/onPlayBegin" title="onPlayBegin"></a>
### onPlayBegin

播放开始

`- (RACSubject *)onPlayBegin`

#### Discussion
播放开始

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/onPlayEnd" title="onPlayEnd"></a>
### onPlayEnd

播放结束

`- (RACSubject *)onPlayEnd`

#### Discussion
播放结束

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/onPlayError" title="onPlayError"></a>
### onPlayError

播放失败回调

`- (RACSubject *)onPlayError`

#### Discussion
播放失败回调

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/onPlayProgress" title="onPlayProgress"></a>
### onPlayProgress

播放进度回调，回调的频率默认是 1000ms。
注意：回调不在主线程，涉及到UI请自行切换到主线程

`- (RACSubject *)onPlayProgress`

#### Discussion
播放进度回调，回调的频率默认是 1000ms。
注意：回调不在主线程，涉及到UI请自行切换到主线程

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/pause" title="pause"></a>
### pause

暂停播放

`- (RACSignal *)pause`

#### Return Value
完成回调

#### Discussion
暂停播放

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/playVideoWithPath:isRepeat:inView:" title="playVideoWithPath:isRepeat:inView:"></a>
### playVideoWithPath:isRepeat:inView:

播放视频

`- (RACSignal *)playVideoWithPath:(NSString *)*path* isRepeat:(BOOL)*isRepeat* inView:(nullable UIView *)*view*`

#### Parameters

*path*  
&nbsp;&nbsp;&nbsp;路径  

*isRepeat*  
&nbsp;&nbsp;&nbsp;是否重复播放  

*view*  
&nbsp;&nbsp;&nbsp;用于展示视频的 view  

#### Return Value
开始播放回调

#### Discussion
播放视频

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/playWithPath:isRepeat:" title="playWithPath:isRepeat:"></a>
### playWithPath:isRepeat:

播放

`- (RACSignal *)playWithPath:(NSString *)*path* isRepeat:(BOOL)*isRepeat*`

#### Parameters

*path*  
&nbsp;&nbsp;&nbsp;路径  

*isRepeat*  
&nbsp;&nbsp;&nbsp;是否重复播放  

#### Return Value
开始播放回调

#### Discussion
播放

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/playerIdentifier" title="playerIdentifier"></a>
### playerIdentifier

`- (NSInteger)playerIdentifier`

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/resume" title="resume"></a>
### resume

继续播放

`- (RACSignal *)resume`

#### Return Value
完成回调

#### Discussion
继续播放

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/seekTo:" title="seekTo:"></a>
### seekTo:

设置当前播放位置, 单位毫秒

`- (RACSignal *)seekTo:(NSInteger)*position*`

#### Return Value
完成回调，包含的值为seek的最终值(会和position有偏差)

#### Discussion
设置当前播放位置, 单位毫秒

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/setAudioStream:" title="setAudioStream:"></a>
### setAudioStream:

设置播放音轨

`- (BOOL)setAudioStream:(SNPlayerAudioStreamIndex)*index*`

#### Parameters

*index*  
&nbsp;&nbsp;&nbsp;音轨下标，@see SNPlayerAudioStreamIndex，
        default is SNPlayerAudioStreamIndexOri  

#### Discussion
设置播放音轨

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/setView:" title="setView:"></a>
### setView:

设置(更新)播放器播放的 view

`- (void)setView:(nullable UIView *)*view*`

#### Discussion
设置(更新)播放器播放的 view

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/setVolume:" title="setVolume:"></a>
### setVolume:

设置音量, 音量大小，100为正常音量，取值范围为0 - 200；默认值：100

`- (void)setVolume:(NSInteger)*volume*`

#### Discussion
设置音量, 音量大小，100为正常音量，取值范围为0 - 200；默认值：100

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/stop" title="stop"></a>
### stop

停止播放

`- (RACSignal *)stop`

#### Return Value
完成回调

#### Discussion
停止播放

#### Declared In
* `SNMediaPlayer.h`

<a name="//api/name/volume" title="volume"></a>
### volume

获取音量大小，范围为0-200

`- (NSInteger)volume`

#### Discussion
获取音量大小，范围为0-200

#### Declared In
* `SNMediaPlayer.h`

