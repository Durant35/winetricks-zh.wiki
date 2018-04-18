+ 直接双击安装到`.wine`下
+ 编辑框无法获取光标
```sh
winetricks-zh riched20
```
+ 汉字输入框框
```sh
winetricks-zh cjkfonts
```
　　上面这种方式安装字体会出现乱码，建议通过`winetricks cjkfonts`（这一步也能够修复乱码问题）
+ 无法发送表情
```sh
winetricks-zh ole32
```
+ 使用`winetricks-zh`将上述三个DLL安装到`.wine`系统盘后，能够发送表情、汉字、文件
    + 还是不能发送图片/粘贴也只能粘贴非汉字

### 08.16
+ 目前环境
    + 微信2.5.0.67
    + wine-2.14
    + winetricks 20170614-next
    + winetricks-zh 20170614-next
    + 容器：Windows 10
    + 通过winetricks在`.wine`缺省容器中先后安装了：riched20、ole32、cjkfonts
+ 可以发送本地截图，微信自带的截图软件的截图还是不行(更新微信版本后可以)
+ 右上角状态栏新消息晃动正常，提示音正常
+ 网页内容必须粘贴到输入栏或者本地编辑器才能正常粘贴到编辑框
+ 从网页复制的图片不能正常粘贴