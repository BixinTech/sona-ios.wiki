# SNThreadSafeDictionary Class Reference

&nbsp;&nbsp;**Inherits from** NSMutableDictionary  
&nbsp;&nbsp;**Declared in** SNThreadSafeDictionary.h<br />  
SNThreadSafeDictionary.m  

## Overview

A simple implementation of thread safe mutable dictionary.Generally, access performance is lower than NSMutableDictionary,
but higher than using @synchronized, NSLock, or pthread_mutex_t.It&rsquo;s also compatible with the custom methods in <code>NSDictionary(YYAdd)</code>
and <code>NSMutableDictionary(YYAdd)</code>source code from YYKit

<strong>Warning:</strong> Fast enumerate(for&hellip;in) and enumerator is not thread safe,
use enumerate using block instead. When enumerate or sort with block/callback,
do <em>NOT</em> send message to the dictionary inside the block/callback.

