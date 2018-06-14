from tkinter import *

from tkinter.ttk import *

这样导入，ttk会覆盖tk中的同名类，比如Label，Button等，相比tk的控件会更加美观
但是会引入一个问题：
是一个Label当使用bg这个选项时会出现以下错误
`unknown option "-bg"`
解决办法
* 显示调用tk.Label类
*