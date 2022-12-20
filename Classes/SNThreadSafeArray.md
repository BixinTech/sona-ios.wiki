# SNThreadSafeArray Class Reference

&nbsp;&nbsp;**Inherits from** NSMutableArray  
&nbsp;&nbsp;**Declared in** SNThreadSafeArray.h<br />  
SNThreadSafeArray.m  

## Overview

A simple implementation of thread safe mutable array.Generally, access performance is lower than NSMutableArray,
but higher than using @synchronized, NSLock, or pthread_mutex_t.It&rsquo;s also compatible with the custom methods in <code>NSArray(YYAdd)</code>
and <code>NSMutableArray(YYAdd)</code>source code from YYKit

<strong>Warning:</strong> Fast enumerate(for..in) and enumerator is not thread safe,
use enumerate using block instead. When enumerate or sort with block/callback,
do <em>NOT</em> send message to the array inside the block/callback.

