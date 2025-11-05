# 无名杀 docker镜像制作

- 原项目地址
  - 官网 http://noname.pub/ (貌似打不开了)
  - GitHub仓库 https://github.com/libnoname/noname
- 我汉化和构建docker镜像的仓库
  - GitHub仓库 https://github.com/Firfr/noname-docker
  - Gitee仓库 https://gitee.com/firfe/noname-docker
  - DockerHub https://hub.docker.com/r/firfe/noname

## 汉化&修改&镜像制作

如果镜像拉取失败，请B站发私信，或提issues，  
华为云上的镜像仓库默认推送的镜像不是公开的，有可能是我忘记设置公开了。

当前制作镜像版本(或截止更新日期)：1.10.17.4.1

首先感谢原作者的开源。  
原项目没有docker镜像，我制作了docker镜像。

修改说明
- 增加修改部分具体见 [修改说明.md](./修改说明.md)
  - 增加了Windows上在**没有证书**的情况下如何使用网页客户端的说明
  - 访问网页客户端路径`/help`查看具体使用方法。

欢迎关注我B站账号 [秦曱凧](https://space.bilibili.com/17547201) (读作 qín yuē zhēng)  

有需要帮忙部署这个项目的朋友,一杯奶茶,即可程远程帮你部署，需要可联系。  
微信号 `E-0_0-`  
闲鱼搜索用户 `明月人间`  
或者邮箱 `firfe163@163.com`  
如果这个项目有帮到你。欢迎start。也厚颜期待您的打赏。

如有其他问题，请提`issues`，或发送B站私信。

## 镜像

从阿里云或华为云镜像仓库拉取镜像，注意填写镜像标签，镜像仓库中没有`latest`标签

### 服务端镜像

- 国内仓库
  - AMD64镜像
    ```bash
    swr.cn-north-4.myhuaweicloud.com/firfe/noname:server-1.10.17.4.1
    ```
  - ARM64镜像
    ```bash
    swr.cn-north-4.myhuaweicloud.com/firfe/noname:server-1.10.17.4.1-arm64
    ```
- DockerHub仓库
  - AMD64镜像
    ```bash
    firfe/noname:server-1.10.17.4.1
    ```
  - ARM64镜像
    ```bash
    firfe/noname:server-1.10.17.4.1-arm64
    ```

### 网页客户端镜像

- 国内仓库
  - AMD64镜像
    ```bash
    swr.cn-north-4.myhuaweicloud.com/firfe/noname:web-1.10.17.4.1
    ```
  - ARM64镜像
    ```bash
    swr.cn-north-4.myhuaweicloud.com/firfe/noname:web-1.10.17.4.1-arm64
    ```
- DockerHub仓库
  - AMD64镜像
    ```bash
    firfe/noname:web-1.10.17.4.1
    ```
  - ARM64镜像
    ```bash
    firfe/noname:web-1.10.17.4.1-arm64
    ```

## 服务端部署

客户端与服务端通讯使用**WebSocket**，要设置内网穿透的注意设置支持，或者直接使用tcp转发，不用http。

### compose 文件部署 方法

```yaml
#version: '3'
name: noname_server
services:
  noname_server:
    container_name: noname_server
    image: swr.cn-north-4.myhuaweicloud.com/firfe/noname:server-1.10.17.4.1
    network_mode: bridge
    restart: always
    logging:
      options:
        max-size: 1m
        max-file: '1'
    ports:
      - 8080:8080
```

## 网页客户端部署

- 网页端需要启用浏览器的serviceWorker功能。
  - 这个功能需要使用https协议访问，且证书要匹配域名，不能过期，自签的证书不行。
  - 或者使用 IP 127.0.0.1 或 localhost 访问。
- 除了部署证书之外的方法
  - 可以将本机的一个端口转发到网页客户端的端口上
  - 使用 http://localhost:端口 访问。来绕过证书问题
  - window中端口转发软件已经打包在镜像中，访问路径 `/help` 查看使用方法。

### compose 文件部署 方法

```yaml
#version: '3'
name: noname_web
services:
  noname_web:
    container_name: noname_web
    image: swr.cn-north-4.myhuaweicloud.com/firfe/noname:web-1.10.17.4.1
    network_mode: bridge
    restart: always
    logging:
      options:
        max-size: 1m
        max-file: '1'
    ports:
      - 5161:5161
    # 添加证书方法
    # 目录中 证书名称 cert.pem 私钥名称 key.pem
    #volumes:
    #  - 证书目录:/ssl
    #environment:
    #  SERVER_HTTP2_TLS: true
    #  SERVER_HTTP2_TLS_CERT: /ssl/cert.pem
    #  SERVER_HTTP2_TLS_KEY: /ssl/key.pem
    
```

## 原项目作者的一些声明

**为众人抱薪者，不可使其冻毙于风雪。**

---

最近有一伙人号称是《无名杀十周年》的开发团队，宣称《无名杀十周年》“全新无名杀，比旧版拥有更多武将，兼容更多扩展”，实际上:

- 《无名杀十周年》（原《无名杀清瑶版》）由无名杀 v1.9.124 修改而来，属于无名杀的一种**Fork**，并非“全新无名杀”；且《无名杀十周年》开发团队**公然违反 GPL-3.0 协议**，详情请看[这里](https://github.com/github/dmca/blob/master/2023/09/2023-09-20-noname.md)、[这里](https://tieba.baidu.com/p/8623890806)以及[这里](https://tieba.baidu.com/p/8624582238)。
- 《无名杀十周年》至今没有更新神典韦等新机制武将，且删除了部分无名杀的原创武将，导致《无名杀十周年》的武将数量远远不及无名杀前几个版本的武将数量；不仅如此，《无名杀十周年》自分裂后的部分武将源码依然来自无名杀和其他开发者开源的代码。
- 《无名杀十周年》兼容扩展的方式是不更新本体数据，从而导致《无名杀十周年》仍然在用 1.9.124 版本的代码，无法兼容使用 1.10 以后功能的扩展；而且《无名杀十周年》开发团队在使用**大量**GPL-3.0 开源的代码后对生成产物进行了**混淆加密**，在**违反开源精神**的同时，也导致扩展稳定性极具下降，更容易出问题。

《无名杀十周年》就是彻头彻尾的骗局，《无名杀十周年》的开发团队更是一群拿无名杀吸血的骗子，虽然号称“不忘初心”，却公然对最有资格论述无名杀创作初心的无名杀创始人进行侮辱谩骂，直接违背其制定的规则和开源精神，恶劣程度远超当初在多个无名杀社群“自立”的水叶之流。

先秦介子推曾言：“窃人之财，犹谓之盗，况贪天之功以为己力乎。”无名杀社区发展至今，正是因为有大量的开源代码进行参考，才能不断推陈出新。试想每个扩展开发者在成为一个扩展开发者之前，谁敢说没有大量参考社区内的源码？每个作品凝聚的都是大家的心血，而不是仅仅归属于个别人。我们相信：开放、共享、多元才是无名杀的初心，绝不是封闭、私藏与趋同。

我们在此呼吁无名杀社区正确认识《无名杀十周年》开发团队的一些行为与做法，并希望《无名杀十周年》开发团队能反省迄今以来的所作所为。**自由开源**是无名杀社区的灵魂，希望各方都能够遵循这一精神。

