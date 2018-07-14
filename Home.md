Welcome to the winetricks-zh wiki! 

## 2018.7.14
+ Wine: 3.0.2
+ winetricks-zh: 20170614-next - sha256sum: 708f987825d1db5703f461175b8fb599743cd8ff77546fb95a67175a68051dda
+ Wine修改成中文版: 修改Ubuntu系统`LC_ALL`
```sh
1. 查看语言
$ locale
2. 修改语言设置
# 比 sudo update-locale LC_ALL=zh_CN.UTF-8 直接
$ sudo vim /etc/default/locale
3. 需要注销才能生效
```

+ winetricks-zh <=== winetricks <=== [Wine](https://www.winehq.org/)
    + Wine系统库容器：`~/.wine`
    + winetricks/winetricks-zh应用容器：`~/.local/share/wineprefixes`
