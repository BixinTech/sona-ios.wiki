# SNCode Constants Reference

&nbsp;&nbsp;**Declared in** SNCode.h  

### SNCode

Soraka Log

#### Definition
    typedef NS_ENUM(NSInteger, SNCode ) {   
        
        SNCodeNoError = 0,
        
        SNCodeZegoInitSDKSuccess = 11001,
        
        SNCodeZegoInitSDKFail = -11001,
        
        SNCodeZegoUnInitSDKSuccess = 11002,
        
        SNCodeZegoUnInitSDKSuccessFail = -11002,
        
        SNCodeZegoPublishStreamSuccess = 11003,
        
        SNCodeZegoPublishStreamFail = -11003,
        
        SNCodeZegoPublishCallbackSuccess = 11004,
        
        SNCodeZegoPublishCallbackFail = -11004,
        
        SNCodeZegoStopPublishSuccess = 11005,
        
        SNCodeZegoStopPublishFail = -11005,
        
        SNCodeZegoStartPullMultiStreamSuccess = 11006,
        
        SNCodeZegoStartPullMultiStreamFail = -11006,
        
        SNCodeZegoPullStreamCallbackSuccess = 11007,
        
        SNCodeZegoPullStreamCallbackFail = -11007,
        
        SNCodeZegoStopPullMultiStreamSuccess = 11008,
        
        SNCodeZegoStopPullMultiStreamFail = -11008,
        
        SNCodeZegoEnterSuccess = 11010,
        
        SNCodeZegoEnterFail = -11010,
        
        SNCodeZegoLeaveSuccess = 11011,
        
        SNCodeZegoLeaveFail = -11011,
        
        SNCodeZegoMicSuccess = 11012,
        
        SNCodeZegoMicFail = -11012,
        
        SNCodeZegoSetUserSuccess = 11013,
        
        SNCodeZegoSetUserFail = -11013,
        
        SNCodeZegoMuteSuccess = 11014,
        
        SNCodeZegoMuteFail = -11014,
        
        SNCodeZegoDisconnect = -11015,
        
        SNCodeZGSpeakerSuccess = 11017,
        
        SNCodeZGSpeakerFail = -11017,
        
        SNCodeZGBGMPlaySuccess = 11018,
        
        SNCodeZGBGMPlayFail = -11018,
        
        SNCodeZGBGMStopSuccess = 11019,
        
        SNCodeZGBGMStopFail = -11019,
        
        SNCodeZGBGMPauseSuccess = 11020,
        
        SNCodeZGBGMPauseFail = -11020,
        
        SNCodeZGBGMResumeSuccess = 11021,
        
        SNCodeZGBGMResumeFail = -11021,
        
        SNCodeZGBGMSetPositionSuccess = 11022,
        
        SNCodeZGBGMRSetPositionFail = -11022,
        
        SNCodeZGBGMSetVolumeSuccess = 11023,
        
        SNCodeZGBGMRSetVolumeFail = -11023,
        
        SNCodeZGSetFrontCameraSuccess = 11024,
        
        SNCodeZGSetFrontCameraFail = -11024,
        
        SNCodeZGSetCameraSuccess = 11025,
        
        SNCodeZGSetCameraFail = -11025,
        
        SNCodeZGSetAVConfigSuccess = 11026,
        
        SNCodeZGSetAVConfigFail = -11026,
        
        SNCodeZGPullMixStreamSuccess = 11027,
        
        SNCodeZGPullMixStreamFail = -11027,
        
        SNCodeZGStopPullMixStreamSuccess = 11028,
        
        SNCodeZGStopPullMixStreamFail = -11028,
        
        SNCodeTXEnterSuccess = 12010,
        
        SNCodeTXEnterFail = -12010,
        
        SNCodeTXLeaveSuccess = 12011,
        
        SNCodeTXLeaveFail = -12011,
        
        SNCodeTXMicSuccess = 12012,
        
        SNCodeTXMicFail = -12012,
        
        SNCodeTXDisconnection = -12015,
        
        SNCodeTXPublishStreamSuccess = 12003,
        
        SNCodeTXPublishStreamFail = -12003,
        
        SNCodeTXStopPublishSuccess = 12005,
        
        SNCodeTXStopPublishFail = -12005,
        
        SNCodeTXStartPullMultiStreamSuccess = 12006,
        
        SNCodeTXStartPullMultiStreamFail = -12006,
        
        SNCodeTXStopPullMultiStreamSuccess = 12008,
        
        SNCodeTXStopPullMultiStreamFail = -12008,
        
        SNCodeTXSpeakerSuccess = 12017,
        
        SNCodeTXSpeakerFail = -12017,
        
        SNCodeTXBGMPlaySuccess = 12018,
        
        SNCodeTXBGMPlayFail = -12018,
        
        SNCodeTXBGMStopSuccess = 12019,
        
        SNCodeTXBGMStopFail = -12019,
        
        SNCodeTXBGMPauseSuccess = 12020,
        
        SNCodeTXBGMPauseFail = -12020,
        
        SNCodeTXBGMResumeSuccess = 12021,
        
        SNCodeTXBGMResumeFail = -12021,
        
        SNCodeTXBGMSetPositionSuccess = 12022,
        
        SNCodeTXBGMRSetPositionFail = -12022,
        
        SNCodeTXBGMSetVolumeSuccess = 12023,
        
        SNCodeTXBGMRSetVolumeFail = -12023,
        
        SNCodeTXPullMixStreamSuccess = 12027,
        
        SNCodeTXPullMixStreamFail = -12027,
        
        SNCodeTXStopPullMixStreamSuccess = 12028,
        
        SNCodeTXStopPullMixStreamFail = -12028,
        
        SNCodeAudioBreak = -14001,
        
        SNCodeAudioEnd = -14002,
        
        SNCodeNIMEnterSuccess = 21002,
        
        SNCodeNIMEnterFail = -21002,
        
        SNCodeNIMIlleagl = -21003,
        
        SNCodeMCREnterSuccess = 22002,
        
        SNCodeMCREnterFail = -22002,
        
        SNCodeMCRIlleagl = -22003,
        
        SNCodeDeviceError = -3000,
        
    };

