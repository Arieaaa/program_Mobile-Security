# 无线接入网监听实验

---

## 实验目标
1. 详细记录实验所使用的无线网卡基本信息；
    - 无线网卡正反面高清照片；
    - 该网卡的硬件和软件特性支持情况；
2. 使用 asciinema 记录一次典型的 airodump-ng 无线嗅探操作过程（限时 1分钟之内），在 markdown 实验报告中附上 private 分享链接；
    - 开启监听模式；
    - channel hopping 模式抓包持续 10 秒左右；
    - 指定 channel 抓包持续 10 秒左右，并记录抓包结果到文件供后续分析；
3. 使用 Wireshark 的 802.11 PSK 解密功能解密分析一个包含「浏览器访问HTTP 明文通信网站的完整过程」的抓包结果文件；
    - SampleCaptures/wpa-Induction.pcap
        - SSID “Coherer”
        - password “Induction”

---

## 实验环境
- 操作系统: Kali Linux
- 虚拟机软件: VirtualBox7.1.6
- 802.11无线网卡
- Wireshark
- asciinema

---

## 实验步骤

### 1. 详细记录实验所使用的无线网卡基本信息
- 无线网卡正反面高清照片
    ![alt text](img/无线网卡正面图片.png)
    ![alt text](img/无线网卡背面图片.png)
- 无线网卡的硬件和软件特性支持情况
    ![alt text](img/无线网卡基本信息.png)
    ![alt text](img/无线网卡硬软件支持.png)

### 2. 使用 asciinema 记录一次典型的 airodump-ng 无线嗅探操作过程（限时 1分钟之内）
- 先附上我的asciinema链接：[![一次典型的 airodump-ng 无线嗅探操作过程](https://asciinema.org/a/QvBpjVSuPv4k0GIadMIpJ4rzm.svg)](https://asciinema.org/a/QvBpjVSuPv4k0GIadMIpJ4rzm)
- 接下来进行抓包操作：
    1. 开启监听模式：
    `airmon-ng start wlan0mon`
    ![alt text](img/配置网卡为监听模式.png)
    如果想要退出监听模式，可以使用`airmon-ng stop wlan0mon`命令。
    ![alt text](img/配置网卡退出监听.png)
- 以 channel hopping 模式抓包持续10秒左右：
    `sudo airodump-ng wlanmon`
    ![alt text](<img/以channel hopping模式抓包.png>)
- 指定 channel 抓包持续10秒左右，并记录抓包结果到文件供后续分析：
    `airodump-ng wlan0mon --channel 11 -w saved --beacons --wps`
    ![alt text](img/指定工作channel进行抓包.png)

### 3. 使用 Wireshark 的 802.11 PSK 解密功能解密分析一个包含「浏览器访问HTTP 明文通信网站的完整过程」的抓包结果文件
- 先来分析之前指定channel抓包保存下的`saved-01.cap`文件：
    - 首先配置解密密钥：
    1. 进入 Edit -> Preferences -> Protocol -> IEEE 802.11
    2. 添加 WPA-PSK 密钥（SSID: 12345678, password: HUAWEI-Mobile）
    3. 勾选 Enable decryption。
    ![alt text](img/配置wireshark解密.png)
    - 可以看到除了`eapol`握手包外，几乎全部都是`802.11`的数据包和少量的`arp`和`IPV6`协议的数据包
    ![alt text](img/save-01抓包分析.png)
- 接下来使用实验PDF提供的数据包来进行分析： 
    - 添加 WPA-PSK 密钥（`SSID: Coherer, password: Induction`）
    ![alt text](img/配置wireshark解密2.png)
    - 分析数据包，发现多了好多非802.11的数据包
    ![alt text](img/分析pdf数据包.png)
    - 通过筛选出http协议的流量包，可以通过追踪http流来获取明文通信的网站信息和返回内容
    ![alt text](img/wpa-inducton的http流.png)

### 思考题：
**通过分析抓包保存的 pcap 文件：**
1. 查看统计当前信号覆盖范围内⼀共有多少独⽴的SSID？其中是否包括隐藏SSID？
    - 可以通过添加SSID列来查看SSID
    ![alt text](img/查看ssid.png)
    - 疑似发现隐藏ssid
    ![alt text](img/疑似隐藏ssid.png)
2. SSID包含在哪些类型的802.11帧？
包含在以下类型的帧中：
    - Beacon
    - Probe Request
    - Probe Response frame
    - Authencition Request frame
    - Authencition Responce frame
3. 扩展：如何分析出⼀个指定⼿机在抓包时间窗内在⼿机端的⽆线⽹络列表可以看到哪些SSID？这台⼿机尝试连接了哪SSID？最终加⼊了哪些SSID？    
    - 通过`wlan.fc.type.subtype == 0x0005`过滤`Probe Response frame`可以看到有哪些网络回应了手机，进而得到手机列表中会存在哪些ssid
    ![alt text](img/过滤proberesponse帧.png)
    - 通过`wlan.fc.type_subtype == 0x000b`过滤`Authencition frame`可以看到手机尝试连接了哪些ssid
    ![alt text](img/查看尝试连接了哪些ssid.png)
    - 通过`wlan.fc.type_subtype == 0x0000`过滤`Association Request frame`可以看到手机最终连接了哪些ssid
    ![alt text](img/最终连接ssid.png)

--- 

## 遇到的问题和解决方案
- 虚拟机始终识别不出无线网卡的基本信息，也无法进入监听模式：更换了新的无线网卡后，问题解决。