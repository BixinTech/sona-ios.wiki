# SNAudioPreprocessProxy Protocol Reference

&nbsp;&nbsp;**Conforms to** NSObject  
&nbsp;&nbsp;**Declared in** SNAudioPreprocessProxy.h  

## Tasks

### 

[&ndash;&nbsp;enableAudioPreprocess:](#//api/name/enableAudioPreprocess:)  *required method*

[&ndash;&nbsp;disableAudioPreprocess:](#//api/name/disableAudioPreprocess:)  *required method*

[&ndash;&nbsp;closeAudioPreprocess](#//api/name/closeAudioPreprocess)  *required method*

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

