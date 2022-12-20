# SRDeviceMode Constants Reference

&nbsp;&nbsp;**Declared in** SNConstant.h  

### SRDeviceMode

#### Definition
    typedef NS_ENUM(NSInteger, SRDeviceMode ) {   
        
        SRDeviceModeGeneral,
        
        SRDeviceModeCommunication,
        
    };

#### Constants

<a name="" title="SRDeviceModeGeneral"></a><code>SRDeviceModeGeneral</code>

普通模式。麦上麦下都走媒体模式。不会开启系统的AEC，音质高。

&nbsp;&nbsp;&nbsp;Declared In `SNConstant.h`.

<a name="" title="SRDeviceModeCommunication"></a><code>SRDeviceModeCommunication</code>

通话模式。麦上通话模式，麦下媒体模式。会先经过系统AEC，音质会劣于 General 。

&nbsp;&nbsp;&nbsp;Declared In `SNConstant.h`.

