Welcome to the winetricks-zh wiki! 

## 2018.7.14
+ 安装最新版Wine：https://wiki.winehq.org/Ubuntu
+ 创建`~/.wine`Wine容器
+ 安装`winetrick-zh`，并解压[依赖包]()到`~/.cache/winetricks/`
    + winetricks-zh <=== winetricks <=== [Wine](https://www.winehq.org/)
        + Wine系统库容器：`~/.wine`
        + winetricks/winetricks-zh应用容器：`~/.local/share/wineprefixes`
+ 汉化Wine: 修改Ubuntu系统`LC_ALL`
    ```sh
    1. 查看语言
    $ locale
    2. 修改语言设置
    # 比 sudo update-locale LC_ALL=zh_CN.UTF-8 直接
    $ sudo vim /etc/default/locale
    3. 需要注销才能生效
    ```
+ 安装Wiki支持的App