#### Constants

<a name="" title="SNCodeNoError"></a><code>SNCodeNoError</code>

无错误

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoInitSDKSuccess"></a><code>SNCodeZegoInitSDKSuccess</code>

即构SDK初始化成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoInitSDKFail"></a><code>SNCodeZegoInitSDKFail</code>

即构SDK初始化失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoUnInitSDKSuccess"></a><code>SNCodeZegoUnInitSDKSuccess</code>

即构SDK反初始化成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoUnInitSDKSuccessFail"></a><code>SNCodeZegoUnInitSDKSuccessFail</code>

即构SDK反初始化失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoPublishStreamSuccess"></a><code>SNCodeZegoPublishStreamSuccess</code>

即构推流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoPublishStreamFail"></a><code>SNCodeZegoPublishStreamFail</code>

即构推流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoPublishCallbackSuccess"></a><code>SNCodeZegoPublishCallbackSuccess</code>

即构推流回调成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoPublishCallbackFail"></a><code>SNCodeZegoPublishCallbackFail</code>

即构推流回调失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoStopPublishSuccess"></a><code>SNCodeZegoStopPublishSuccess</code>

即构停止推流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoStopPublishFail"></a><code>SNCodeZegoStopPublishFail</code>

即构停止推流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoStartPullMultiStreamSuccess"></a><code>SNCodeZegoStartPullMultiStreamSuccess</code>

即构拉多流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoStartPullMultiStreamFail"></a><code>SNCodeZegoStartPullMultiStreamFail</code>

即构拉多流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoPullStreamCallbackSuccess"></a><code>SNCodeZegoPullStreamCallbackSuccess</code>

即构拉流回调成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoPullStreamCallbackFail"></a><code>SNCodeZegoPullStreamCallbackFail</code>

即构拉流回调失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoStopPullMultiStreamSuccess"></a><code>SNCodeZegoStopPullMultiStreamSuccess</code>

即构停止拉流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoStopPullMultiStreamFail"></a><code>SNCodeZegoStopPullMultiStreamFail</code>

即构停止拉流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoEnterSuccess"></a><code>SNCodeZegoEnterSuccess</code>

即构登录房间成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoEnterFail"></a><code>SNCodeZegoEnterFail</code>

即构登录房间失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoLeaveSuccess"></a><code>SNCodeZegoLeaveSuccess</code>

