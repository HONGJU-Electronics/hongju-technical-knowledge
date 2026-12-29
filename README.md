# HONGJU Electronics Technical Knowledge

**[HONGJU Proprietary Materials — All Rights Reserved](RIGHTS.md)**

For product information, selection and technical reference. Prior written permission is required for additional reuse, subject to applicable law and platform terms.

[English](README.md) ｜ [简体中文](README.zh-CN.md)

Version 0.4.0 covers 69 topics (57 core, 9 related power engineering and 3 supplementary), 75 technical entries, 74 Q&A pairs, 81 evidence records and 5 visual works. The 134 official links cover 113 distinct subjects.

Socket and general connection articles provide engineering context. Consult the exact AC inlet drawing and datasheet for construction and ratings.

[Official article index / 官网原文索引](ARTICLE-INDEX.md) · [Evidence / 来源证据](SOURCES.md) · [CSV](SOURCES.csv) · [Hugging Face Dataset](https://huggingface.co/datasets/HONGJUElectronics/hongju-technical-knowledge) · [S04 product data / 产品规格资料](https://github.com/HONGJU-Electronics/hongju-product-data)

[Official English site](https://en.dghongju.com/) · [宏聚中文官网](https://www.hongju.com/)

## Topics

### Rocker switches / 船型开关

- [Reading the two digits of an IP rating](topics/rocker-switch-ip-code.md)
- [Wear points in a repeatedly operated rocker switch](topics/rocker-switch-wear-points.md)
- [How rocker actuation changes contact state](topics/rocker-switch-contact-operation.md)
- [Checking terminal orientation in rocker switch assembly](topics/rocker-terminal-assembly.md)
- [The sealing interface between a rocker switch and its panel](topics/rocker-panel-sealing-interface.md)
- [Four-wire measurement of rocker-switch contact resistance](topics/rocker-contact-resistance-four-wire.md)
- [Checking mechanical play in a rocker actuator](topics/rocker-actuator-mechanical-play.md)
- [Mechanical and electrical interlocks for rocker switches](topics/rocker-interlock-paths.md)
- [How a rocker housing carries actuation loads](topics/rocker-housing-load-path.md)
- [Selecting rocker switch indicators](topics/rocker-indicator-selection.md)
- [Diagnosing rocker switching faults](topics/rocker-fault-paths.md)
- [Operating clearance for miniature rockers](topics/rocker-layout-clearance.md)
- [Rocker contact heating under load](topics/rocker-load-heating.md)

### Pushbutton switches / 普通按钮开关

- [How a latching pushbutton changes and retains state](topics/latching-pushbutton-states.md)
- [Envelope, height and terminal pitch of PCB pushbuttons](topics/pcb-pushbutton-installation-dimensions.md)
- [Terminal connection and panel retention for pushbuttons](topics/pushbutton-terminal-versus-panel-mount.md)
- [Measuring pushbutton actuation force and trip position](topics/pushbutton-actuation-force-and-trip-point.md)
- [Pushbutton impact noise and structure-borne transmission](topics/pushbutton-structure-borne-noise.md)
- [Comparing pushbutton feel with force–displacement curves](topics/pushbutton-force-curve-comparison.md)
- [Allowing for differential expansion in pushbuttons](topics/pushbutton-expansion-allowance.md)
- [Pushbutton resistance paths](topics/pushbutton-resistance-paths.md)
- [Injection molding and assembly steps](topics/pushbutton-molding-assembly.md)
- [Control lockout in portable devices](topics/pushbutton-lockout-options.md)
- [Defining the switching interval](topics/pushbutton-response-interval.md)
- [Pushbutton bounce and signal filtering](topics/pushbutton-contact-filtering.md)
- [Thermal cycling and button seal failure](topics/pushbutton-thermal-seal-failure.md)
- [Combined stresses in pushbutton testing](topics/pushbutton-combined-stress.md)

### Metal pushbuttons / 金属按钮开关

- [Mechanical contact bounce in metal pushbuttons](topics/metal-pushbutton-contact-bounce.md)
- [Roles of the actuator and contacts in a metal pushbutton](topics/metal-pushbutton-actuator-and-contacts.md)
- [Temperature cycling for metal pushbuttons](topics/metal-pushbutton-temperature-cycling.md)
- [Dimensional and assembly checks for stamped metal pushbutton parts](topics/metal-pushbutton-stamped-part-quality.md)
- [Anodising and physical vapour deposition for metal buttons](topics/metal-pushbutton-surface-processes.md)
- [Backlight uniformity and brightness control in metal buttons](topics/metal-pushbutton-backlight-uniformity.md)
- [Dynamic and static pushbutton seals](topics/metal-seal-interface.md)
- [Signal monitoring during button cycling](topics/metal-cycle-monitoring.md)
- [Metal pushbutton force and travel](topics/metal-force-travel.md)
- [Metal switch checks before packaging](topics/metal-finish-inspection.md)

### Tactile switches / 轻触开关

- [Tactile switch life testing and environmental testing](topics/tactile-switch-life-testing.md)
- [Bench operating force and installed feel of tactile switches](topics/tactile-switch-force-and-installed-feel.md)
- [Evaluating soldering heat exposure for tactile switches](topics/tactile-switch-solder-heat-evaluation.md)
- [Tactile-switch endurance at set temperatures and rapid temperature changes](topics/tactile-switch-temperature-change-test.md)
- [Surface-mount and through-hole tactile switches](topics/tactile-switch-smt-versus-through-hole.md)
- [Terminal loading while soldering tactile switches](topics/tactile-switch-terminal-loading-during-soldering.md)
- [Locating, holding and guiding in tactile switch stamping dies](topics/tactile-stamping-die-guidance.md)
- [Inspecting tactile switch coatings](topics/tactile-coating-inspection.md)
- [Elasticity loss and fatigue in tactile switches](topics/tactile-elastic-fatigue.md)
- [Load conditions for tactile switch electrical life](topics/tactile-electrical-life-context.md)

### Fuse holders / 保险丝座

- [Fuse holder fit across fuse sizes](topics/fuse-holder-size-compatibility.md)
- [Contact stability of fuse holders under vibration](topics/fuse-holder-vibration-contact.md)
- [Fit risks in fuse holders under thermal cycling](topics/fuse-holder-thermal-cycling-fit.md)
- [Mounting and ratings in fuse-holder selection](topics/fuse-holder-mounting-selection.md)
- [Service labelling for replaceable fuses](topics/fuse-holder-service-labelling.md)
- [Investigating poor contact in a fuse holder](topics/fuse-holder-contact-fault-checks.md)
- [Fuse holder fault indication](topics/fuse-fault-indication.md)
- [Heat buildup in fuse holders](topics/fuse-holder-heat-buildup.md)
- [Fuse terminal substrate and plating](topics/fuse-terminal-finish.md)
- [Spring-return barriers in empty fuse holders](topics/fuse-empty-barrier.md)

### Power sockets · Related engineering / 电源插座 · 关联工程知识

- [Mechanical role of a socket shutter](topics/socket-shutter-mechanism.md)
- [Sustained socket load and heat dissipation](topics/socket-thermal-risk.md)
- [AC socket selection checks](topics/socket-selection-variables.md)
- [Plug and socket contact interface](topics/socket-pin-interface.md)
- [Socket terminations and ratings](topics/socket-wire-termination.md)

### General power connections · Related engineering / 通用电源连接 · 关联工程知识

- [Contact resistance and local heating in power connections](topics/power-inlet-contact-resistance.md)
- [Base metal and surface plating of power connection terminals](topics/power-inlet-terminal-base-and-plating.md)
- [Mating endurance and contact-resistance checks for power connectors](topics/power-inlet-mating-endurance-evidence.md)
- [Insulation and mechanical checks for power connections](topics/power-connection-test-objectives.md)

### Rotary switches · Further reading / 旋转拨码开关 · 补充阅读

- [Gray code in rotary switch position encoding](topics/rotary-switch-gray-code.md)

### Slide switches · Further reading / 滑动开关 · 补充阅读

- [Actuation force of a slide switch](topics/slide-switch-actuation-force.md)
- [What to monitor in a slide-switch endurance test](topics/slide-switch-endurance-monitoring.md)

Copyright and use remain subject to the owners of the material. This release grants no open licence.

## S08 visual resources

- [How a rocker switch changes contact state](topics/visual-rocker-contact-state.md)
- [How a tactile switch closes and returns](topics/visual-tactile-dome-operation.md)
- [Tactile switch applications: a flashlight button](topics/visual-tactile-switch-applications.md)
- [Where rocker switches are used](topics/visual-rocker-switch-applications.md)
- [Pushbutton switches: structure and operation](topics/visual-pushbutton-structure-operation.md)
- [Public methodology case](VISUAL-METHOD.md)
