# 宏聚电子技术知识资源中心

**宏聚专有资料｜保留所有权利** · [HONGJU Proprietary Materials — All Rights Reserved](RIGHTS.md)

供产品信息查阅、选型和技术参考。除适用法律或平台协议允许的情形外，其他再利用须事先取得书面授权。

[English](README.md) ｜ [简体中文](README.zh-CN.md)

v0.4.0 收录 69 个主题（其中核心产品 57 个、关联电源工程 9 个、补充主题 3 个）、75 条技术条目、74 组问答、81 条证据和 5 组视觉作品。官网原文 134 个入口，按同题去重为 113 组。

电源插座和通用连接知识仅供工程参考。AC 电源输入座的结构与性能以对应型号的原厂图纸及规格书为准。

[Official article index / 官网原文索引](ARTICLE-INDEX.zh-CN.md) · [Evidence / 来源证据](SOURCES.md) · [CSV](SOURCES.csv) · [Hugging Face Dataset](https://huggingface.co/datasets/HONGJUElectronics/hongju-technical-knowledge) · [S04 product data / 产品规格资料](https://github.com/HONGJU-Electronics/hongju-product-data)

[Official English site](https://en.dghongju.com/) · [宏聚中文官网](https://www.hongju.com/)

## 技术主题

### Rocker switches / 船型开关

- [怎样读船型开关资料里的 IP 等级](topics/rocker-switch-ip-code.md)
- [频繁操作时船型开关的磨损部位](topics/rocker-switch-wear-points.md)
- [船型开关的翘板动作如何改变触点状态](topics/rocker-switch-contact-operation.md)
- [船型开关装配中怎样识别端子反插](topics/rocker-terminal-assembly.md)
- [船型开关与面板之间的密封界面](topics/rocker-panel-sealing-interface.md)
- [船型开关接触电阻的四线测量](topics/rocker-contact-resistance-four-wire.md)
- [船型开关操作件机械游隙的检查](topics/rocker-actuator-mechanical-play.md)
- [船型开关的机械联锁与电气联锁](topics/rocker-interlock-paths.md)
- [船型开关外壳怎样承受按压力](topics/rocker-housing-load-path.md)
- [船型开关指示灯选型](topics/rocker-indicator-selection.md)
- [船型开关切换异常的排查路径](topics/rocker-fault-paths.md)
- [微型船型开关的操作空间](topics/rocker-layout-clearance.md)
- [负载下的船型开关触点发热](topics/rocker-load-heating.md)

### Pushbutton switches / 普通按钮开关

- [自锁按钮如何切换并保持状态](topics/latching-pushbutton-states.md)
- [PCB 按钮开关的外形、高度与端子间距](topics/pcb-pushbutton-installation-dimensions.md)
- [按钮开关的端子连接与面板固定](topics/pushbutton-terminal-versus-panel-mount.md)
- [按钮开关的触发力与触发位置](topics/pushbutton-actuation-force-and-trip-point.md)
- [按钮冲击声与安装结构传声](topics/pushbutton-structure-borne-noise.md)
- [用力位移曲线比较按钮手感](topics/pushbutton-force-curve-comparison.md)
- [按钮开关怎样预留热膨胀空间](topics/pushbutton-expansion-allowance.md)
- [按键开关的两类电阻测量路径](topics/pushbutton-resistance-paths.md)
- [注塑与装配步骤](topics/pushbutton-molding-assembly.md)
- [便携设备的操作锁定](topics/pushbutton-lockout-options.md)
- [按键响应时间的起止点](topics/pushbutton-response-interval.md)
- [按键接触抖动与信号过滤](topics/pushbutton-contact-filtering.md)
- [温度变化与按键密封失效](topics/pushbutton-thermal-seal-failure.md)
- [按键试验的组合应力](topics/pushbutton-combined-stress.md)

### Metal pushbuttons / 金属按钮开关

- [金属按钮的触点抖动](topics/metal-pushbutton-contact-bounce.md)
- [金属按钮开关的操作件与触点各起什么作用](topics/metal-pushbutton-actuator-and-contacts.md)
- [金属按钮开关的温度循环验证](topics/metal-pushbutton-temperature-cycling.md)
- [金属按钮冲压件的尺寸与装配检查](topics/metal-pushbutton-stamped-part-quality.md)
- [金属按钮外壳的阳极氧化与物理气相沉积](topics/metal-pushbutton-surface-processes.md)
- [金属按钮背光的均匀性与亮度控制](topics/metal-pushbutton-backlight-uniformity.md)
- [金属按键的动静密封](topics/metal-seal-interface.md)
- [按压循环中的信号监测](topics/metal-cycle-monitoring.md)
- [金属按钮触发力与行程](topics/metal-force-travel.md)
- [金属开关包装前检查](topics/metal-finish-inspection.md)

### Tactile switches / 轻触开关

- [轻触开关的循环寿命与环境试验](topics/tactile-switch-life-testing.md)
- [轻触开关的台架操作力与整机手感](topics/tactile-switch-force-and-installed-feel.md)
- [轻触开关耐焊热如何按实际工艺评估](topics/tactile-switch-solder-heat-evaluation.md)
- [轻触开关的恒温耐久与快速温变测试](topics/tactile-switch-temperature-change-test.md)
- [轻触开关的表面贴装与通孔安装](topics/tactile-switch-smt-versus-through-hole.md)
- [轻触开关焊接期间的端子受力](topics/tactile-switch-terminal-loading-during-soldering.md)
- [轻触开关冲压模具的定位、压料与导向](topics/tactile-stamping-die-guidance.md)
- [轻触开关涂层检查](topics/tactile-coating-inspection.md)
- [轻触开关弹性损失与疲劳](topics/tactile-elastic-fatigue.md)
- [轻触开关电气寿命的负载条件](topics/tactile-electrical-life-context.md)

### Fuse holders / 保险丝座

- [保险丝座怎样核对适配尺寸](topics/fuse-holder-size-compatibility.md)
- [保险丝座受振动时的接触稳定性](topics/fuse-holder-vibration-contact.md)
- [保险丝座在温度循环中的配合风险](topics/fuse-holder-thermal-cycling-fit.md)
- [保险丝座选型中的安装方式与额定条件](topics/fuse-holder-mounting-selection.md)
- [保险丝座的维护标识要写什么](topics/fuse-holder-service-labelling.md)
- [保险丝座接触不良的排查线索](topics/fuse-holder-contact-fault-checks.md)
- [保险丝座故障指示](topics/fuse-fault-indication.md)
- [保险丝座热积聚](topics/fuse-holder-heat-buildup.md)
- [保险丝座端子的基材与镀层](topics/fuse-terminal-finish.md)
- [空保险丝座的复位遮挡件](topics/fuse-empty-barrier.md)

### Power sockets · Related engineering / 电源插座 · 关联工程知识

- [插座保护门的机械作用](topics/socket-shutter-mechanism.md)
- [插座持续负载与散热](topics/socket-thermal-risk.md)
- [交流插座选型的核对项目](topics/socket-selection-variables.md)
- [插头与插座的导电界面](topics/socket-pin-interface.md)
- [插座端接与额定值](topics/socket-wire-termination.md)

### General power connections · Related engineering / 通用电源连接 · 关联工程知识

- [电源连接的接触电阻与局部温升](topics/power-inlet-contact-resistance.md)
- [电源连接端子的基材与表面镀层](topics/power-inlet-terminal-base-and-plating.md)
- [电源连接器插拔耐久与接触电阻复测](topics/power-inlet-mating-endurance-evidence.md)
- [电源连接件的绝缘与机械强度检查](topics/power-connection-test-objectives.md)

### Rotary switches · Further reading / 旋转拨码开关 · 补充阅读

- [旋转拨码开关的格雷编码](topics/rotary-switch-gray-code.md)

### Slide switches · Further reading / 滑动开关 · 补充阅读

- [滑动开关的触发力](topics/slide-switch-actuation-force.md)
- [滑动开关循环耐久试验的观测项](topics/slide-switch-endurance-monitoring.md)

资料权利归各原权利人，本发布版未授予开放许可。

## S08 视觉技术资源

- [船型开关如何改变触点状态](topics/visual-rocker-contact-state.zh-CN.md)
- [轻触开关如何接通并复位](topics/visual-tactile-dome-operation.zh-CN.md)
- [轻触开关的应用：手电筒按键](topics/visual-tactile-switch-applications.zh-CN.md)
- [船型开关用在哪些场景](topics/visual-rocker-switch-applications.zh-CN.md)
- [按键开关的结构与工作原理](topics/visual-pushbutton-structure-operation.zh-CN.md)
- [公开制作方法论案例](VISUAL-METHOD.zh-CN.md)
