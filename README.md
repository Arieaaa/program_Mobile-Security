# 无线接入网入侵与防御

---

## 实验目标
- Deauthentication 攻击
- 隐藏 SSID 发现

---

## 实验环境
- 操作系统: Kali Linux
- 虚拟机软件: VirtualBox7.1.6

---

## 实验内容

### 实验一：基于 `aireplay-ng` 的 Deauthentication 攻击

1. 配置指定的无线网卡`wlan0`进入监听模式并以channel  hopping模式抓包，获取目标wifi的BSSID和信道
    ```
    sudo airmon-ng start wlan0
    sudo airodump-ng wlan0mon
    ```
    ![alt text](img/以ch模式抓包获取目标wifibssid和信道.png)
2. 设置⽆线⽹卡监听的信道与⽬标 WiFi ⼀致
    ![alt text](img/设置无线网卡监听的信道和目标wifi一致.png)
3. 使⽤ `aireplay-ng`完成 Deauthentication 攻击。
    ```
    aireplay-ng --deauth 0 -a [ROUTER_BSSID] -c [TARGET_MAC_ADDRESS] wlan0mon
    ```
    ![alt text](img/完成攻击.png)
4. 捕获并分析攻击流量:
    - 启动另一终端，使⽤ `airodump-ng` 指定信道开启抓包，并存储捕获到的流量包。运行：
        ```
        sudo airodump-ng wlan0mon --channel 11 -w saved --beacons
        ```
    - 开启抓包后，在原终端再次执行 Deauthentication 攻击命令，成功捕获攻击流量包后，对攻击流量包进行过滤后分析：
    ![alt text](img/过滤出Deauthentication攻击数据包.png)

### 思考题一
1. 在分析数据包的过程中，如何快速过滤出所有的 Deauthentication 数据包？请给出对应的 Wireshark 过滤语法及截图。
    - 过滤语法：`wlan.fc.type ==0 && wlan.fc.subtype == 12`
    - 截图：
    ![alt text](img/过滤出Deauthentication攻击数据包.png)
2. 请分析你捕获到的数据包，找出其中 ROUTER_BSSID 和
TARGET_MAC_ADDRESS 均为你自己设备的数据包。请给出对应的 Wireshark 过滤语法及截图
    - 过滤语法：
        ```
        wlan.bssid == [自己设备的mac地址]   #匹配 所有 BSSID 为指定值的帧
        wlan.sa == [自己设备的mac地址]  #匹配所有 Source Address（源地址）为该 MAC 的帧
        ```
    - 截图：（只顾着发广播攻击包了。。。）
3.  请分析你捕获到的数据包，Deauthentication 数据包是何种 802.11 类型的帧，例如是管理帧、控制帧还是数据帧，通过报文中的哪个字段可以判断其类型？
    - 是**管理帧**，通过分析数据包中的`Frame Control`字段可以看出：
    ![alt text](img/Deauthentication数据包的帧类型.png)

### 实验二：发现隐藏SSID
1. 配置指定的无线网卡`wlan0`进入监听模式并以channel  hopping模式抓包，发现隐藏SSID的BSSID和信道
    ```
    sudo airmon-ng start wlan0
    sudo airodump-ng wlan0mon
    ```
    ![alt text](img/发现隐藏ssid的bssid和信道.png)
2. ⽤ `airodump-ng` 指定信道开启抓包，并存储捕获到的流量包。查看隐藏SSID 当前 ESSID 名称
    ![alt text](img/对隐藏ssid的信道进行抓包.png)
3. 将⽆线⽹卡监听的信道与隐藏的SSID所处的信道⼀致后，⽤ `aireplay-ng`向指定 AP 发送 1 个解除认证⼴播包
    ```
    sudo airmon-ng start wlan0mon 12
    sudo aireplay-ng --deauth 1 -a 62:81:48:B1:EC:BF wlan0mon --ignore-negative-one
    ```
4. 观察发送解除认证⼴播包后， `airodump-ng` 的输出信息变化，可以看到原先BSSID `62:81:48:B1:EC:BF` 对应 AP 在 `airodump-ng` 的控制台中 ESSID 字段变化为`HUAWEI-Mobile2`:
    ![alt text](img/隐藏的ssid显示出来.png)

### 思考题二
1. 分析捕获到的数据包，查找目标隐藏 SSID `62:81:48:B1:EC:BF` 发出的所有 Beacon 报文，并查看报文中 SSID 字段设置。请给出应的 Wireshark过滤语法及截图。
    - 过滤语法：`wlan.fc.type_subtype == 0x08 && wlan.sa == 62:81:48:B1:EC:BF`
    - 截图：
    ![alt text](img/从数据包分析隐藏ssid的bssid.png)
    通过查看ssid字段可以发现此时的ssid为`<missing>`
2. 分析捕获到的数据包，查找哪些报文中包含了隐藏 SSID `62:81:48:B1:EC:BF` 的 ESSID 名称？请给出任意一条报文的编号、报文的 802.11 协议帧类型。请给出对应的 Wireshark 过滤语法及截图
    - 由于已经通过发送解除认证⼴播包，知晓了隐藏SSID的真实ESSID名称为"HUAWEI-Mobile2",所以可以直接过滤出SSID符合要求的包，有`Probe Response`和`Probe Request`等种类的包：
        ```
        # 过滤出ssid为HUAWEI-Mobile2的包
        wlan.ssid == 48:55:41:57:45:49:2d:4d:6f:62:69:6c:65:32
        ```
        ![alt text](img/包含隐藏ssid名称的报文.png)
    - 任选一条报文发现其为 `802.11` 协议数据帧为 `Probe Response` 的管理帧报文,编号为57
    ![alt text](img/任选一条报文.png)

---

## 遇到的问题及解决方案
以channel hopping 模式抓包时，无法正常抓包，抓包界面始终空白：重新插拔无线网卡后重新进入监听模式即可解决问题。
