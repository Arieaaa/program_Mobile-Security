# 第五章 物联网固件静态分析

## 实验目的
- 掌握基于CVE报告定位固件中受影响组件的方法  
- 学会使用 `binwalk` 提取固件并定位可执行文件  
- 熟练利用 Ghidra 反编译与字符串交叉引用功能，定位缓冲区溢出漏洞  

## 实验环境
**操作系统**：Kali Linux 2023.1  
**虚拟机**：VirtualBox 7.1.6  
**固件提取工具**：binwalk 2.5  
**逆向分析工具**：Ghidra 10.2  

## 实验步骤

### 问题⼀：如何定位该漏洞在固件中影响到的组件？

#### 步骤⼀：查找并收集漏洞信息
1. 查看 CVE 漏洞描述信息：
    ![alt text](img/查看漏洞报告描述.png)
    通过该漏洞的描述信息可以看出：是通过影响`httpd`组件来触发的漏洞
2. 查看详细的漏洞分析报告：
    ![alt text](img/查看漏洞报告描述1.png)
    可以看出攻击通过`PingIframeRpm`接口传递
    ![alt text](img/查看漏洞报告描述2.png)
    可以看出溢出参数位置为`ping_addr`，进而影响`ipAddrDispose`函数

#### 步骤二：定位受影响组件
1. **首先解压并提取固件**
   ```bash
   binwalk -Me wr841nv10_wr841ndv10_en_3_16_9_up_boot\(150310\).bin
   cd wr841nv10*extracted/squashfs-root
   ```
   ![alt text](img/解压提取固件.png)
2. **定位 `httpd` 可执行文件并检索关键字符串**
   ```bash
   find . -name "*httpd*"
   find . -type f | grep -R "PingIframeRpm" .
   find . -type f | grep -R "ping_addr" .
   find . -type f | grep -R "ipAddrDispose" .
   ```
   ![alt text](img/定位受影响组件.png)
   以上均指向 `/usr/bin/httpd`。

### 问题⼆：如何在`httpd`组件中，查找`PingIframeRpm`、`ping_addr`、`ipAddrDispose` 等信息？

#### 步骤一：使用二进制逆向工具Ghidra分析`httpd`
1. 启动 Ghidra，创建新项目
    ![alt text](img/导入httpd文件到Ghidra中.png)
2. 将`/usr/bin/httpd`拖入项目，点击 **Analyze**，即可进入httpd分析界面
    ![alt text](img/进入httpd分析界面.png)

#### 步骤二：在Ghidra中 查找 `PingIframeRpm`/`ping_addr`关键词
1. 在 **Defined Strings** 窗口中搜索 `PingIframeRpm`，双击即可跳转到具体位置
    ![alt text](img/搜索PingIframeRpm.png)、
    ![alt text](img/双击跳转到PingIframeRpm位置.png)
2. 右键 **References → Show References to**，查看所有使用到改变量的函数位置。
    ![alt text](img/右键查看调用了PingIframeRpm的地址.png)
    ![alt text](img/右键查看调用了PingIframeRpm的地址2.png)
3. 逐一进入对应的函数处进行分析
    分析函数`httpPingIframeInit()`
    ![alt text](img/跳转到函数的引用后反编译进行分析1.png)
    分析函数 FUN_0044a530()
    ![alt text](img/跳转到函数的引用后反编译进行分析2.png)
    ![alt text](img/跳转到函数的引用后反编译进行分析3.png)

#### 步骤三：在Ghidra中 查找 `ipAddrDispose`关键词
1. 在 **Defined Strings** 窗口中搜索 `ipAddrDispose`，双击即可跳转到具体位置,可以看到 `ipAddrDispose` 字符串在 `00412404` 地址处定义
    ![alt text](img/搜索ipAddrDispose.png)
2. 在 Functions 搜索框中输入 `ipAddrDispose`，即可搜索到该函数。
    ![alt text](img/在函数中搜索ipAddrDispose.png)
    可以看到 `ipAddrDispose` 字符串在 0046d000 地址处定义
3. . 点击 Decomplie: `ipAddrDispose` 页面，查看 Ghidra 对于 `ipAddrDispose` 的反编译代码。
    ![alt text](img/查看ipAddrDispose的反编译代码.png)

### 问题三：如何在 Ghidra 中，分析缺陷函数代码逻辑？

#### 分析 `ipAddrDispose` 函数代码逻辑
1. 双击引用 `ipAddrDispose` 的函数符号，打开 **Decompiler** 窗口。
2. 观察伪代码：

   ```c
   void ipAddrDispose(char *src, char *dst) {
       int src_len = strlen(src);
       int j = 0;
       for (int i = 0; i < src_len; i++) {
           if (src[i] != ' ') {
               dst[j++] = src[i];  // 未检查 j 是否越界
           }
       }
       dst[j] = '\0';
   }
   ```
3. 由于 `dst` 缓冲区仅 52 字节长，当去除空格后的有效字符数超过 52 时，将触发栈缓冲区溢出。

