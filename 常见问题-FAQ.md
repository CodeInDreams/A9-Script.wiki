本页面欢迎补充和提问

***

1. 脚本运行了没反应
    > 检查管理员权限，如果模拟器是管理员身份运行，那么脚本也必须以管理员身份运行。
2. 点击位置不对，差一点点
    > 检查是否是默认布局，分辨率是否是2:1，确认当前不是全屏或最大化
3. 蓝叠4设置里，分辨率改不了2:1
    > 直接注册表HKEY_LOCAL_MACHINE\SOFTWARE\BlueStacks\Guests\Android\FrameBuffer\0下的GuestHeight、GuestWidth的值

