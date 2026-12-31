![语言](https://img.shields.io/badge/语言-verilog_(IEEE1364_2001)-9A90FD.svg) ![部署](https://img.shields.io/badge/部署-Gowin_V1.9-FF1010.svg)

| [中文](#cn)  |  [English](#en)

<span id="cn">国产高云FPGA实现MIPI视频解码+图像缩放，基于OV5647摄像头，提供Gowin工程源码和技术支持</span>
===========================

# 1、前言

国产FPGA现状：

“苟利国家生死以，岂因祸福避趋之！”大洋彼岸的我优秀地下档员，敏锐地洞察到祖国的短板在于先进制程半导体的制造领域，于是本着为中华民族伟大复兴的中国梦贡献绵薄之力的初心，懂先生站在高略高度和长远角度谋划，宁愿背当代一世之骂名也要为祖国千秋万世谋，2018年7月，懂先生正式打响毛衣战，随后又使出恰勃纸战术，旨在为祖国先进制程半导体领域做出自主可控的战略推动；

2019年初我刚出道时，还是Xilinx遥遥领先的时代(现在貌似也是)，那时的国产FPGA还处于黑铁段位；

然而才短短7年，如今的国产FPGA属于百家争鸣、百花齐放、八仙过海、神仙打架、方兴未艾、得陇望蜀、友商都是XX的喜极而泣之局面，此情此景，不得不吟唱老人家的诗句：魏武挥鞭，东临碣石有遗篇，萧瑟秋风今又是，换了人间。



目前对于国产FPGA优势有以下几点： 1：性价比高，与同级别国外大厂芯片相比，价格相差几倍甚至十几倍；

2：自主可控，国产FPGA拥有完整自主知识产权的产业链，从芯片到相关EDA工具；

3：响应迅速，FAE技术支持比较到位，及时解决开发过程中遇到的问题，毕竟中文数据手册；

4：采购方便，产业链自主可控，采购便捷；

FPGA实现MIPI视频解码现状：

MIPI视频解码分为D-PHY和CSI-2两大部分，其中D-PHY属于物理层，依托硬件，灵活性不高，方案不多；

CSI-2属于协议层，依托代码，灵活性很高，方案很多；

所以只要实现了D-PHY，MIPI-CSI解码其实就很灵活了；

第一种D-PHY方案是使用FPGA内部资源，目前FPGA内部继承了硬核MIPI D-PHY的可选方案还是很丰富，国产的高云、安路、易灵思等都有，Xilinx则只有UltraScale+高端系列FPGA才有，该方案优点是设计简单，缺点是硬件成本较高；

第二种是使用专用的D-PHY芯片，比如MC20901，该方案优点是设计简单，缺点是硬件成本较高；

第三种是使用权电阻网络实现D-PHY功能，该方案是Xilinx官方推荐的一种简单、低速的D-PHY方案，通常用于测试，该方案优点是电路简单，硬件成本低，缺点是性能适中，无法用于高端场景；

然后D-PHY信号进入FPGA内部的MIPI CSI-2 RX IP实现CSI功能，即实现MIPI视频解码，另外，也可以使用自己写的CSI模块实现CSI功能；

本设计使用国产高云系列FPGA，所以无需考虑D-PHY部分；

FPGA实现图像缩放现状：

FPGA实现图像缩放大体分两种方案，第一种是使用纯verilog代码实现，其优势是可移植性强，可广泛应用于各种型号FPGA，维护性强，通用性强，缺点是开发难度大，对开发者技术要求很高，功能和性能不够灵活；

第二种是使用纯HLS代码实现，比如Xilinx的Video Processing Subsystem，其优势是开发难度小，对开发者技术要求很低，可快速实现部署，特别适用于Xilinx的Zynq系列FPGA，功能和性能很灵活，缺点是可移植性很差，目前仅限于Xilinx系列FPGA，维护性差，通用性差；

本设计采用纯verilog代码方案实现双线性插值的图像缩放；

## 工程概述

本设计使用国产高云GW5A-LV25UG324ES型号的FPGA做MIPI视频解码转HDMI输出系统；

输入视频源为OV5647摄像头，FPGA首先使用纯verilog代码实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW8颜色格式的、分辨率为1920x1080@30Hz的状态输出；

然后MIPI视频送入高云官方提供的MIPI-DPHY硬核IP实现DPHY功能，分离出LP和HS电路以及控制信号；

然后DPHY视频送入高云官方提供的MIPI-CSI2-RX硬核IP实现MIPI视频协议层解码功能，解出有效视频数据和控制数据；

然后解码视频送入高云官方提供的MIPI-Byte-To-Pixel-Converter硬核IP实现视频格式转换功能，将解码视频数据包转换成标准像素格式数据，并从同步短包中恢复视频同步信号；

然后视频送入纯verilog实现的Bayer转RGB模块实现颜色空间转换，将RAW8图像转换为RGB888图像；

然后视频送入纯verilog代码实现的图像缩放模块，将原视频从1920x1080缩放到1280x720，您可修改缩放参数轻松缩放到其他分辨率，工程只是举例，修改方法博客有说明；

然后视频送入高云官方提供的Video-Frame-Buffer硬核IP实现视频缓存功能，本设计使用3帧缓存；

然后使用纯verilog实现Native视频时序生成模块控制视频从DDR3中读出，并做输出视频同步；

然后同步视频送入高云官方提供的DVI-TX硬核IP实现视频接口转换功能，将RGB888视频流编码为HDMI差分视频流输出；

最后使用HDMI显示器显示即可；

针对市场主流需求，本设计提供1套Gowin工程源码，具体如下： 现对上述1套工程源码做如下解释，方便读者理解：

![](https://i-blog.csdnimg.cn/direct/67b9223bd6ce431486e80ccf33e14b94.png)

### 工程源码1

开发板FPGA型号为高云GW5A-LV25UG324ES；

输入视频源为OV5647摄像头，FPGA首先使用纯verilog代码是实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW8颜色格式的、分辨率为1920x1080@30Hz的状态输出；

然后MIPI视频送入高云官方提供的MIPI-DPHY硬核IP实现DPHY功能，分离出LP和HS电路以及控制信号；

然后DPHY视频送入高云官方提供的MIPI-CSI2-RX硬核IP实现MIPI视频协议层解码功能，解出有效视频数据和控制数据；

然后解码视频送入高云官方提供的MIPI-Byte-To-Pixel-Converter硬核IP实现视频格式转换功能，将解码视频数据包转换成标准像素格式数据，并从同步短包中恢复视频同步信号；

然后视频送入纯verilog实现的Bayer转RGB模块实现颜色空间转换，将RAW8图像转换为RGB888图像；

然后视频送入纯verilog代码实现的图像缩放模块，将原视频从1920x1080缩放到1280x720，您可修改缩放参数轻松缩放到其他分辨率，工程只是举例，修改方法博客有说明；

然后视频送入高云官方提供的Video-Frame-Buffer硬核IP实现视频缓存功能，本设计使用3帧缓存；

然后使用纯verilog实现Native视频时序生成模块控制视频从DDR3中读出，并做输出视频同步；

然后同步视频送入高云官方提供的DVI-TX硬核IP实现视频接口转换功能，将RGB888视频流编码为HDMI差分视频流输出，输出分辨率为1280x720@60Hz，为了兼容缩放后的其他分辨率，本设计将背景分辨率设计为1920x1080，缩放后的图像叠加在其上显示即可，这也是本博主的创新点；

最后使用HDMI显示器显示即可；

本工程适用于国产高云FPGA实现MIPI视频解码转HDMI应用；

本文详细描述了国产高云FPGA图像视频采集系统的设计方案，工程代码可综合编译上板调试，可直接项目移植，适用于在校学生、研究生项目开发，也适用于在职工程师做学习提升，可应用于医疗、军工等行业的高速接口或图像处理领域；

提供完整的、跑通的工程源码和技术支持；

工程源码和技术支持的获取方式放在了文章末尾，请耐心看到最后；

## 免责声明

本工程及其源码即有自己写的一部分，也有网络公开渠道获取的一部分(包括CSDN、Xilinx官网、Altera官网以及其他开源免费获取渠道等等)，若大佬们觉得有所冒犯，请私信批评教育；

部分模块源码转载自上述网络，版权归原作者所有，如有侵权请联系我们删除；

基于此，本工程及其源码仅限于读者或粉丝个人学习和研究，禁止用于商业用途，若由于读者或粉丝自身原因用于商业用途所导致的法律问题，与本博客及博主无关，请谨慎使用。



# 2、相关方案推荐

## 我已有的所有工程源码总目录----方便你快速找到自己喜欢的项目

其实一直有朋友反馈，说我的博客文章太多了，乱花渐欲迷人，自己看得一头雾水，不方便快速定位找到自己想要的项目，所以本博文置顶，列出我目前已有的所有项目，并给出总目录，每个项目的文章链接，当然，本博文实时更新。



以下是博客地址： 点击直接前往

## 国产高云FPGA基础教程

高云FPGA开发软件Gowin的下载、安装、Licence共享，工程搭建、代码添加、综合、编译、下载、各种IP的调用、配置、使用等基础操作，是做高云FPGA开发的基本功，当然，如果你已是有经验的工程师，则可以省略这一步，为此，我专门开设了专栏，详细讲述国产高云FPGA基础教程，甚至可以说是保姆级的教程，专栏地址如下： 点击直接前往

## 国产高云FPGA相关方案推荐

鉴于国产高云FPGA的优异表现和市场需求，我专门开设了一个人国产高云FPGA专栏，里面收录了基于国产高云FPGA的图像处理、UDP网络通信、GT高速接口、PCIE等博客，感兴趣的可以去看看，博客地址：点击直接前往

## 我这里已有的 MIPI 编解码方案

我这里目前已有丰富的基于FPGA的MIPI编解码方案，主要是MIPI解码的，既有纯vhdl实现的MIPI解码，也有调用Xilinx官方IP实现的MIPI解码，既有2line的MIPI解码，也有4line的MIPI解码，既有4K分辨率的MIPI解码，也有小到720P分辨率的MIPI解码，既有基于Xilinx平台FPGA的MIPI解码也有基于Altera平台FPGA的MIPI解码，还有基于Lattice平台FPGA的MIPI解码，后续还将继续推出更过国产FPGA的MIPI解码方案，毕竟目前国产化方案才是未来主流，后续也将推出更多MIPI编码的DSI方案，努力将FPGA的MIPI编解码方案做成白菜价。



基于此，我专门建了一个MIPI编解码的专栏，并将MIPI编解码的博客都放到了专栏里整理，对FPGA编解码MIPI有项目需求或学习兴趣的兄弟可以去我的专栏看看，专栏地址如下： 点击直接前往专栏

## 我这里已有的FPGA图像缩放方案

我的主页目前有FPGA图像缩放专栏，改专栏收录了我目前手里已有的FPGA图像缩放方案，从实现方式分类有基于HSL实现的图像缩放、基于纯verilog代码实现的图像缩放；

从应用上分为单路视频图像缩放、多路视频图像缩放、多路视频图像缩放拼接；

从输入视频分类可分为OV5640摄像头视频缩放、SDI视频缩放、MIPI视频缩放等等；

以下是专栏地址： 点击直接前往

# 3、设计思路框架

## 工程设计原理框图

工程设计原理框图如下：

![](https://i-blog.csdnimg.cn/direct/5e82cbcd514d4dc6bcbb0ed964bc9667.png)

## OV5647摄像头及其配置

视频输入源为OV5647 MIPI摄像头，FPGA首先使用纯verilog代码是实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW8颜色格式的、分辨率为1920x1080@30Hz的状态输出；

OV5647摄像头如下： OV5647配置模块代码如下：

![](https://i-blog.csdnimg.cn/direct/f4cbca1b34d14dedb21670e681123ce1.jpeg)

![](https://i-blog.csdnimg.cn/direct/c005dd4d34df4d61bef63ce7450cb090.png)

## MIPI-DPHY

使用高云官方提供的MIPI-DPHY硬核IP实现DPHY功能，分离出LP和HS电路以及控制信号；

MIPI-DPHY硬核IP配置如下： 工程中IP核例化如下：

![](https://i-blog.csdnimg.cn/direct/01747d08ae4e4b1d879d464fdc1b08ad.png)

![](https://i-blog.csdnimg.cn/direct/d5a386bd3f804066b9806fc90c95304d.png)

## MIPI-CSI2-RX

DPHY视频送入高云官方提供的MIPI-CSI2-RX硬核IP实现MIPI视频协议层解码功能，解出有效视频数据和控制数据；

MIPI-CSI2-RX硬核IP配置如下： 工程中IP核例化如下：

![](https://i-blog.csdnimg.cn/direct/064d158781e744b2babf4e462a9364b9.png)

![](https://i-blog.csdnimg.cn/direct/d56eae8d863943ccaf92faca788f4a9b.png)

## 视频格式转换

然后解码视频送入高云官方提供的MIPI-Byte-To-Pixel-Converter硬核IP实现视频格式转换功能，将解码视频数据包转换成标准像素格式数据，并从同步短包中恢复视频同步信号；

MIPI-Byte-To-Pixel-Converter硬核IP配置如下： 工程中IP核例化如下：

![](https://i-blog.csdnimg.cn/direct/0a9f15352fbf48fcbfb7f6874a31c20e.png)

![](https://i-blog.csdnimg.cn/direct/53db9034dba245ef8571b2505870ea50.png)

## Bayer转RGB

然后视频送入纯verilog实现的Bayer转RGB模块实现颜色空间转换，将RAW8图像转换为RGB888图像；

代码如下：

![](https://i-blog.csdnimg.cn/direct/9496afab7bd94fc3aa33c14a31442901.png)

## 图像缩放模块详解

图像缩放模块功能框图如下，由跨时钟FIFO、插值+RAM阵列构成，跨时钟FIFO的目的是解决跨时钟域的问题，比如从低分辨率视频放大到高分辨率视频时，像素时钟必然需要变大，这是就需要异步FIFO了，插值算法和RAM阵列具体负责图像缩放算法层面的实现；

插值算法和RAM阵列以ram和fifo为核心进行数据缓存和插值实现，设计架构如下： 依据上图，图像缩放模块内部核心是例化了4个双口RAM，作用是缓存4行图像，以得到4个临近的像素，以此为基础做线性插值；

如果是做图像放大操作，就以这4个临近的像素为基准，以线性插值为算法，在原图像中插入更多的像素点来扩大分辨率；

如果是做图像缩小操作，就以这4个临近的像素为基准，以线性插值为算法，在原图像中删除更多的像素点来缩小分辨率；

此外，前面描述的工作是实时的、整幅图像全部扫描式的进行，所以需要对RAM的读写操作进行精准控制；

![](https://i-blog.csdnimg.cn/blog_migrate/57563d7cad77722b5a50338da00f9b49.png)

![](https://i-blog.csdnimg.cn/blog_migrate/7e8b0b4ab79e0c2969a8f8a1687df927.png)

图像缩放模块代码架构如下：模块的例化请参考工程源码的顶层代码；

图像缩放模块FIFO的选择可以调用工程对应的Gowin工具自带的FIFO IP核，也可以使用纯verilog实现的FIFO，可通过接口参数选择，图像缩放模块顶层接口如下： FIFO_TYPE选择原则如下： 1：总体原则，选择"gaoyun"好处大于选择"verilog"；

2：当你的FPGA逻辑资源不足时，请选"gaoyun"；

3：当你图像缩放的视频分辨率较大时，请选"gaoyun"；

4：当你的FPGA没有FIFO IP或者FIFO IP快用完了，请选"verilog"；

5：当你向自学一下异步FIFO时，，请选"verilog"；

6：不同FPGA型号对应的工程FIFO_TYPE参数不一样，但选择原则一样，具体参考代码；

![](https://i-blog.csdnimg.cn/direct/2e6f3e8f0e0b4dbb8a86edbfd3a659fd.png)

![](https://i-blog.csdnimg.cn/direct/e096ee70f1d24073944969e5c12029ea.png)

2种插值算法的整合与选择 本设计将常用的双线性插值和邻域插值算法融合为一个代码中，通过输入参数选择某一种算法；

具体选择参数如下：

通过输入i_scaler_type 的值即可选择；

代码里的配置如下：

![](https://i-blog.csdnimg.cn/direct/f35966b49f6c4348987ec6054e879c94.png)

## 图像缩放模块使用（重点阅读）

图像缩放模块使用非常简单，顶层代码里设置了四个参数，如下： 上图是将输入视频分辨率从1280x720缩放为1920x1080；

如果你想将输入视频分辨率从1280x720缩放为640x480；

则只需修改为如下： 再比如你想将输入视频分辨率从1280x720缩放为960x540；

则只需修改为如下： 在本博主这里，想要实现图像缩放，操作就是这么无脑简单，就该两个参数就能搞定貌似高大上的双线性插值图像缩放，这种设计、这种操作、这种工程源码，你还喜欢吗？

![](https://i-blog.csdnimg.cn/direct/2dde765ca2e94c7bad0b32b9719bc705.bmp)

![](https://i-blog.csdnimg.cn/direct/3a53f0e195e44a8783266e6fb5c1a935.bmp)

![](https://i-blog.csdnimg.cn/direct/7614c349aaac4b63882abc888940808d.bmp)

## 图像缩放模块仿真

图像缩放模块需要vivado和matlab联合仿真；

需要注意的是，仿真的目的是为了验证，这一步我已经替你们做完了，所以读者不再需要单独仿真，如果读者是在需要自己仿真玩玩儿，需要自己写仿真代码；

vivado和matlab联合仿真详细步骤如下： 第一步：网上下载一张1280X720的图片，并用matlab将图片转换为RGB格式的txt文档；

第二步：在vivado下设计tstbench，将RGB格式的txt文档作为视频输入源给到图像缩放模块，并将缩放后的图像数据写入输出txt文档；

第二步：用matlab将输出txt文档转换为图片，并于原图一并输出显示以做比较；

根据以上方法得到以下仿真结果： 双线性插值算法原图1280X720缩小到800x600如下： 邻域插值算法原图1280X720缩小到800x600如下： 双线性插值算法原图1280X720放大到1920x1080如下： 邻域插值算法原图1280X720放大到1920x1080如下：

![](https://i-blog.csdnimg.cn/blog_migrate/cfe9b192b8056bc19dffb01bf771cb59.png)

![](https://i-blog.csdnimg.cn/blog_migrate/9210ea5c2fc6151b8042b8187a388f55.png)

![](https://i-blog.csdnimg.cn/blog_migrate/9fff3909d5cd10a5f00f79a7a45b65cd.png)

![](https://i-blog.csdnimg.cn/blog_migrate/0bf4b7920fd42b918330fbfae7469f63.png)

## Video Frame Buffer 图像缓存

调用高云官方的Video Frame Buffer IP核将视频送到外接DDR3中做三帧缓存；

该部分是图像采集显示系统的重点，如果是其他FPGA，则需要写一大堆代码才能实现，花费时间和精力很多，但高云FPGA通过集成硬核IP轻松实现了该功能，即Video Frame Buffer IP核；

IP使用非常简单，配置如下： 工程中IP核例化如下：

![](https://i-blog.csdnimg.cn/direct/b56db61833964d25abb40d8bb1077c61.png)

![](https://i-blog.csdnimg.cn/direct/56d2cdbbd08d425192f1e4e21f5cff72.png)

## DDR3 控制器

调用高云官方的DDR3 Memory Interface IP核实现图像数据到DDR3颗粒的搬运工作，类似于Xilinx的MIG；

DDR3 Memory Interface IP配置如下： 工程中IP核例化如下：

![](https://i-blog.csdnimg.cn/direct/c66b2fca17c849c190b22797fa025efd.png)

![](https://i-blog.csdnimg.cn/direct/007f851d15f14a78945db9b45811a6ad.png)

## HDMI输出架构

然后使用纯verilog实现Native视频时序生成模块控制视频从DDR3中读出，并做输出视频同步；

然后同步视频送入高云官方提供的DVI-TX硬核IP实现视频接口转换功能，将RGB888视频流编码为HDMI差分视频流输出；

最后使用HDMI显示器显示即可；

DVI-TX硬核IP配置如下： HDMI输出架构代码如下：

![](https://i-blog.csdnimg.cn/direct/12a320c53ca84951a11418e821386e69.png)

![](https://i-blog.csdnimg.cn/direct/d183d048fdf343cf886a76fc735066ef.png)

## 工程源码架构

工程源码架构如下： 我发布的工程源码均已编译通过，如下：

![](https://i-blog.csdnimg.cn/direct/c4f4ba6a9ad84d7b8a4a8e9cb638d95f.png)

![](https://i-blog.csdnimg.cn/blog_migrate/bc6464c6ec4be5c3d2c5efad64d158ee.png)

# 4、Gowin工程源码1详解：OV5647 MIPI缩放转HDMI

开发板FPGA型号：国产高云–GW5A-LV25UG324ES；

开发环境：Gowin-V1.9；

输入：OV5647摄像头；

MIPI-2 Lane；

RAW8色域；

分辨率1920x1080@30Hz；

输出：HDMI，逻辑编码；

1920x1080黑色背景下叠加显示缩放后的图像；

MIPI-DPHY方案：高云官方硬核IP方案；

MIPI-CSI2-RX方案：高云官方硬核IP方案；

图像缩放方案：纯Verilog图像缩放；

图像缩放实例：1920x1080缩放到1280x720，其他分辨率缩放可自行修改；

图像缓存方案：高云官方硬核IP方案，3帧缓存；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：此工程目的是让读者掌握紫光同创FPGA实现MIPI视频解码转HDMI输出的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/22faaa0fa4854cc58c65591bbea6f3dc.png)

# 5、上板调试验证并演示

## 准备工作

你需要有以下装备才能移植并测试该工程代码： 1：FPGA开发板；

2：OV5647摄像头；

3：HDMI传输线；

4：HDMI显示，要求分辨率支持1920x1080；

开发板连接如下：

![](https://i-blog.csdnimg.cn/direct/2aec6028c0034f359089b5031353794a.jpeg)

## 国产高云FPGA实现MIPI视频缩放转HDMI输出演示

国产高云FPGA实现MIPI视频缩放转HDMI输出演示如下：

[点击前往观看](https://live.csdn.net/v/embed/478516)

# 6、工程源码

工程代码如下：

![](https://i-blog.csdnimg.cn/direct/badfed32071c43568ca3a3001f5643ac.png)

# 8、工程代码获取
代码太大，无法邮箱发送，以百度网盘链接方式发送；

网盘资料如下：

![](https://i-blog.csdnimg.cn/direct/5416e633520140499b6bdbe94313df1f.png)

工程代码可直接到阿里巴巴旗下的淘宝购买；

购买链接如下：

[点击前往购买](https://item.taobao.com/item.htm?ft=t&id=928532081742)

# 相关链接
我已有的所有FPGA工程源码总目录----方便你快速找到自己喜欢的项目：

https://blog.csdn.net/qq_41667729/article/details/136248861

我的淘宝（阿里巴巴集团）店铺：

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361

<span id="en">Domestic Gowin FPGA Implementation of MIPI Video Decoding + Image Scaling, Based on OV5647 Camera, with Gowin Project Source Code and Technical Support</span>
===========================

# 1. Background

## Current State of Domestic FPGA

The bottleneck of the motherland lies in the manufacturing of advanced-process semiconductors. In July 2018, the trade war formally began, aiming to make strategic promotion of independent and controllable domestic semiconductors;

In early 2019, when I first started, Xilinx was still far ahead (and it still is now). At that time, domestic FPGAs were still at a very early stage;

However, in just 7 years, domestic FPGAs have now entered a period of flourishing development, with many manufacturers competing;

Currently, domestic FPGAs have the following advantages: 1: High cost-effectiveness, compared with foreign chips of the same level, the price difference is several times or even ten times;

2: Independent and controllable, domestic FPGAs have a complete industrial chain with independent intellectual property rights, from chips to related EDA tools;

3: Fast response, FAE technical support is relatively in place, timely solving problems encountered in development, and Chinese datasheets;

4: Convenient procurement, the industrial chain is independent and controllable, and procurement is convenient;

## Current State of MIPI Video Decoding on FPGAs

MIPI video decoding consists of two major parts: D-PHY and CSI-2. D-PHY belongs to the physical layer, relying on hardware, with low flexibility and few solutions;

CSI-2 belongs to the protocol layer, relying on code, with high flexibility and many solutions;

So as long as D-PHY is implemented, MIPI-CSI decoding is actually very flexible;

The first D-PHY solution is to use FPGA internal resources. Currently, FPGAs with built-in hard core MIPI D-PHY have rich options, such as Gowin, Anlogic, Efinix, etc., while Xilinx only has UltraScale+ high-end series;

The second is to use a dedicated D-PHY chip, such as MC20901, which has the advantage of simple design but the disadvantage of higher hardware cost;

The third is to use a resistor network to implement D-PHY, which is a simple, low-speed D-PHY solution officially recommended by Xilinx, usually used for testing;

Then the D-PHY signal enters the FPGA internal MIPI CSI-2 RX IP to implement the CSI function, that is, to implement MIPI video decoding. In addition, you can also use a self-written CSI module to implement the CSI function;

This design uses the domestic Gowin series FPGA, so there is no need to consider the D-PHY part;

## Current State of FPGA Image Scaling

There are two main schemes for FPGA image scaling. The first is to use pure Verilog code, which has the advantages of strong portability, wide application to various FPGA models, strong maintainability and generality; the disadvantage is the high development difficulty and high requirements for developers;

The second is to use pure HLS code, such as Xilinx Video Processing Subsystem, which has the advantages of low development difficulty, low technical requirements, rapid deployment, and is especially suitable for Xilinx Zynq series FPGAs; the disadvantage is poor portability, currently limited to Xilinx;

This design uses the pure Verilog code scheme to implement bilinear interpolation image scaling;

## Project Overview

![Overview of the project source release](./figures/fig01_project_list_EN.png)

This design uses the domestic Gowin GW5A-LV25UG324ES FPGA to build a MIPI video decoding to HDMI output system;

The input video source is the OV5647 camera. The FPGA first uses an OV5647 configuration module implemented in pure Verilog code to perform I2C configuration on the OV5647 camera, configuring it to output MIPI 2 Lane, RAW8 color format, at 1920x1080@30Hz;

Then the MIPI video enters the Gowin official MIPI-DPHY hard core IP to implement the D-PHY function, separating the LP and HS circuits and control signals;

Then the DPHY video enters the Gowin official MIPI-CSI2-RX hard core IP to implement the MIPI video protocol layer decoding function, extracting valid video data and control data;

Then the decoded video enters the Gowin official MIPI-Byte-To-Pixel-Converter hard core IP for video format conversion, converting the decoded video packets into standard pixel format data and recovering the video synchronization signal from the synchronization short packets;

Then the video enters the pure Verilog Bayer-to-RGB module for color space conversion, converting the RAW8 image into an RGB888 image;

Then the video enters the pure Verilog image scaling module, scaling the original video from 1920x1080 to 1280x720. You can modify the scaling parameters to easily scale to other resolutions; the project is only an example, and the modification method is explained in the blog;

Then the video enters the Gowin official Video-Frame-Buffer hard core IP for video buffering, with 3-frame buffering used in this design;

Then a pure Verilog Native video timing generation module controls reading the video from DDR3 and performs output video synchronization;

Then the synchronized video enters the Gowin official DVI-TX hard core IP for video interface conversion, encoding the RGB888 video stream into an HDMI differential video stream for output;

Finally, an HDMI monitor displays the result;

For mainstream market demands, this design provides 1 set of Gowin project source code, as follows: The following explains the above 1 set of project source code to facilitate reader understanding:

### Project Source 1

The development board FPGA model is Gowin GW5A-LV25UG324ES;

The input video source is the OV5647 camera. The FPGA first uses an OV5647 configuration module implemented in pure Verilog code to perform I2C configuration on the OV5647 camera, configuring it to output MIPI 2 Lane, RAW8 color format, at 1920x1080@30Hz;

Then the MIPI video enters the Gowin official MIPI-DPHY hard core IP to implement the D-PHY function;

Then the DPHY video enters the Gowin official MIPI-CSI2-RX hard core IP to implement the MIPI video protocol layer decoding function;

Then the decoded video enters the Gowin official MIPI-Byte-To-Pixel-Converter hard core IP for video format conversion;

Then the video enters the pure Verilog Bayer-to-RGB module for color space conversion;

Then the video enters the pure Verilog image scaling module, scaling the original video from 1920x1080 to 1280x720. You can modify the scaling parameters to easily scale to other resolutions;

Then the video enters the Gowin official Video-Frame-Buffer hard core IP for video buffering, with 3-frame buffering;

Then a pure Verilog Native video timing generation module controls reading the video from DDR3 and performs output video synchronization;

Then the synchronized video enters the Gowin official DVI-TX hard core IP for video interface conversion, encoding the RGB888 video stream into an HDMI differential video stream for output, with an output resolution of 1280x720@60Hz; to be compatible with other scaled resolutions, this design sets the background resolution to 1920x1080, and the scaled image is overlaid on it;

Finally, an HDMI monitor displays the result;

This project is suitable for domestic Gowin FPGA implementation of MIPI video decoding to HDMI applications;

This article describes in detail the design scheme of the domestic Gowin FPGA image and video acquisition system. The project code can be synthesized and compiled, debugged on board, and directly ported to projects. It is suitable for college students and graduate project development, as well as for in-service engineers to learn and improve, and can be applied to high-speed interface or image processing fields in medical, military and other industries;

Complete, working project source code and technical support are provided;

The way to obtain the project source code and technical support is placed at the end of the article, please read patiently to the end;

## Disclaimer

This project and its source code contain both parts written by myself and parts obtained from public channels (including CSDN, Xilinx official website, Altera official website and other open-source free channels, etc.). If you feel offended, please send a private message for criticism and education;

Some module source codes are reprinted from the above networks, and the copyright belongs to the original author. If there is any infringement, please contact us to delete;

Based on this, this project and its source code are limited to personal learning and research by readers or fans, and commercial use is prohibited. If legal problems arise from commercial use due to the reader or fan's own reasons, they have nothing to do with this blog and the blogger. Please use with caution.
# 2. Related Solutions

## Complete Index of All My Project Sources

https://blog.csdn.net/qq_41667729/article/details/136248861

## Gowin FPGA Basic Tutorials

## Related Gowin FPGA Solutions

## MIPI Encode/Decode Solutions I Already Have

## FPGA Image Scaling Solutions I Already Have

# 3. Design Approach and Framework

## Engineering Block Diagram

![Design block diagram](./figures/fig02_block_diagram_EN.png)

## OV5647 Camera and Its Configuration

The video input source is the OV5647 MIPI camera. The FPGA first uses an OV5647 configuration module implemented in pure Verilog code to perform I2C configuration on the OV5647 camera, configuring it to output MIPI 2 Lane, RAW8 color format, at 1920x1080@30Hz;

The OV5647 camera is as follows: The OV5647 configuration module code is as follows:

![OV5647 camera](https://i-blog.csdnimg.cn/direct/f4cbca1b34d14dedb21670e681123ce1.jpeg)

![OV5647 configuration code](https://i-blog.csdnimg.cn/direct/c005dd4d34df4d61bef63ce7450cb090.png)

## MIPI-DPHY

The MIPI-DPHY function is implemented by the Gowin official MIPI-DPHY hard core IP, separating the LP and HS circuits and control signals;

The MIPI-DPHY hard core IP configuration is as follows: The IP core instantiation in the project is as follows:

![MIPI-DPHY configuration](https://i-blog.csdnimg.cn/direct/01747d08ae4e4b1d879d464fdc1b08ad.png)

![MIPI-DPHY instantiation](https://i-blog.csdnimg.cn/direct/d5a386bd3f804066b9806fc90c95304d.png)

## MIPI-CSI2-RX

The DPHY video enters the Gowin official MIPI-CSI2-RX hard core IP to implement the MIPI video protocol layer decoding function, extracting valid video data and control data;

The MIPI-CSI2-RX hard core IP configuration is as follows: The IP core instantiation in the project is as follows:

![MIPI-CSI2-RX configuration](https://i-blog.csdnimg.cn/direct/064d158781e744b2babf4e462a9364b9.png)

![MIPI-CSI2-RX instantiation](https://i-blog.csdnimg.cn/direct/d56eae8d863943ccaf92faca788f4a9b.png)

## Video Format Conversion

Then the decoded video enters the Gowin official MIPI-Byte-To-Pixel-Converter hard core IP for video format conversion, converting the decoded video packets into standard pixel format data and recovering the video synchronization signal from the synchronization short packets;

The MIPI-Byte-To-Pixel-Converter hard core IP configuration is as follows: The IP core instantiation in the project is as follows:

![Byte-To-Pixel-Converter configuration](https://i-blog.csdnimg.cn/direct/0a9f15352fbf48fcbfb7f6874a31c20e.png)

![Byte-To-Pixel-Converter instantiation](https://i-blog.csdnimg.cn/direct/53db9034dba245ef8571b2505870ea50.png)

## Bayer to RGB

Then the video enters the pure Verilog Bayer-to-RGB module for color space conversion, converting the RAW8 image into an RGB888 image;

The code is as follows:

![Bayer to RGB code](https://i-blog.csdnimg.cn/direct/9496afab7bd94fc3aa33c14a31442901.png)

## Image Scaling Module Details

The functional block diagram of the image scaling module is as follows. It consists of an asynchronous clock-domain crossing FIFO and an interpolation + RAM array. The purpose of the clock-domain crossing FIFO is to solve the clock domain crossing problem. For example, when scaling from a low-resolution video to a high-resolution video, the pixel clock must increase, so an asynchronous FIFO is needed. The interpolation algorithm and RAM array are specifically responsible for the implementation of the image scaling algorithm;

The interpolation algorithm and RAM array use RAM and FIFO as the core for data buffering and interpolation. The design architecture is as follows: According to the above figure, the core of the image scaling module internally instantiates 4 dual-port RAMs to buffer 4 rows of images to obtain 4 adjacent pixels, and perform linear interpolation on this basis;

For image enlargement, use these 4 adjacent pixels as the basis and linear interpolation as the algorithm to insert more pixels in the original image to enlarge the resolution;

For image reduction, use these 4 adjacent pixels as the basis and linear interpolation as the algorithm to delete more pixels in the original image to reduce the resolution;

In addition, the work described above is performed in real time and scanning the entire image, so the read and write operations of the RAM need to be precisely controlled;

![Image scaling block diagram](https://i-blog.csdnimg.cn/blog_migrate/57563d7cad77722b5a50338da00f9b49.png)

![Image scaling RAM array](https://i-blog.csdnimg.cn/blog_migrate/7e8b0b4ab79e0c2969a8f8a1687df927.png)

The code architecture of the image scaling module is as follows: For module instantiation, please refer to the top-level code of the project source code;

The FIFO selection of the image scaling module can call the FIFO IP core that comes with the Gowin tool for the project, or use a pure Verilog FIFO, which can be selected through interface parameters. The top-level interface of the image scaling module is as follows: The FIFO_TYPE selection principles are as follows: 1: Overall principle, choosing "gaoyun" is better than choosing "verilog";

2: When your FPGA logic resources are insufficient, please choose "gaoyun";

3: When the video resolution of your image scaling is large, please choose "gaoyun";

4: When your FPGA has no FIFO IP or the FIFO IP is almost used up, please choose "verilog";

5: When you want to self-study asynchronous FIFO, please choose "verilog";

6: Different FPGA models correspond to different FIFO_TYPE parameters in the project, but the selection principles are the same, refer to the code for details;

![Image scaling FIFO interface](https://i-blog.csdnimg.cn/direct/2e6f3e8f0e0b4dbb8a86edbfd3a659fd.png)

![Image scaling FIFO code](https://i-blog.csdnimg.cn/direct/e096ee70f1d24073944969e5c12029ea.png)

Integration and selection of 2 interpolation algorithms. This design fuses the commonly used bilinear interpolation and nearest-neighbor interpolation algorithms into one code, and selects one algorithm through input parameters;

The specific selection parameters are as follows:

You can select by inputting the value of i_scaler_type;

The configuration in the code is as follows:

![Interpolation algorithm selection](https://i-blog.csdnimg.cn/direct/f35966b49f6c4348987ec6054e879c94.png)

## Using the Image Scaling Module (Important)

The image scaling module is very simple to use. Four parameters are set in the top-level code, as follows: The above figure scales the input video resolution from 1280x720 to 1920x1080;

If you want to scale the input video resolution from 1280x720 to 640x480;

Then just modify it as follows: For example, if you want to scale the input video resolution from 1280x720 to 960x540;

Then just modify it as follows: In my blog, to achieve image scaling, the operation is that simple, just modify two parameters to achieve seemingly high-end bilinear interpolation image scaling. Do you like this design, this operation, this project source code?

![Scaling parameter example 1](https://i-blog.csdnimg.cn/direct/2dde765ca2e94c7bad0b32b9719bc705.bmp)

![Scaling parameter example 2](https://i-blog.csdnimg.cn/direct/3a53f0e195e44a8783266e6fb5c1a935.bmp)

![Scaling parameter example 3](https://i-blog.csdnimg.cn/direct/7614c349aaac4b63882abc888940808d.bmp)

## Image Scaling Module Simulation

The image scaling module requires Vivado and Matlab co-simulation;

It should be noted that the purpose of the simulation is verification, and this step has already been done for you, so readers no longer need to simulate separately. If readers really need to simulate by themselves, they need to write their own simulation code;

The detailed steps of Vivado and Matlab co-simulation are as follows: Step 1: Download a 1280x720 image from the Internet and use Matlab to convert the image into a TXT document in RGB format;

Step 2: Design the testbench in Vivado, use the RGB format TXT document as the video input source to the image scaling module, and write the scaled image data to the output TXT document;

Step 2: Use Matlab to convert the output TXT document into an image, and output and display it together with the original image for comparison;

According to the above method, the following simulation results are obtained: Bilinear interpolation algorithm original image 1280x720 reduced to 800x600 is as follows: Nearest-neighbor interpolation algorithm original image 1280x720 reduced to 800x600 is as follows: Bilinear interpolation algorithm original image 1280x720 enlarged to 1920x1080 is as follows: Nearest-neighbor interpolation algorithm original image 1280x720 enlarged to 1920x1080 is as follows:

![Simulation result 1](https://i-blog.csdnimg.cn/blog_migrate/cfe9b192b8056bc19dffb01bf771cb59.png)

![Simulation result 2](https://i-blog.csdnimg.cn/blog_migrate/9210ea5c2fc6151b8042b8187a388f55.png)

![Simulation result 3](https://i-blog.csdnimg.cn/blog_migrate/9fff3909d5cd10a5f00f79a7a45b65cd.png)

![Simulation result 4](https://i-blog.csdnimg.cn/blog_migrate/0bf4b7920fd42b918330fbfae7469f63.png)

## Video Frame Buffer

Call the Gowin official Video Frame Buffer IP core to send the video to the external DDR3 for 3-frame buffering;

This part is the key point of the image acquisition and display system. For other FPGAs, a lot of code is needed to implement it, which takes a lot of time and effort, but Gowin FPGA easily implements this function through the integrated hard core IP, namely the Video Frame Buffer IP core;

The IP is very simple to use, and the configuration is as follows: The IP core instantiation in the project is as follows:

![Video Frame Buffer configuration](https://i-blog.csdnimg.cn/direct/b56db61833964d25abb40d8bb1077c61.png)

![Video Frame Buffer instantiation](https://i-blog.csdnimg.cn/direct/56d2cdbbd08d425192f1e4e21f5cff72.png)

## DDR3 Controller

Call the Gowin official DDR3 Memory Interface IP core to move image data to the DDR3 chip, similar to Xilinx MIG;

The DDR3 Memory Interface IP configuration is as follows: The IP core instantiation in the project is as follows:

![DDR3 Memory Interface configuration](https://i-blog.csdnimg.cn/direct/c66b2fca17c849c190b22797fa025efd.png)

![DDR3 Memory Interface instantiation](https://i-blog.csdnimg.cn/direct/007f851d15f14a78945db9b45811a6ad.png)

## HDMI Output Architecture

Then a pure Verilog Native video timing generation module controls reading the video from DDR3 and performs output video synchronization;

Then the synchronized video enters the Gowin official DVI-TX hard core IP for video interface conversion, encoding the RGB888 video stream into an HDMI differential video stream for output;

Finally, an HDMI monitor displays the result;

The DVI-TX hard core IP configuration is as follows: The HDMI output architecture code is as follows:

![DVI-TX configuration](https://i-blog.csdnimg.cn/direct/12a320c53ca84951a11418e821386e69.png)

![HDMI output architecture code](https://i-blog.csdnimg.cn/direct/d183d048fdf343cf886a76fc735066ef.png)

## Project Source Architecture

The project source architecture is as follows: The project source code I released has all been compiled successfully, as follows:

![Project source architecture](https://i-blog.csdnimg.cn/direct/c4f4ba6a9ad84d7b8a4a8e9cb638d95f.png)

![Compilation result](https://i-blog.csdnimg.cn/blog_migrate/bc6464c6ec4be5c3d2c5efad64d158ee.png)
# 4. Gowin Project 1: OV5647 MIPI Scaling to HDMI

Development board FPGA model: Gowin GW5A-LV25UG324ES;

Development environment: Gowin-V1.9;

Input: OV5647 camera;

MIPI-2 Lane;

RAW8 color format;

Resolution 1920x1080@30Hz;

Output: HDMI, logic encoding;

1920x1080 black background overlaid with the scaled image;

MIPI-DPHY solution: Gowin official hard core IP solution;

MIPI-CSI2-RX solution: Gowin official hard core IP solution;

Image scaling solution: Pure Verilog image scaling;

Image scaling example: 1920x1080 scaled to 1280x720, other resolution scaling can be modified by yourself;

Image buffering solution: Gowin official hard core IP solution, 3-frame buffering;

For the project source architecture, please refer to the "Project Source Architecture" subsection in Chapter 3 above;

Project purpose: The purpose of this project is to let readers master the design ability of domestic Gowin FPGA to implement MIPI video decoding to HDMI output, so as to be able to port and design their own projects;

The resource consumption and power consumption of the project are as follows:

![Resource consumption and power consumption](https://i-blog.csdnimg.cn/direct/22faaa0fa4854cc58c65591bbea6f3dc.png)

# 5. On-Board Debug and Demonstration

## Preparation

You need the following equipment to port and test the project code: 1: FPGA development board;

2: OV5647 camera;

3: HDMI cable;

4: HDMI monitor, resolution supporting 1920x1080;

The development board connection is as follows:

![Development board connection](https://i-blog.csdnimg.cn/direct/2aec6028c0034f359089b5031353794a.jpeg)

## Domestic Gowin FPGA MIPI Video Scaling to HDMI Output Demo

The demonstration of domestic Gowin FPGA MIPI video scaling to HDMI output is as follows:

[Watch the video](https://live.csdn.net/v/embed/478516)

# 6. Project Source

The project code is as follows:

![Project source code](https://i-blog.csdnimg.cn/direct/badfed32071c43568ca3a3001f5643ac.png)

# 8. Obtaining the Project Source

The source package is too large for e-mail delivery and is distributed via a Baidu Netdisk link;

Package contents:

![Baidu Netdisk package contents](https://i-blog.csdnimg.cn/direct/5416e633520140499b6bdbe94313df1f.png)

The project source can be purchased directly on Taobao (Alibaba Group);

Purchase link:

[Go to the purchase page](https://item.taobao.com/item.htm?ft=t&id=928532081742)

# Related Links

Master index of all my FPGA project sources -- find the project you want quickly:

https://blog.csdn.net/qq_41667729/article/details/136248861

My Taobao (Alibaba Group) storefront:

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361
