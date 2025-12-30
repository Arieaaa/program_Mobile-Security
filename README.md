# 第五章：物联⽹固件静态分析

## 实验环境与工具
- **宿主机**：VirtualBox + Kali Linux  
- **靶机**：IoTGoat 虚拟机（OpenWrt 18.06.2，x86）  
- **网络拓扑**：两台 VM 均加入同一 VirtualBox NAT 网络  
- **主要工具**：  
  - `binwalk`：固件解包  
  - `john`：密码爆破  
  - `firmwalker`：固件目录和敏感文件扫描  
  - `grep`/`find`：关键字定位  
  - Mirai 密码字典（`mirai-botnet-password.txt`）

## 实验内容与步骤

### IoTGoat 安装及配置
1. 下载 `IoTGoat.vdi` 文件,将其导入至virtualbox中创建新的虚拟机
    ![alt text](img/创建iotgoat虚拟机.png)
2. 将新创建的iotgoat虚拟机配置为NAT网络
    ![alt text](img/iotgoat虚拟机设置.png)
3. 启动虚拟机，等待系统启动完成
    ![alt text](img/成功启动iotgoat虚拟机.png)
    ![alt text](img/iotgoat虚拟机ip.png)
4. 得到虚拟机IP后在另外一台NAT网络的kali的虚拟机中可以访问web页面：
    ![alt text](img/loTGoat的web界面.png)

### 实验一：分析 Weak Guessable or Hardcoded Passwords

#### 查看敏感文件 `/etc/passwd` 和 `/etc/shadow`
1. 使用binwalk解压固件
    ```bash
    binwalk -Me IoTGoat-x86.img
    ``` 
    ![alt text](img/使用binwalk解压固件.png)
2. 查看解包后文件系统中的 `/etc/passwd` 与 `/etc/shadow`：  
   ```bash
   cat _IoTGoat-x86.img-0.extracted/squashfs-root/etc/passwd
   cat _IoTGoat-x86.img-0.extracted/squashfs-root/etc/shadow
    ```
    ![alt text](img/查看敏感密码文件passwd.png)
    ![alt text](img/查看敏感密码文件shadow.png)

#### 破解 iotgoatuser 密码
1. 下载著名的恶意僵⼫⽹络 [Mirai Botnet](https://github.com/danielmiessler/SecLists/blob/master/Passwords/Malware/mirai-botnet.txt) 使⽤的密码本
    ![alt text](img/下载密码本.png)
2. 处理密码本，只保留密码部分
   ```bash
   awk '{print $2}' mirai-botnet.txt > mirai-botnet-password.txt
   ```
   
4. 使用 `john` 针对 `iotgoatuser` 进行爆破,破解完成后查看用户名密码：
   ```bash
   john _IoTGoat-x86.img-0.extracted/squashfs-root/etc/shadow --format=md5cryp --wordlist=mirai-botnet-password.txt
   john --show _IoTGoat-x86.img-0.extracted/squashfs-root/etc/shadow
   ```
    ![alt text](img/处理密码本并使用john破解密码.png)
    ![alt text](img/查看已破解的用户名密码.png)

### 实验二：Insecure Ecosystem Interfaces
1. 使⽤ firmwalker 分析 `IoTGoat` 固件
    ![alt text](img/使用firmwalker分析固件.png)
2. 查看分析结果，其中包含`admin`关键词的⽂件中，有⼀个⽂件是`usr/lib/lua/luci/controller/iotgoat/iotgoat.lua`，其中包含`cmdinject`
   ```bash
   cat ../_IoTGoat-x86.img.extracted/squashfs-root/usr/lib/lua/luci/controller/iotgoat/iotgoat.lua
   ```
   ![alt text](img/查看firmwalker固件分析结果.png)
3. 尝试定位cmd⽂件
    ```bash
    find . -iname cmd*
    cat ./usr/lib/lua/luci/view/iotgoat/cmd.htm
    ```
    ![alt text](img/定位cmd文件.png)
    ![alt text](img/查看htm文件发现后门.png)

### 实验三：Lack of Secure Update Mechanism
1. 在固件根目录查看使用的`OpenWrt`的版本信息：
   ```bash
   cat squashfs-root/etc/openwrt_release
   ```
   ![alt text](img/查看IoTGoat所用的openwrt的版本信息.png)
2. 在[CVE漏洞网站](https://www.cve.org/)的搜索引擎检索 “OpenWrt 18.06.2 CVE” 关键字，整理已公开的高危漏洞列表：
   * CVE-2019-19945（Heap Overflow）
   ![alt text](img/较为严重的漏洞1.png)
   * CVE-2020-7248（Buffer Overflow）
   ![alt text](img/较为严重的漏洞2.png)

## 遇到的问题和解决方案
1. 下载的IotGoat虚拟机在导入之后无法正常启动，出现报错：
    **解决方案**：在导入第一步时，一定要确认虚拟机的类型和版本，这里选择Linux，版本为Arch Linux（32-bit），如果选择错误会导致无法启动。
2. 无法从另一台设置NAT网络的虚拟机上访问IotGoat虚拟机的web界面：
    **解决方案**：Virtualbox的NAT地址转换和NAT网络会相互冲突，关闭NAT地址转换，只保留NAT网络即可解决问题
