#### How to capture overlay in OBS stream?
For windows platform, currently it is only possible to capture overlay by using `Display Capture` to capture entire screen in OBS.

For Linux platform, it may require additional steps. Following solution is provided by srlemke from [this post](https://github.com/s-victor/TinyPedal/issues/25#issuecomment-1559275260):
```At this point in time, use window border mutter or xfwm4 (you need to install it), it as simple as, run in terminal:
mutter --replace
or
xfwm4 --replace

Edit your tinypedal git checkout:
vim Tinypedal/tinypedal/base.py

And comment or set to False this line:
self.setWindowFlag(Qt.X11BypassWindowManagerHint, True)```