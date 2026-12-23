# Gray code in rotary switch position encoding

HONGJU Electronics · v0.3.0 · Published

## Technical note

In a Gray-code sequence, adjacent positions differ by one bit. That property can reduce simultaneous bit changes at a transition, but the exact switch position table and the end-to-start transition still have to be checked. The code format alone does not establish debounce timing or immunity.

## 中文摘要

格雷码序列的相邻位置只有一位不同。这种特性可以减少切换时同时变化的位数，但仍需核对具体开关的位置编码表及首尾换位。编码形式本身不能确定防抖时间或抗干扰能力。

## Evidence-based facts and engineering guidance / 技术事实与工程建议

**Verified technical explanation / 已核技术说明**

- English｜Adjacent positions in a Gray code sequence differ by one bit.
- 中文｜格雷码序列中，相邻状态只有一位不同。
- Scope｜Check the exact part's position table, including any end-to-start transition. The code format alone does not establish bounce timing or immunity.
- 限定｜应核对具体型号的位置编码表，含可能的首尾换位。编码方式不能单独确定触点抖动时间或抗扰能力。

## Q&A / 问答

**How many bits differ between adjacent positions in a Gray code sequence?**

Adjacent Gray-code positions differ by one bit. Confirm that property in the exact position table, including any end-to-start transition. It does not by itself specify debounce time or signal immunity.

**格雷码序列中相邻位置有几位不同？**

格雷码相邻位置只有一位不同。应在准确位置编码表中确认这一点，并检查首尾换位。它本身不能规定防抖时间或信号抗扰能力。

## Sources and evidence / 来源及证据

- **rotary-switch-gray-code-s1** · 编码方式：二进制编码、格雷编码和 BCD 编码 · [旋转拨码开关的技术应用：接触技术、编码方式和防抖动技术](https://www.dghongju.com/newse/1046.html)

Evidence applies to the cited passages. / 核验范围为引用段落。
