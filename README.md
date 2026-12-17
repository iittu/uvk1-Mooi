# uvk1-Mooi 0.5.7

[标准版 UV-K1 在线刷机](https://iittu.github.io/uvk1-Mooi/?v=0.5.7) · [离线工作台](./index.html) · [主固件](./uvk1-Mooi-0.5.7.bin) · [校验](./SHA256SUMS)

## 0.5.7 · 信道参数和最近来信

标准版 UV-K1 的「信道名＋频率」改用三行，依次显示名称、频率和参数。信道与 VFO 都能看到调制方式、功率、带宽、收发亚音和有符号频差。+5.000 表示发射比接收高 5 MHz。R023N、T023I 分别表示接收正码和发射反码，T100.0 表示发射亚音 100.0 Hz。同频和未配置的亚音留空。

双守时，收到能打开音频的信号后，对应行出现 LAST。它记住最近一次接收的通道和频率，随 A/B 换位，调离该频率后隐藏。下一次有效收信替换标记，重启清空。手动监听和扫描经过不计入。它不能判断对方是否专门呼叫你。

合入 0.5.6 候选版的 SPI 等待超时保护，用于处理双守下切换信道时可能卡住的问题。已通过 ARM 模拟与网页流程测试，仍需实机确认。

从 0.5.5 升级先备份配置和校准，只需更新主固件。App 和字库不用重装。

## 0.5.5 · 双守恢复

标准版 UV-K1 双守收信结束后，恢复轮询的等待从 3.6 秒缩短到约 100 毫秒。信号持续期间仍留在当前信道。跟随回复模式下，对方松开 PTT 后自动跟随原信道的时间也会缩短，按 PTT 前请确认发射信道。

从 0.5.4 升级只需刷主固件，App 和字库无需重装。先在正常开机时备份配置和校准，再关机按住 PTT 开机进入 DFU，刷写完成后正常开机核对版本。

ARM 模拟已验证 A、B 双向切换和持续收信。100 毫秒是恢复轮询的等待时间，实际出声时间还需双机联测。

## 0.5.4 · Pager TX 1.2

　修复中文传呼发给部分独立汉显机时正文错位的问题。Mooi 0.5.4 添加了新发送包的校验记录，继续兼容 Pager TX 1.1 和 BB Pager RX 1.0、1.1。接收端、其他 App 和字库未变。

1. 在桌面 Chrome 或 Edge 打开[工作台](https://iittu.github.io/uvk1-Mooi/?v=0.5.7#flash)，手台正常开机连接 USB，先备份配置并点击「读取校准」保存校准数据。
2. 关机后按住 PTT 开机进入 DFU，点击「选择设备并刷写」。确认机型为标准版 UV-K1。完成后松开 PTT，正常开机，点「读取固件版本（正常开机）」确认是 Mooi K1 0.5.7。
3. 打开[只更新 Pager TX 1.2](https://iittu.github.io/uvk1-Mooi/?v=0.5.7&apps=pager_tx#apps)，点击「仅安装所选 App」，按手台提示授权，等待读回校验。无须卸载旧版。更新同名的 1.1 版时工作台先备份原槽，保留传呼号、速率和极性。
4. 在「MENU → 应用 → Apps → Pager TX」按 `MENU` 核对传呼号。若拼音或汉字不全，先在工作台「检查并更新字库」。

## 中文发给哪种设备

按 `*` 选到「BP机」，用拼音或按 `0` 选短语。没有拼音候选字时，按 `1` 在以下三种格式之间循环。切换保留草稿，选字过程中 `1` 仍用于选字。按 `PTT` 预览时检查顶部的格式，按 `EXIT` 可返回修改。重新打开 App 默认回到「BP机」格式。

| 对方设备 | 屏幕显示 | 编码 |
| --- | --- | --- |
| 摩托罗拉 ADVISOR 等中文传呼机 | BP机 | 功能码 2，不加前缀 |
| K5 LOSEHU133 或需要功能码 3 的接收端 | K5 | 功能码 3，不加前缀 |
| Olafi、TonTo、Mooi 的 BB Pager RX 1.0 或 1.1 | 配对 | 功能码 2，保留旧版 `~` 前缀 |

汉字按 GB2312 双字节编码，每个字节发送低 7 位。旧版中文模式在正文前添加了一个配对标记，部分汉显机把它当成第一个汉字的一半，后面的字就会错位。新版只在「配对」中保留该标记。三种格式的编码已通过 ARM 模拟验证，ADVISOR 实机显示仍待联测。

## 接收中文传呼

[单独安装 BB Pager RX 1.1](https://iittu.github.io/uvk1-Mooi/?v=0.5.7&apps=pager_rx#apps)。保持接收 App 在前台。K5 发来的无标记中文若显示成英文或符号，可按 `1` 切换当前消息的中英文解码。

## Pager TX 单次发射确认

仅在获准的频率、地点、设备和业务范围内使用。接收机支持某频点或在手台上按下确认键，都不能代替发射许可。应用读取当前信道的实际发射频率，使用异频或中继设置时请核对屏幕顶部的数字。

| 频率（MHz） | 预览后的操作 |
| --- | --- |
| 144 至不足 148、430 至不足 440 | 松开后再按一次 `PTT` |
| 137.025–143.99999、148–155.975、163.500–173.975、440–449.975 | 显示「有授权按MENU」。已有相应授权时按 `MENU`，看到「按PTT单发」再按 `PTT` |
| 其余频率 | 显示「保护频段禁发」。包括航空话音、水上遇险和 406 MHz 遇险信标等频段 |

每次从第一次按 `PTT` 预览起计时 10 秒。退出、超时、换频或发射尝试结束后都需要重新确认。确认不写入设置，不影响其他 App 或语音通话。扩展范围采用保守的技术边界，不能据此判断某地区的频率用途。非默认 F Lock 仍须允许该频点。电量异常、非 FM、串口正在配置或触发忙信道锁时会显示「发射受限」。

## 传呼机安装和使用

[在线安装 Pager TX 和 BB Pager RX](https://iittu.github.io/uvk1-Mooi/?v=0.5.7&apps=pager#apps) · [按键和消息格式](https://github.com/iittu/uvk10pro-Olafi-firmware/blob/main/docs/pager.md)

标准版 UV-K1 需要先更新 0.5.7 主固件。请先在正常开机时读取并保存校准备份。关机后按住 PTT 开机进入 DFU，点击「选择设备并刷写」。刷完松开 PTT，正常开机。连接 USB，点「仅安装所选 App」，按手台提示授权。两款可单独选装，原有完整字库可复用。中文输入建议安装完整字库。

1. 两台手台选择获准使用的同频 FM 宽带直通信道。进入「MENU → 应用 → Apps」。收方打开 BB Pager RX，按 0 设置传呼号，MENU 保存，保持前台运行。
2. 发方打开 Pager TX，按 MENU 输入相同号码并保存。默认号码 1234567。按 ✱ 切换数字、英文、中文和响铃，中文按 0 选短语，方向键切换，MENU 插入。按 PTT 预览，按屏幕提示在 10 秒内确认发送。EXIT 取消。
3. 收方按 MENU 已读、方向键翻阅、✱ 静音、F 后按 MENU 清空。最近 10 条只存内存，退出或换号清空。传呼为明文，无送达回执。手台之间发送中文请选择「配对」。已通过 ARM 软件回环和浏览器模拟安装读回，跨机型射频互通尚待实测。

## 0.5.0 · APRS 设置与报文历史

* 进入「MENU → 定位 → APRS」。按 1 输入本机呼号，MENU 保存。首次按 2 绑定当前主频并开启监听。以后按 2 暂停或恢复监听和信标，保留原频率和周期。状态栏 A 为监听，B 为定时信标，! 为新报文。
* 按 8 将绑定频率改为当前 FM 主频。换频后定时周期归零，在新频率上需重新启用。开机保留 A/B 原有频率及双守顺序，只有轮询到绑定频率时才收发 APRS。
* 按 3 打开历史，左右键翻看最近 32 条报文，最新一条为 1。按 4 带入当前发件人的呼号和 SSID，MENU 确认，输入正文后 MENU 发送。编辑时新来的报文不会换掉收件人。EXIT 逐级返回。在 APRS 主页直接按 4 仍然回复最新报文。
* 数字键连按选字母，✱ 切换大小写或数字，左右移光标，F 删除。正文最多 67 字节。发送使用直达路径、源 SSID 0。TX OK 仅表示本机发完。
* 按 6 在实时 GPS 和 MEM 之间切换。选择 MEM 时复制外置 APRS TX 中的固定位置，后续即使移除 App 也会保留。要更新坐标，修改后切回 GPS 再选 MEM。实时 GPS 需开启「GPS 后台」并取得新定位，失锁不使用旧位置。按 7 发一次，按 5 输入 5–3600 秒并用 MENU 确认，输入 0 关闭。
* 0.4.0 的常驻设置只在内存中，升级后需设置一次。0.5.0 保存呼号、绑定频率、监听开关、坐标来源、MEM 坐标和信标周期。开机或重新开启监听后，等满一个周期再尝试发送。信道忙、异频、低电量或正在使用串口配置时不发。PTT 可抢占数据发送。单射频在休眠、发射或值守另一频率时可能漏包。
* 常驻接收和外置 APRS RX、GeoNav 交给固件的有效 AX.25 报文共用历史，每条最多保存 80 个可显示字符。外置 App 原有的导航会话保持独立。报文可能包含位置和呼号，仅保存在手台本地。历史显示最近 32 条，旧数据随扇区轮换回收。
* 设置和历史分别在外置 NOR 的 0x88000–0x8BFFF、0x8C000–0x8FFFF 追加写入，校验并读回。已有其他用途的扇区会跳过。SAVE ERR 表示本次设置未能确认写入，LOG ERR 表示历史读写失败。启动时恢复最近一份校验有效的设置。
* 基础字形 1,003 个，完整字库可复用。双守、按键和屏幕图均为 ARM 回放，未测实机续航、射频时延或空口成功率。

![常驻 APRS](web/images/mooi-resident.png) ![历史报文](web/images/mooi-history.png) ![快捷回复](web/images/mooi-reply.png)

## 主页与外置应用

* 单守使用独立全屏布局，显示当前信道名、实际频率和参数。双守固定上 A 下 B，Fn+2 交换屏幕内容，底层信道和 VFO 标识保持不变。长按 3 和 Fn+3 仍切换 VFO 与信道。
* 13 个分类共 60 项。定位分类包含位置、GPS 后台、APRS RX、APRS Edit 与 APRS。应用列表可预览安装数。原有全局菜单数字编号不变。
* 正常开机点击网页「更新 APRS 与导航」，配套安装 APRS RX 1.8 和 GeoNav 0.8。按 0 选自动、MEM、GPS。自动模式优先实时定位，手动模式等待指定来源。固定位置由 APRS Edit 和 APRS TX 单独设置。信标配置不会被导航选择改写。
* 收到位置后按 MENU 导航，按 3 打开多人罗盘，按 1 切换编号列表，左右切换追踪对象。最多保留 5 个不同呼号，重复位置只更新时间和坐标。Mic-E 模糊位置用区域中心估算并标记 ~。退出整条应用链后清空记录。
* 多人导航继续使用外置应用。K1 不含 K10 蓝牙及手机定位。GPS 后台仅控制内接模块。旧版完整字库可以继续使用。屏幕图来自 ARM 回放。

![单守](web/images/mooi-name.png) ![双守](web/images/losehu-home.png) ![多人罗盘](web/images/mooi-team.png) ![呼号表](web/images/mooi-roster.png)

## 工程来源

在空目录导入 [LoseHu 49222a9](https://github.com/losehu/uv-k5-firmware-custom/tree/49222a9f431a006dfaaaa665b839e4953b1a1882) 的应用代码。提交 473207c 是导入点，UPSTREAM 记录完整版本。App/ui/main.c 对齐 Olafi 单守、双守显示，保留 K1 按键和收发逻辑。DP32G030 启动文件、寄存器、编译脚本和旧构建产物不进入 K1 镜像。

* K1 平台使用 F4HWN v4.3.2 的 Core、Drivers 和 Middlewares，复用 Mooi 0.1.11 的 PY32F071 适配、存储映射、按键、双守调度、字库和 USB 保护逻辑。应用向量表从 0x08002800 开始，上限 118 KiB。校准区 0x010000 禁止普通配置写入。
* [F4HWN v7.0.0](https://github.com/armel/uv-k1-k5v3-firmware-custom/tree/2e7f5a1b9349c5dcaf8d68315204d80c4c3382b9/archive/apps/v7.0.0) 的 31 个原包与 resources/f4-v7.json 一一对应。应用加载器在 App/app/packages.c，外部接口在 App/app/native.c。旧秒表、信号表、按键演示入口已清理。
* [Olafi](https://github.com/iittu/uvk10pro-Olafi-firmware/tree/e159f88df76ecf35dd1019657b10d0273f67caf1) 的 NMEA 和定位接口移植到 App/app/gps.c。K1 专用驱动在 App/driver/gps.c。保留分类菜单、中文信道名和短信拼音输入。更多来源见 NOTICE。
* 本地回退点为 3214eb7。发布站点只更新刷机页、固件和校验文件。

## 刷写与应用

1. 使用桌面 Chrome 或 Edge。建议先在正常开机模式用「读取校准」保存双读校准备份。工作台按 [F4HWN UV Studio](https://armel.github.io/uvstudio/) 的 7.00.07 下限识别 UV-K1 的 7.xx.xx 引导版本。早于 7.00.07、其他主版本及无法识别的广播会被拒绝。引导号可能由多款机器共用，刷写前需核对机身型号。
2. 关机，按住 PTT 开机进入 DFU，可点「仅读取引导版本（DFU）」被动查看广播，或直接点击「选择设备并刷写」。三次握手都要匹配设备标识和完整引导版本。完成后松开 PTT 正常开机。升级无须恢复出厂设置。长按 3 或 Fn+3 切换信道和 VFO。
3. 使用「检查并更新字库」校验完整资源。已安装的兼容字库直接复用。完整字库含 6,763 个字形、399 个读音、7,181 个候选条目。
4. 目录共 85 项，可安装 64 项，21 项缺少所需硬件或服务。F4 标签是 64 项中的子集。勾选应用后点击「仅安装所选 App」，从「MENU → 应用 → Apps」运行。可导入与本版支持清单匹配的 FAP1 .app，核对 CRC、ABI、入口、长度与加载地址。45 个槽从 0x102000 开始，每槽 8 KiB，启动时使用 4 KiB RAM 运行应用。无预装包时列表提示通过 USB 安装。
   从 0.2.1 起，优先更新同名 App、使用空槽，再回收其他固件遗留或损坏的槽位。覆盖前将本批非空目标各读两遍，在浏览器 IndexedDB 保存并读回验证 ZIP，同时发起下载。ZIP 包含每槽原始 8192 字节及地址、SHA-256 清单，可能含位置和呼号。同一浏览器可在「管理已装 App」重新下载。清除网站数据会删除本地记录。备份不含旧主固件。固件在擦除前再次比对整槽 CRC32，擦除后检查两个扇区，每块写完立即读回，不一致时清除写缓存并重试一次。其他有效 App、信道、校准不参与迁移。
5. 配置受保护时分别确认「USB App + Font」和「USB Startup」。30 秒内短按 MENU 同意，EXIT 取消。开机图和文字校验成功后只更新显示模式，重启查看。不会获得配置或校准写权限。

## 内接 GPS

依据 BG1JST 《泉盛 UV-K1 内接 GPS 模块》v1.2 和随附说明，目标是 ATGM336H-5N 的 NMEA 输出。PB11 高电平使能电源开关，PA15 复用 AF1 接 USART2_RX，9600 8N1，DMA1 通道 2 循环接收。没有模块发送线、K10 的蓝牙或手机定位接口。USB CDC 与 GPS 独立。

| 操作 | 表现 |
| --- | --- |
| MENU → 定位 → 位置 | 默认临时供电，显示经纬度、海拔和卫星数。坐标采用度分格式。 |
| 左右键 | 切换 UTC、日期、有效 RMC/GGA 报文数、搜星时间或首次定位用时。 |
| 短按星号 | 切换后台定位，设置存于 0x5F000。后台关闭时退出页面即关闭供电。无模块的手台默认关闭。 |
| 状态栏 | 问号表示正在等待数据或搜星，G 表示有有效定位。无效定位立即撤销，连续 15 秒无新定位也会过期。 |
| GeoNav、APRS TX | 开启后台后优先使用实时坐标，失去定位后可使用已保存的固定坐标。不会因开启 GPS 自动发射，实时位置不覆盖原固定坐标。 |

![定位回放](web/images/losehu-gps.png) ![详情回放](web/images/losehu-gps-details.png)

截图来自 ARM 回放，使用合成 NMEA 数据。当前版本尚未在加装模块的 K1 上验证实际供电、定位、射频干扰、USB 时序或续航。

## 构建和回放

使用 Arm GNU Toolchain 13.3.Rel1、CMake、Ninja、Python 3 和 Node.js。将工具链加入 PATH 或设置 ARM_GCC_BIN。ARM 回放依赖 Unicorn 和 pyelftools。网页回放使用 Playwright Core 与 Chrome，可通过 PLAYWRIGHT_CORE、CHROME_BIN 和 MOOI_WEB_URL 指定环境。

~~~sh
python3 tools/losehu_resources.py
./build.sh
node --test tests/protocol.mjs
cc -std=gnu2x -IApp tests/apps.c App/app/packages.c -o build/test-apps
build/test-apps web/apps/*.app
cc -std=gnu2x -IApp tests/storage.c App/driver/eeprom_compat.c App/driver/crc.c App/font.c App/dcs.c -o build/test-storage
build/test-storage
cc -std=gnu2x -IApp tests/aprs_store.c App/app/aprs_store.c App/driver/crc.c -o build/test-aprs && build/test-aprs
cc -std=gnu2x -IApp tests/keyboard.c -o build/test-keys && build/test-keys
cc -std=gnu2x -DENABLE_VOX -IApp tests/vox.c App/app/vox.c -o build/test-vox && build/test-vox
python3 tests/k1_ui_arm.py
K1_FULL_FONT=1 python3 tests/k1_ui_arm.py
node tests/browser.cjs
(cd dist && shasum -a 256 -c SHA256SUMS)
~~~

串口回放验证 GPS 寄存器、分片和环形缓冲区、校验错误、失锁与过期、南西半球和实时坐标优先级。APRS 测试通过解码仿真音调校验 AX.25 帧。按键、收发和安装流程均使用模拟硬件。
