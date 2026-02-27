# X88PRO13 电视盒子的 Armbian 系统

> ⚠️ 开发中（尚未完成）

## 1. 背景

X88PRO13 电视盒子由深圳华格讯科技有限公司（Hugsun Technology）制造，
以多个品牌名称销售，如 LIPA、RUPA X88pro13。出厂预装 Android 13 系统。
本仓库用于在该电视盒子上构建和运行 Armbian 操作系统。


### 1.1 硬件规格
    CPU: RK3528 四核 64 位 Cortex-A53
    GPU: Mali 450 MP2
    闪存: eMMC 16GB
    内存: 2GB
    USB: 1 个 Type-A USB3.0, 1 个 Type-A USB2.0
    有线网络: 10/100M 标准 RJ-45 以太网口
    蓝牙: V5.0
    无线网络: 2.4G/5G 双频 WiFi 802.11 a/b/g/n/ac/ax
    读卡器: TF 卡（MicroSD），最大支持 64GB（不附带）
    显示接口: HDMI
    HDMI: 2.0b, 支持 4K@60Hz
    电源指示灯 (LED): 待机状态为红色
    遥控器: 红外遥控

### 1.2 当前状态
已在 Armbian build v26.2.0-trunk.410 上测试
HDMI、有线网络、WiFi 工作正常

- 部分功能仍需测试


## 2. 构建 Armbian 镜像

Armbian 已支持 Rockchip RK3528 芯片。使用本仓库的补丁为 X88Pro13 构建镜像。

### 2.1 下载补丁和 Armbian 构建框架

```bash
$ git clone --depth=1 https://github.com/armbian/build build
$ git clone --depth=1 https://github.com/joilg/x88pro x88pro
$ cp -R ./x88pro/userpatches build/
```

### 2.2 构建服务器版镜像（仅命令行界面）

	$ cd build/
	$ ./compile.sh x88pro

### 2.3 构建桌面版镜像

	$ cd build
	$ ./compile.sh x88pro_desktop build BOARD=x88pro BRANCH=vendor BUILD_DESKTOP=yes BUILD_MINIMAL=no DESKTOP_APPGROUPS_SELECTED='browsers desktop_tools editors internet multimedia programming remote_desktop' DESKTOP_ENVIRONMENT=gnome DESKTOP_ENVIRONMENT_CONFIG_NAME=config_base KERNEL_CONFIGURE=no RELEASE=noble

构建参数说明：
- `BOARD=x88pro`: 目标板为 x88pro
- `BRANCH=vendor`: 使用厂商内核分支（Linux 6.1.x）
- `BUILD_DESKTOP=yes`: 构建带桌面环境的镜像
- `DESKTOP_ENVIRONMENT=gnome`: 使用 GNOME 桌面环境
- `RELEASE=noble`: 使用 Ubuntu 24.04 (Noble Numbat) 用户空间

## 3. 安装与启动

### 3.1 将 Armbian 写入 MicroSD 卡

构建完成后，镜像文件位于 `build/output/images` 目录下：

	$ ls ./output/images/*.img
	./output/images/Armbian-unofficial_25.11.0-trunk_X88pro_noble_vendor_6.1.115.img
	./output/images/Armbian-unofficial_25.11.0-trunk_X88pro_noble_vendor_6.1.115_gnome_desktop.img

使用 Armbian Imager 将镜像写入 MicroSD 卡。

### 3.2 从 MicroSD 卡启动

1. 将写好镜像的 MicroSD 卡插入电视盒子的卡槽
2. 接上 5V 电源适配器，盒子上电后会自动从 MicroSD 卡启动 Armbian

无需将系统写入 eMMC，也无需按任何按键。盒子检测到 MicroSD 卡后会优先从卡启动。
拔掉 MicroSD 卡后，盒子会恢复启动 eMMC 中原有的 Android 系统，互不影响。

## 4. 登录控制台

首次启动后，通过以下三种方式之一登录 Armbian 控制台完成初始化配置（设置 root 密码等）。

### 4.1 使用 HDMI 显示器和 USB 键盘

将 HDMI 线连接到显示器，将 USB 键盘插入 USB2.0 接口。
按照屏幕提示操作，首次启动需要设置新的 root 密码。

### 4.2 通过串口登录控制台

打开电视盒子外壳，电路板正面有三个焊盘。
从角落引脚依次为: TX, RX, GND（电平 3.3V）。
将 3.3V USB 串口转换器连接到这些引脚，
使用 PuTTY 等终端工具登录，波特率为 1500000 bps。

### 4.3 通过 SSH 连接

SSH 默认已启用。将网线连接到盒子，然后执行：

	$ ssh root@x88pro

## 5. 系统配置

### 5.1 更新 Armbian

	$ armbian-update


### 5.2 启用第二个 USB 口为 Host 模式

仓库中提供了设备树 overlay 文件 `rk3528-x88pro13-usb2ndhost.dts`，
用于将 USB3.0 OTG 端口强制设置为 Host 模式（删除 extcon 依赖，确保 VBUS 5V 供电常开）。
该 overlay 位于 `userpatches/overlay/usr/src/dt-overlays/` 目录下。

### 5.3 eMMC

Armbian 构建系统不支持为电视盒子写入 eMMC。请勿使用 armbian-install 刷写 eMMC！

## 6. 维护者

[@joilg](https://github.com/joilg)

## 7. 贡献

欢迎贡献代码和反馈，尤其需要更多的测试。

## 8. 许可证

[MIT](LICENSE) © joilg
