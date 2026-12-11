# blivedm

Python获取bilibili直播弹幕的库，使用WebSocket协议，支持web端和B站直播开放平台两种接口

[协议解释](https://open-live.bilibili.com/document/657d8e34-f926-a133-16c0-300c1afc6e6b)

基于本库开发的一个应用：[blivechat](https://github.com/xfgryujk/blivechat)

## 使用说明

1. 安装本包

    ```sh
    uv add git+https://github.com/xfgryujk/blivedm.git --branch master
    ```

3. web端例程在[main.py](./main.py)，B站直播开放平台例程在[open_live_sample.py](./open_live_sample.py)

> [!NOTE]  
> 本包没有发布到PyPI，从PyPI安装会得到错误的版本
