# Mechanical contact bounce in metal pushbuttons

Official website source / 官网存量样本 · HONGJU Electronics · 0.1.0

## Technical note

机械按钮触点在稳定前可能短暂地反复接通和断开，使一次按压在输入端表现为多次电平变化。应核对实际开关和电路的波形。样本排除了原文中的个案及时间描述，不给任一型号设定防抖时间。

## 金属按钮的触点抖动

机械按钮触点在稳定前可能短暂地反复接通和断开，使一次按压在输入端表现为多次电平变化。应核对实际开关和电路的波形。样本排除了原文中的个案及时间描述，不给任一型号设定防抖时间。
## Related product data / 相关产品资料

Category reference / 同类资料参考 · PB-01-MM-G · [S04 v0.2.0](https://github.com/HONGJU-Electronics/hongju-product-data) · [English product page](https://en.dghongju.com/PB-01-MM-G.html) · [中文产品页](https://www.hongju.com/Products/PB-01-MM-G.html)


## Fact and Q&A / 事实与问答

Q / 问: Why might a controller detect multiple transitions from one mechanical press? / 为什么控制器可能把一次机械按压识别成多次变化？

A / 答: A mechanical pushbutton contact may briefly open and close repeatedly before settling, so one press can produce multiple electrical transitions at the input. / 机械按钮触点在稳定前可能短暂地反复接通和断开，使一次按压在输入端表现为多次电平变化。

## Sources and evidence / 来源及证据
- metal-pushbutton-contact-bounce-s1 · primary · Mechanical Debounce: The Hidden Challenge Behind Every Click · [Optimization of Debounce Design and Reliability in Metal Pushbutton Switches](https://en.dghongju.com/Optimization-of-Debounce-Design-and-Reliability-in-Metal-Pushbutton-Switches.html)