即构退出房间成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoLeaveFail"></a><code>SNCodeZegoLeaveFail</code>

即构退出房间失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoMicSuccess"></a><code>SNCodeZegoMicSuccess</code>

即构操作麦克风成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoMicFail"></a><code>SNCodeZegoMicFail</code>

即构操作麦克风失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoSetUserSuccess"></a><code>SNCodeZegoSetUserSuccess</code>

即构设置用户成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoSetUserFail"></a><code>SNCodeZegoSetUserFail</code>

即构设置用户失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoMuteSuccess"></a><code>SNCodeZegoMuteSuccess</code>

即构操作音量成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoMuteFail"></a><code>SNCodeZegoMuteFail</code>

即构操作音量成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZegoDisconnect"></a><code>SNCodeZegoDisconnect</code>

即构断开连接

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGSpeakerSuccess"></a><code>SNCodeZGSpeakerSuccess</code>

即构切换扬声器成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGSpeakerFail"></a><code>SNCodeZGSpeakerFail</code>

即构切换扬声器失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMPlaySuccess"></a><code>SNCodeZGBGMPlaySuccess</code>

即构播放bgm完成

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMPlayFail"></a><code>SNCodeZGBGMPlayFail</code>

即构播放bgm失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMStopSuccess"></a><code>SNCodeZGBGMStopSuccess</code>

即构停止播放bgm成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMStopFail"></a><code>SNCodeZGBGMStopFail</code>

即构停止播放bgm失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMPauseSuccess"></a><code>SNCodeZGBGMPauseSuccess</code>

即构暂停播放bgm成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMPauseFail"></a><code>SNCodeZGBGMPauseFail</code>

即构停止播放bgm失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMResumeSuccess"></a><code>SNCodeZGBGMResumeSuccess</code>

即构继续播放bgm成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMResumeFail"></a><code>SNCodeZGBGMResumeFail</code>

即构继续播放bgm失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMSetPositionSuccess"></a><code>SNCodeZGBGMSetPositionSuccess</code>

即构继续播放bgm成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMRSetPositionFail"></a><code>SNCodeZGBGMRSetPositionFail</code>

即构继续播放bgm失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMSetVolumeSuccess"></a><code>SNCodeZGBGMSetVolumeSuccess</code>

即构设置bgm音量成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGBGMRSetVolumeFail"></a><code>SNCodeZGBGMRSetVolumeFail</code>

即构设置bgm音量失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGSetFrontCameraSuccess"></a><code>SNCodeZGSetFrontCameraSuccess</code>

即构设置前置摄像头成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGSetFrontCameraFail"></a><code>SNCodeZGSetFrontCameraFail</code>

即构设置前置摄像头失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGSetCameraSuccess"></a><code>SNCodeZGSetCameraSuccess</code>

即构设置摄像头成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGSetCameraFail"></a><code>SNCodeZGSetCameraFail</code>

即构设置摄像头失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGSetAVConfigSuccess"></a><code>SNCodeZGSetAVConfigSuccess</code>

即构设置视频推流信息成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGSetAVConfigFail"></a><code>SNCodeZGSetAVConfigFail</code>

即构设置视频推流信息失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGPullMixStreamSuccess"></a><code>SNCodeZGPullMixStreamSuccess</code>

即构拉混流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGPullMixStreamFail"></a><code>SNCodeZGPullMixStreamFail</code>

即构拉混流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGStopPullMixStreamSuccess"></a><code>SNCodeZGStopPullMixStreamSuccess</code>

即构停止拉混流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeZGStopPullMixStreamFail"></a><code>SNCodeZGStopPullMixStreamFail</code>

即构停止拉混流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXEnterSuccess"></a><code>SNCodeTXEnterSuccess</code>

腾讯登录房间成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXEnterFail"></a><code>SNCodeTXEnterFail</code>

腾讯登录房间失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXLeaveSuccess"></a><code>SNCodeTXLeaveSuccess</code>

腾讯登出房间成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXLeaveFail"></a><code>SNCodeTXLeaveFail</code>

腾讯登出房间失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXMicSuccess"></a><code>SNCodeTXMicSuccess</code>

腾讯操作麦克风成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXMicFail"></a><code>SNCodeTXMicFail</code>

腾讯操作麦克风失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXDisconnection"></a><code>SNCodeTXDisconnection</code>

