### 2019.11.29
+ 按照[0x00_.wine](https://github.com/Durant35/winetricks-zh/wiki/0x00_.wine)快速安装wine、汉化
+ **winecfg**安装装载器，并完成Win10/133dpi配置
+ 拷贝`~/.cache/winetricks`以及**WeChat_C1018.exe**至新系统并解压`~/.cache/winetricks`
+ 快速安装**winetricks-zh**
+ 使用**winetricks-zh**安装安装**riched20**、**ole32**DLL，安装**cjkfonts**、**wenquanyi**字体
+ 双击**WeChat_C1018.exe**直接安装即可

### 2018.07.14
+ 下载Wechat双击安装，安装在`~/.wine`缺省容器中
+ 通过**winetricks-zh**在`~/.wine`缺省容器中先后安装：riched20、ole32依次解决编辑框无法获取光标、无法发送表情等问题
+ 有很好的用户体验，除了_微信内部url展开异常退出_外
![image](https://user-images.githubusercontent.com/6770853/42722811-53cca91c-8785-11e8-99f4-1d623b44f9b6.png)

### 2018.07.13
+ Wine中文字体变成框框问题
    + 将 [字体](https://github.com/Durant35/LatexThesis4SYSU/wiki/Ubuntu16.04)直接复制到`~/.wine/drive_c/windows/Fonts`
    + 采用`winetricks-zh`在`~/.wine`容器中安装cjkfonts、文泉驿字体

### 2018.04.18
+ 按照之前的记录能够完美安装
    + 删掉`~/.wine`系统容器，重新创建：[~/.wine](https://github.com/Durant35/winetricks-zh/wiki/0x00_.wine)
    + 配置系统大小、分辨率等：**133dpi**最佳
    + 采用`winetricks-zh`在`~/.wine`容器中安装riched20、ole32、cjkfonts等DLL，其中cjkfonts下载安装速度感人，riched20、ole32则太慢，通过从[这里](https://pan.baidu.com/s/1Bipno4h_4xpnqR6rIDDUVw)下载的`win2ksp4`+`winxpsp3`解压到安装缓存`~/.cache/winetricks`中快速完成

### 2017.08.16
+ 目前环境
    + 微信2.5.0.67
    + wine-2.14
    + winetricks 20170614-next
    + winetricks-zh 20170614-next
    + 容器：Windows 10
    + 通过winetricks-zh在`.wine`缺省容器中先后安装了：riched20、ole32、cjkfonts
+ 可以发送本地截图，微信自带的截图软件的截图还是不行(更新微信版本后可以)
+ 右上角状态栏新消息晃动正常，提示音正常
+ 网页内容必须粘贴到输入栏或者本地编辑器才能正常粘贴到编辑框
+ 从网页复制的图片不能正常粘贴

### 2017.08.01
+ 直接双击安装到`.wine`下
+ 编辑框无法获取光标 `riched20`
+ 汉字输入框框 `cjkfonts`
+ 无法发送表情 `ole32`
+ 使用`winetricks-zh`将上述三个DLL安装到`.wine`系统盘后，能够发送表情、汉字、文件
    + 还是不能发送图片/粘贴也只能粘贴非汉字