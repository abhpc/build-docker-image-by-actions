# 使用Github Actions生成docker镜像 <!-- omit in toc -->

本教程旨在使用Github Actions创建用户的Docker镜像，省去在本地构建的繁琐。

参考文献：[Github Action + Docker Hub: 容器化自动构建你的应用](https://www.gclhaha.top/building/dockerhub.html)

- [1 Docker Hub端](#1-docker-hub端)
  - [1.1 注册Docker Hub账号](#11-注册docker-hub账号)
  - [1.2 生成Access Token](#12-生成access-token)
- [2 Github端](#2-github端)
  - [2.1 新建构建Docker镜像的仓库](#21-新建构建docker镜像的仓库)
  - [2.2 在仓库设置Docker Hub密钥](#22-在仓库设置docker-hub密钥)
  - [2.3 创建Action](#23-创建action)
  - [2.4 手动运行Action](#24-手动运行action)


# 1 Docker Hub端
## 1.1 注册Docker Hub账号
首先需要有一个Docker Hub的账号，注册和登录地址为：https://hub.docker.com

注意你的注册名就是以后你全部镜像的前缀了，例如你注册名为james，则后续你所有的镜像都是`james/<Image name>:<Version>`。

## 1.2 生成Access Token
登录到Docker Hub，在Docker Hub主界面，点击右上角的用户名，然后选择`Account settings`。 在左侧导航菜单中，依次点开`Settings -> Personal access tokens`，然后找到`Generate New token`，按如下填写信息。

![1754568587434](image/README/1754568587434.png)

在创建完token后会得到token的值，该值仅出现一次，请妥善保管该值，这个token值用于`GitHub Actions`中登录到`Docker Hub`。

# 2 Github端
## 2.1 新建构建Docker镜像的仓库
在Github上创建一个仓库，写好相应的`Dcokerfile`。

## 2.2 在仓库设置Docker Hub密钥
在该仓库的`Settings -> Secrets and variables -> Actions -> Repository secrets`，通过按钮`New repository secret`按钮创建以下两个变量：
```bash
DOCKER_HUB_USERNAME
DOCKER_HUB_ACCESS_TOKEN
```
其中第一个是你`Docker Hub`的用户名，第二个是生成的[Docker Hub Access Token](#12-生成access-token)值。

## 2.3 创建Action

在仓库的`Actions`中找到`New workflow`或者直接在仓库中创建`.github/workflow`目录，然后在该目录下创建如下的`yml`文件，例如：
```yml
name: CUDAGL for Ubuntu 22.04

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Docker meta
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: |
            ${{ secrets.DOCKER_HUB_USERNAME }}/cudagl
          tags: |
            type=raw,value=base-ubuntu-22.04
            type=raw,value=latest

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to DockerHub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_HUB_USERNAME }}
          password: ${{ secrets.DOCKER_HUB_ACCESS_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          file: cudagl/Dockerfile.ubuntu22.04
          context: .
          platforms: |
            linux/amd64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```
将`Workflow`第一行的`name`改成自定义的名称，同时将`Docker meta`字段改成自己的镜像名即可。

## 2.4 手动运行Action
设置好以后，通过`Actions`页面点击创建好的`Workflow名称`，如图选择`Run workflow`，即可构建镜像并自动推送到Docker Hub上去：
![1754569786645](image/README/1754569786645.png)