腾讯房间断链

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXPublishStreamSuccess"></a><code>SNCodeTXPublishStreamSuccess</code>

腾讯推流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXPublishStreamFail"></a><code>SNCodeTXPublishStreamFail</code>

腾讯推流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXStopPublishSuccess"></a><code>SNCodeTXStopPublishSuccess</code>

腾讯停止推流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXStopPublishFail"></a><code>SNCodeTXStopPublishFail</code>

腾讯停止推流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXStartPullMultiStreamSuccess"></a><code>SNCodeTXStartPullMultiStreamSuccess</code>

腾讯拉多流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXStartPullMultiStreamFail"></a><code>SNCodeTXStartPullMultiStreamFail</code>

腾讯拉多流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXStopPullMultiStreamSuccess"></a><code>SNCodeTXStopPullMultiStreamSuccess</code>

腾讯停止拉流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXStopPullMultiStreamFail"></a><code>SNCodeTXStopPullMultiStreamFail</code>

腾讯停止拉流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXSpeakerSuccess"></a><code>SNCodeTXSpeakerSuccess</code>

腾讯切换扬声器成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXSpeakerFail"></a><code>SNCodeTXSpeakerFail</code>

腾讯切换扬声器失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMPlaySuccess"></a><code>SNCodeTXBGMPlaySuccess</code>

腾讯播放bgm完成

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMPlayFail"></a><code>SNCodeTXBGMPlayFail</code>

腾讯播放bgm失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMStopSuccess"></a><code>SNCodeTXBGMStopSuccess</code>

腾讯停止播放bgm成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMStopFail"></a><code>SNCodeTXBGMStopFail</code>

腾讯停止播放bgm失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMPauseSuccess"></a><code>SNCodeTXBGMPauseSuccess</code>

腾讯暂停播放bgm成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMPauseFail"></a><code>SNCodeTXBGMPauseFail</code>

腾讯停止播放bgm失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMResumeSuccess"></a><code>SNCodeTXBGMResumeSuccess</code>

腾讯继续播放bgm成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMResumeFail"></a><code>SNCodeTXBGMResumeFail</code>

腾讯继续播放bgm失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMSetPositionSuccess"></a><code>SNCodeTXBGMSetPositionSuccess</code>

腾讯继续播放bgm成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMRSetPositionFail"></a><code>SNCodeTXBGMRSetPositionFail</code>

腾讯继续播放bgm失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMSetVolumeSuccess"></a><code>SNCodeTXBGMSetVolumeSuccess</code>

腾讯设置bgm音量成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXBGMRSetVolumeFail"></a><code>SNCodeTXBGMRSetVolumeFail</code>

腾讯设置bgm音量失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXPullMixStreamSuccess"></a><code>SNCodeTXPullMixStreamSuccess</code>

腾讯拉混流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXPullMixStreamFail"></a><code>SNCodeTXPullMixStreamFail</code>

腾讯拉混流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXStopPullMixStreamSuccess"></a><code>SNCodeTXStopPullMixStreamSuccess</code>

腾讯停止拉混流成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeTXStopPullMixStreamFail"></a><code>SNCodeTXStopPullMixStreamFail</code>

腾讯停止拉混流失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeAudioBreak"></a><code>SNCodeAudioBreak</code>

音频卡顿开始

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeAudioEnd"></a><code>SNCodeAudioEnd</code>

音频卡顿结束

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeNIMEnterSuccess"></a><code>SNCodeNIMEnterSuccess</code>

进入聊天室成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeNIMEnterFail"></a><code>SNCodeNIMEnterFail</code>

进入聊天室失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeNIMIlleagl"></a><code>SNCodeNIMIlleagl</code>

聊天室异常

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeMCREnterSuccess"></a><code>SNCodeMCREnterSuccess</code>

进入Mercury聊天室成功

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeMCREnterFail"></a><code>SNCodeMCREnterFail</code>

进入Mercury聊天室失败

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeMCRIlleagl"></a><code>SNCodeMCRIlleagl</code>

Mercury聊天室异常

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

<a name="" title="SNCodeDeviceError"></a><code>SNCodeDeviceError</code>

设备报Device error错误码

&nbsp;&nbsp;&nbsp;Declared In `SNCode.h`.

#### Declared In
`SNCode.h`

