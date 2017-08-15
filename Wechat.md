+ 直接双击安装到`.wine`下
+ 编辑框无法获取光标
```sh
winetricks-zh riched20
```
+ 汉字输入框框
```sh
winetricks-zh cjkfonts
```
    + 上面这种方式安装字体会出现乱码，建议通过`winetricks cjkfonts`（这一步也能够修复乱码问题）
+ 无法发送表情
```sh
winetricks-zh ole32
```
+ 使用`winetricks-zh`将上述三个DLL安装到`.wine`系统盘后，能够发送表情、汉子、文件
    + 还是不能发送图片/粘贴也只能粘贴非汉字