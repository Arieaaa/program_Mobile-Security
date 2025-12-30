# 第四章：物联⽹固件安全基础

---

## 实验目的

- [x] 了解固件的基本概念和分类
- [x] 掌握固件分析方法，包括静态分析、文件系统解析、firmwalker分析
- [x] 学习使用 FAT 完成系统态固件仿真

---

## 实验环境
- 操作系统: Kali Linux
- 虚拟机软件: VirtualBox7.1.6

---
## 实验一：以一个固件入手开启固件分析之旅
首先将实验所需固件`DIR822A1_FW103WWb03.bin`下载下来：
![alt text](img/下载固件.png)

### 步骤一：尝试使用一些基础工具分析以上固件
1. 安装工具：
    ```bash
    sudo apt install binwalk
    ```
2. 安装完`binwalk`之后运行一些基本分析指令：
    ```bash
    file DIR822A1_FW103WWb03.bin
    strings DIR822A1_FW103WWb03.bin
    strings -n16 DIR822A1_FW103WWb03.bin
    strings -tx DIR822A1_FW103WWb03.bin
    hexdump -C -n 512 DIR822A1_FW103WWb03.bin > hexdump.out
    ```
3. 分析指令的运行截图：
    ![alt text](img/查看固件文件字符串1.png)<br>
    ![alt text](img/查看固件文件字符串2.png)<br>
    ![alt text](img/查看固件文件字符串并打印offsets.png)<br>
    ![alt text](img/binwalk分析固件.png)<br>
    ![alt text](img/hexdump分析固件文件.png)<br>
    ![alt text](img/hexdump分析固件文件头.png)<br>
    ![alt text](img/fdisk分析固件文件.png)<br>

### 步骤二：尝试进行固件提取
```bash
binwalk -Me DIR822A1_FW103WWb03.bin
cd _DIR822A1_FW103WWb03.bin.extracted/squashfs-root/
tree > tree.txt
```
![alt text](img/binwalk固件提取.png)
![alt text](img/tree_txt文件内容.png)

### 步骤三： 使用 firmwalker 分析固件文件系统
1. 克隆firmwalker仓库，并进行分析
    ```bash
    git clone https://github.com/craigz28/firmwalker.git
    cd firmwalker
    ./firmwalker.sh ../_DIR822A1_FW103WWb03.bin.extracted/squashfs-root/
    cat firmwalker.txt
    ```
    ![alt text](img/克隆firmwalker仓库.png)<br>
    ![alt text](img/运行firmsh分析固件.png)<br>

#### 思考题：
**问： firmwalker 输出中，有哪些敏感文件类型？请列举每类三个文件名**
1. shell敏感文件：<br>
    ![alt text](img/shell敏感文件.png)
2. 配置敏感文件：<br>
    ![alt text](img/配置敏感文件.png)
3. 私钥敏感文件：<br>
    ![alt text](img/私钥敏感文件.png)

**问： firmwalker.sh 如何实现？请分析两种敏感文件类型的源码**
* firmwalker 通过 grep 命令搜索具有特定关键词的文件，比如 "password", "passwd", "dropbear" 等，并将结果输出到 firmwalker.txt
* 例如：
    ```bash
    echo "\n# Searching for passwd files" >> $report
    grep -i -r 'root:[x*]:' $1 >> $report
    ```
    用于搜索 passwd 文件中是否有 root 用户

    ```bash
    echo "\n# Searching for SSL keys" >> $report
    find $1 -name '*.pem' -o -name '*.crt' -o -name '*.key' >> $report
    ```
    用于搜索 SSL 证书

---

## 实验二：固件系统仿真 FAT

### 步骤一：构建 Dockerfile
```Dockerfile
FROM fitzbc/fat_ubuntu1604:v6
ARG FIRMWARE_PATH
ENV REMOTE_IP=${REMOTE_IP}
ENV REMOTE_PORT=${REMOTE_PORT}
ENV FIRMWARE_PATH=${FIRMWARE_PATH}
ADD ${FIRMWARE_PATH} /firmware-analysis-toolkit/firmware.bin
ADD run.sh /firmware-analysis-toolkit/run.sh
WORKDIR /firmware-analysis-toolkit/
RUN apt install -y tmux net-tools ssh
RUN ssh-keygen -b 2048 -f /root/.ssh/id_rsa -t rsa -q -N "" && \
    cp /root/.ssh/id_rsa.pub /root/.ssh/authorized_keys
RUN chmod +x run.sh && sed -i 's/input/print/' ./fat.py
RUN mkdir /pcap
EXPOSE 80
ENTRYPOINT ./run.sh
```
![alt text](img/创建dockerfile.png)

### 步骤二： 创建 run.sh 脚本
```bash
#!/bin/sh
service ssh start
cd /firmware-analysis-toolkit/
local_ip=`ifconfig eth0 | grep "inet addr:" | awk '{print $2}' | cut -c 6-`
local_port=80

if [ -z "$REMOTE_IP" ]; then
    remote_ip='192.168.0.1'
else
    remote_ip=${REMOTE_IP}
fi

if [ -z "$REMOTE_PORT" ]; then
    remote_port=80
else
    remote_port=${REMOTE_PORT}
fi

tmux new -s "local" -d "for i in {1..10} ;do ssh -L ${local_ip}:${local_port}:${remote_ip}:${remote_port} root@${local_ip} -o ConnectTimeout=10 -o StrictHostKeyChecking=no; echo $i; echo 'restart'; sleep 10s ;done"
```
![alt text](img/创建run_sh.png)
这里需要注意的是还需要在最后一行添加：
```bash
./fat.py firmware.bin
```
确保仿真程序正常启动

### 步骤三：构建镜像并启动容器
1. 构建基础镜像
```bash
sudo docker build --tag dir822 --build-arg FIRMWARE_PATH=./firmware .
sudo docker run -it -d --privileged -P dir822
```
![alt text](img/docker_build.png)
![alt text](img/启动容器.png)
2. 查看容器开放端口，并在浏览器访问映射端口验证结果
```bash
sudo docker ps
```
![alt text](img/查看容器开放端口.png)
![alt text](img/浏览器中访问.png)

---

## 实验遇到的问题与解决
运行了几次`docker run`容器都没有启动起来，最后发现run.sh脚本中缺少了`./fat.py firmware.bin`这一行，添加了之后重新构建镜像后，成功启动了容器。