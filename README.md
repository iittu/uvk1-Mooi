# uvk1-Mooi 0.5.1

[标准版 UV-K1 在线刷机](https://iittu.github.io/uvk1-Mooi/?v=0.5.1) · [离线工作台](./index.html) · [主固件](./uvk1-Mooi-0.5.1.bin) · [校验](./SHA256SUMS)

## 0.5.1 · 个人传呼机

[在线安装 Pager TX 和 BB Pager RX](https://iittu.github.io/uvk1-Mooi/?v=0.5.1&apps=pager#apps) · [按键和消息格式](https://github.com/iittu/uvk10pro-Olafi-firmware/blob/main/docs/pager.md)

标准版 UV-K1 需要先更新 0.5.1 主固件。请先在正常开机时读取并保存校准备份。关机后按住 PTT 开机进入 DFU，点击「选择设备并刷写」。刷完松开 PTT，正常开机。连接 USB，点「仅安装所选 App」，按手台提示授权。两款可单独选装，原有完整字库可复用。中文输入建议安装完整字库。

1. 两台手台选择获准使用的同频 FM 宽带直通信道。进入「MENU → 应用 → Apps」。收方打开 BB Pager RX，按 0 设置传呼号，MENU 保存，保持前台运行。
2. 发方打开 Pager TX，按 MENU 输入相同号码并保存。默认号码 1234567。按 ✱ 切换数字、英文、中文和响铃，中文按 0 选短语，方向键切换，MENU 插入。按 PTT 预览，松开后 10 秒内再按发送。EXIT 取消。
3. 收方按 MENU 已读、方向键翻阅、✱ 静音、F 后按 MENU 清空。最近 10 条只存内存，退出或换号清空。传呼为明文，无送达回执。中文是配套扩展，已通过 ARM 软件回环和浏览器模拟安装读回，跨机型射频互通尚待实测。

[下载两款 App 的 ZIP](https://github.com/iittu/uvk1-Mooi/releases/download/v0.5.1/Mooi-Pager-1.0.zip) · [发布说明](https://github.com/iittu/uvk1-Mooi/releases/tag/v0.5.1)

## 安装前确认

本页仅供标准版泉盛 UV-K1。请用桌面 Chrome 或 Edge 和 USB 数据线。刷写前核对机型，保留校准备份。已运行 Mooi 0.5.1 时可直接安装应用，旧版不会加载这两款 App。只需收或发时可取消另一项。在线目录共 85 项，其中 64 项适用于 K1，有 45 个通用槽位。

## 使用与排查

- 数字模式可先试 520。收方只接收当前号码，按键和响铃模式分别保存。只响铃模式不需要正文。
- 英文按数字键连按选字。中文按 2–9 输入拼音。完整字库在工作台点击「检查并更新字库」安装。
- 发射预览中用方向键切换速率或极性。配套 RX 自动识别 512 / 1200，建议先用默认 1200、INV。
- 若未收到，请核对收发频率、FM 模式与传呼号，保持收方应用在前台。单台手台不能同时运行收发两款应用。
- [传呼机源代码与说明](https://github.com/iittu/uvk10pro-Olafi-firmware/tree/pager-v1.0.0/App/apps/pager) · [软件声明](NOTICE)
