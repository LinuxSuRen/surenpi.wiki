每一位研发人员都有自己开发习惯，选择不同的 IDE（Eclipse、VSCode、Goland、IDEA、Vim 等）、不同的 shell（bash、zsh 等）、不同的操作系统（Windows、Linux、MacOS 等）。甚至，有的同学会把自己的键盘、鼠标设置成非标准的配置。
这里，我并不想要探讨哪种方式是最好的。仅仅列出来一些方法，供大家交流，也欢迎你把自己的玩法出来。

KubeSphere 是基于 Kubernetes 的规范标准来开发的，主要使用的语言是 Go。我使用的开发工具是 Goland，并有官方授权的开源 License。正题之前，先多说两句：既然都已经在参与（或想参与）开源了，那就不要再去用搜索引擎去找所谓的破解码了。大家可以根据自己参与开源项目的贡献记录，[申请开源免费的 License](https://www.jetbrains.com/?from=jenkins-cli)。

# 传统
大家都是做技术的，克隆、修改代码这个过程不是本文的主题，忽略。

下面是自测步骤：

* 构建，并推送 Docker 镜像：`make docker-build`
* 更新你想要测试的组件的镜像
  * 你可以通过 KubeSphere 的界面来更新
  * 你也可以通过 kubectl 命令行来更新，大致的方法如：`kubect set image deploy ks-apiserver ks-apiserver=xxx/your-image-path`

# 私有 registry
很多情况下，我们从 [docker.hub](http://hub.docker.com/) 上推送、拉取镜像都会比较忙。更加重要的是，你每次更新镜像都需要推送到 docker.hub 上，服务器再从 docker.hub 上拉取镜像；也就是需要两次的镜像传输过程。

但是，你完全可以在你的服务器上部署一个私有的 registry，这只需要一次传输。大致的步骤如下：

* 部署私有 registry
  * 大部分情况下，我们不太需要考虑存储的问题，执行命令：`ks registry` 可以快速地部署一个对外暴露端口 `32678` 的 registry
* 配置 docker daemon 使得忽略私有地址的 HTTPS
  * 编辑配置文件 `/etc/docker/daemon.json` 添加对应的条目

在你的本地环境中添加指向私有 registry 地址的环境变量：

```
# 私有地址对应的内网地址，避免在拉取镜像时再次经过互联网
export KS_PRIVATE_LOCAL=192.168.0.2
# 私有地址的公网地址，用于推送镜像
export KS_REPO=103.61.37.132:32678
# 命令行 ks 会用到
export REPO=$KS_REPO/kubespheredev
```

下面是自测步骤：

* 构建，并推送 Docker 镜像：`make docker-build`
* 更新你想要测试的组件的镜像
  * 执行命令（指定要更新的组件、版本）：`ks com watch --watch-deploy apiserver --watch-tag fix-pipe-list --registry private`
  * 命令 `ks com watch` 会自动检测指定的 tag 是否有变化，如果有的话，就自动更新对应的组件

# k3s
TODO

# Nightly
为了使得社区用户可以快速地体验到 KubeSphere 最新的 feature 以及 bugfix，我们给出了 Nightly-build 版本。所谓 Nightly 版本，也就是每天晚上会构建出来一个以日期命名的版本。那么，怎么才能快速地体验 Nightly 版本呢？

## 安装
我们可以通过 [kubekey](https://github.com/kubesphere/kubekey/) 快速地安装 Kubernetes 和 KubeSphere，命令如下（社区官方发布频率不是很快，部分新功能需要自行构建，或者，也可以[从我个人账号下载](https://github.com/LinuxSuRen/kubekey/releases)）：

`kk create cluster --with-kubesphere nightly-20210401`

值得注意的是，上面的命令行参数执行自动补全功能（具体说明请查看 `kk completion -h`）。因此，你需要特意的记住有哪些参数，如下所示：

```
[root@i-credeh69 ~]# kk create cluster --with-kube[tab][tab]
--with-kubernetes   --with-kubernetes=  --with-kubesphere
[root@i-credeh69 ~]# kk create cluster --with-kubesphere[tab][tab]
nightly-20210401  v2.1.1            v3.0.0
```

## 更新
[一条命令](https://github.com/LinuxSuRen/ks)就可以快速地把你的环境更新到 Nightly 版本：`ks com reset -a --nightly latest`

[ks](https://github.com/LinuxSuRen/ks) 可以做的事情，不止这些，欢迎👏自行探索、一起维护、改进！！！
