Welcome to the winetricks-zh wiki! 

## 2018.7.14
+ 安装最新版Wine：https://wiki.winehq.org/Ubuntu
+ 创建`~/.wine`Wine容器，将字体（[链接：https://pan.baidu.com/s/1SDFUVaoKAnC8qzCNbg3Ipg 密码：3q26](https://pan.baidu.com/s/1SDFUVaoKAnC8qzCNbg3Ipg)） 直接复制到`~/.wine/drive_c/windows/Fonts`，如需更多请[参考](https://github.com/Durant35/LatexThesis4SYSU/wiki/Ubuntu16.04)
+ 安装当前版本`winetrick-zh`，并解压[依赖包（链接：https://pan.baidu.com/s/1VUgWnqw-hsq2kcZVnmJU3w 密码：nim2）](https://pan.baidu.com/s/1VUgWnqw-hsq2kcZVnmJU3w)到`~/.cache/winetricks/`
    + [安装指南](https://github.com/Durant35/winetricks-zh#%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)
    + winetricks-zh <=== winetricks <=== [Wine](https://www.winehq.org/)
        + Wine系统库容器：`~/.wine`
        + winetricks/winetricks-zh应用容器：`~/.local/share/wineprefixes`
+ 汉化Wine: 修改Ubuntu系统`LC_ALL`（不更换字体，只更新LC_ALL即可汉化）
    ```sh
    1. 查看语言
    $ locale
    2. 修改语言设置
    # 比 sudo update-locale LC_ALL=zh_CN.UTF-8 直接
    $ sudo vim /etc/default/locale
    3. 需要注销才能生效
    ```
+ 安装Wiki支持的App
    - [x] Wechat
    - [x] Foxit Reader
    - [x] Fast Stone Capture
    - [x] Source Insight 3
    - [ ] 百度云盘