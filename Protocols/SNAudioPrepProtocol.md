# SNAudioPrepProtocol Protocol Reference

&nbsp;&nbsp;**Conforms to** NSObject  
&nbsp;&nbsp;**Declared in** SNAudioPrepProtocol.h  

## Tasks

### 

[&ndash;&nbsp;audioFrameFormat:sampleRate:presentationTime:](#//api/name/audioFrameFormat:sampleRate:presentationTime:)  *required method*

[&ndash;&nbsp;audioPreprocessWithInFrame:outFrame:length:](#//api/name/audioPreprocessWithInFrame:outFrame:length:)  *required method*

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/audioFrameFormat:sampleRate:presentationTime:" title="audioFrameFormat:sampleRate:presentationTime:"></a>
### audioFrameFormat:sampleRate:presentationTime:

PCM 数据格式，调用方可以在该回调用拿到格式信息，用来初始化自己的音频处理单元
channels: 通道数
sampleRate: 采样率
presentationTime: 帧时长

`- (void)audioFrameFormat:(int)*channels* sampleRate:(int)*sampleRate* presentationTime:(float)*presentationTime*`

#### Discussion
PCM 数据格式，调用方可以在该回调用拿到格式信息，用来初始化自己的音频处理单元
channels: 通道数
sampleRate: 采样率
presentationTime: 帧时长

#### Declared In
* `SNAudioPrepProtocol.h`

<a name="//api/name/audioPreprocessWithInFrame:outFrame:length:" title="audioPreprocessWithInFrame:outFrame:length:"></a>
### audioPreprocessWithInFrame:outFrame:length:

预处理回调
inFrame: 输入帧
outFrame: 处理后的输出帧
length: 输入帧的长度

`- (void)audioPreprocessWithInFrame:(unsigned char *)*inFrame* outFrame:(unsigned char *)*outFrame* length:(int)*inFrameLength*`

#### Discussion
预处理回调
inFrame: 输入帧
outFrame: 处理后的输出帧
length: 输入帧的长度

#### Declared In
* `SNAudioPrepProtocol.h`

