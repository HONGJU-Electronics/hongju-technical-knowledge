# Mechanical contact bounce in metal pushbuttons

HONGJU Electronics · v0.3.0 · Published

## Technical note

A mechanical contact can open and close repeatedly for a short period before settling, so one physical press may create multiple electrical transitions. The actual waveform belongs to the switch-and-circuit combination. No general debounce interval is assigned to a HONGJU model here.

## 中文摘要

机械触点在稳定前可能短暂反复接通和断开，因此一次物理按压可能产生多次电平变化。实际波形属于开关与电路的组合特性。本条不为任何宏聚型号设定通用防抖时间。

## Evidence-based facts and engineering guidance / 技术事实与工程建议

**Verified technical explanation / 已核技术说明**

- English｜A mechanical pushbutton contact may briefly open and close repeatedly before settling, so one press can produce multiple electrical transitions at the input.
- 中文｜机械按钮触点在稳定前可能短暂地反复接通和断开，使一次按压在输入端表现为多次电平变化。
- Scope｜Check the waveform of the actual switch and circuit. The article's anecdote and timing were excluded, and no model is assigned a debounce interval.
- 限定｜应核对实际开关和电路的波形。样本排除了原文中的个案及时间描述，不给任一型号设定防抖时间。

## Q&A / 问答

**Why might a controller detect multiple transitions from one mechanical press?**

One mechanical press can produce multiple electrical transitions because the contacts may bounce before settling. Check the waveform of the actual switch-and-circuit combination. No universal debounce interval or model rating is assigned here.

**为什么控制器可能把一次机械按压识别成多次变化？**

一次机械按压可能产生多次电平变化，因为触点在稳定前可能发生抖动。应检查实际开关与电路的波形。本条不设定通用防抖时间或型号额定值。

## Sources and evidence / 来源及证据

- **metal-pushbutton-contact-bounce-s1** · Mechanical Debounce: The Hidden Challenge Behind Every Click · [Optimization of Debounce Design and Reliability in Metal Pushbutton Switches](https://en.dghongju.com/Optimization-of-Debounce-Design-and-Reliability-in-Metal-Pushbutton-Switches.html)

Evidence applies to the cited passages. / 核验范围为引用段落。

**Category reference / 同类产品资料** PB-01-MM-G · S04 v0.2.0 · [官方中文页](https://www.hongju.com/Products/PB-01-MM-G.html) · [Official English page](https://en.dghongju.com/PB-01-MM-G.html)
