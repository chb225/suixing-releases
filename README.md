# 随行

随行是本人为学习研究维护的 Android 软件。

## 免责声明

- 本软件仅供本人学习研究使用。如已下载，请在下载后 **24 小时内删除安装包**。已安装的，请一并卸载。**请优先使用官方 App。**
- 其他人自行下载、安装或使用本软件，属于使用者的个人行为，使用风险由使用者自行承担。因使用者自身行为造成的损失，由使用者依法承担相应责任。本人依法应承担的责任及使用者的法定权利，仍按法律规定执行。
- 请仅在本人拥有或经车主明确授权的车辆上进行测试。涉及官方账号、接口或服务时，请遵守适用的服务条款及官方授权范围。请勿干扰相关软件或服务的正常运行。

## 学习与测试内容

- 蓝牙钥匙的手动上锁与解锁测试。
- 蓝牙信号观测与诊断记录。

## 原理学习

| 方式 | 谁发起，车怎么确认 |
| --- | --- |
| 原厂钥匙＋微动 | 人按门把手，车先收到按键动作，再确认感应区内有有效智能钥匙，最后根据锁态和车门条件执行。传统无钥匙进入常用低频唤醒钥匙，再由钥匙无线应答。[官方车主手册](https://www.byd.com/material/domestic-official/user-manual/other/%E6%B1%89L%20DM%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8C260421.pdf) · [Microchip 无钥匙进入参考设计](https://onlinedocs.microchip.com/oxy/GUID-BAA8542B-0F40-4D9C-830C-561D4001CB62-en-US-2/GUID-B911342E-D68F-4E22-BF14-9EF0CFABB035.html) |
| 原厂钥匙按键 | 人按钥匙上的解锁或上锁键，钥匙主动发无线遥控请求，车辆验证后执行。和上一种可以用同一把钥匙，发起动作的位置不同。[官方车主手册](https://www.byd.com/material/domestic-official/user-manual/other/%E6%B1%89L%20DM%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8C260421.pdf) |
| 手机蓝牙钥匙 | 授权后的手机在近距离通过蓝牙向车发送控锁请求。部分车型另有 BLE 无感数字钥匙，车可以用手机作为附近的有效钥匙，并响应把手微动。《大汉 EV 用户手册》明确写了按把手解锁和上锁。[《大汉 EV 用户手册》](https://www.byd.com/material/__CN/domestic-official/user-manual/dynasty/%E5%A4%A7%E6%B1%89EV%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8C261026.pdf) |
| NFC 钥匙 | 把已开通的手机或支持的卡片贴近车身读卡区，车在本地验证钥匙。开通需要联网，开通后日常刷钥匙可以离线。[官方 NFC 使用手册](https://profilesys.bydauto.com.cn/dilinkapp/apps/NFC/pad-help.html) |
| 云端解锁 | 手机经互联网把请求交给 官方云服务，云端再联系在线车辆。手机和车可以相距很远，执行和车况回传各有自己的时间。[官方 App 用户协议](https://profilesys.bydauto.com.cn/ocean/h5/app/agreement/2023-5-23.html) |

## 参考项目

- 近场控车和走近解锁的功能参考。[Qcby 的项目](https://github.com/Qcby/Bydkz)
- Android 蓝牙连接、信号校准和远近判断的设计参考。[VitalyArt 的项目](https://github.com/VitalyArt/BYD-Keyless)
- 蓝牙自动控锁和云端回退的流程对照。[PoorGrammerA 的项目](https://github.com/PoorGrammerA/BydBleAutoLock)
- 中国区车辆状态和云端数据字段的参考。[lejw0925 的项目](https://github.com/lejw0925/byd-China)
- 车况在 Home Assistant 中的接入和更新方式参考。[jkaberg 的项目](https://github.com/jkaberg/hass-byd-vehicle)
- 车机遥测经 MQTT 接入 Home Assistant 的参考。[freddycs 的项目](https://github.com/freddycs/byd_car_mqtt)
- Atto 3 电量、续航和充电状态的车载监测参考。[OVMS 的 Atto 3 文档](https://github.com/openvehicles/Open-Vehicle-Monitoring-System-3/blob/master/vehicle/OVMS.V3/components/vehicle_byd_atto3/docs/index.rst)
- Android 低功耗蓝牙的连接、操作队列、信号强度读取和超时处理参考。[Nordic Android BLE Library](https://github.com/nordicsemi/Android-BLE-Library)

## 下载与更新记录

**随行 V2.7.6（1168）**　改进用车记录筛选、日期选择和启动重试。Android 14 至 17 模拟器的安装、覆盖升级和离线回归已通过。正常授权后，正式签名应用内日历的边缘返回手势和三键返回尚未验证。 [GitHub 下载](https://github.com/chb225/suixing-releases/releases/tag/v2.7.6) · [Gitee 下载](https://gitee.com/shu_hua/suixing/releases/tag/v2.7.6)

- [GitHub 发行版](https://github.com/chb225/suixing-releases/releases)
- [Gitee 发行版](https://gitee.com/shu_hua/suixing/releases)
- [更新日志](CHANGELOG.md)
