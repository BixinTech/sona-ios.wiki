# SNThreadSafeSet Class Reference

&nbsp;&nbsp;**Inherits from** NSMutableSet  
&nbsp;&nbsp;**Declared in** SNThreadSafeSet.h<br />  
SNThreadSafeSet.m  

## Overview

A simple implementation of thread safe mutable set.referenced source code: YYKit

<strong>Warning:</strong> Fast enumerate(for&hellip;in) and enumerator is not thread safe,
use enumerate using block instead. When enumerate or sort with block/callback,
do <em>NOT</em> send message to the dictionary inside the block/callback.

