#### How to capture overlay in OBS stream?
For windows platform, currently it is only possible to capture overlay by using `Display Capture` to capture entire screen in OBS.

For Linux platform, it may require additional steps. Following solution is provided by srlemke from [this post](https://github.com/s-victor/TinyPedal/issues/25#issuecomment-1559275260):

Install window manager `mutter` or `xfwm4`, then run in terminal:  
`mutter --replace`  
or  
`xfwm4 --replace`  

Find `compatibility` section in preset JSON file, then set `enable_bypass_window_manager` value to `true`.

#### How to display overlay in VR?
TinyPedal does not natively support displaying overlay in VR.

However there are some VR programs capable of projecting application windows into VR. One of the known program is `CrewChief`.