# 供应链瓶颈猎手 — 主权AI（Sovereign AI）

**更新日期：2026-12-02**

> 核心理念：不问"AI 推荐什么股票"，问"如果主权AI继续扩张，哪一环会先不够用？"
> 超额收益不在第一层（GPU/HBM 已被充分定价），而在第二层、第三层的物理咽喉。

---

## 一、超级趋势确认

| 标准 | 验证 |
|------|------|
| 持续性 | ✅ 全球主权AI基础设施 2026 年约 800 亿美元 → 2036 年 3,912 亿（CAGR 17.2%），3-5 年确定性增长 |
| 物理性 | ✅ 需实际建数据中心、GPU 集群、电网、光互连，非软件升级 |
| 规模性 | ✅ 全球 AI 基础设施累计投资 31.6 万亿美元（PwC）；数据中心年 capex 2026 年约 8,000 亿美元 |
| 加速性 | ✅ 需求增速 > 供给扩产速度（变压器、InP、ABF 均供不应求） |

**核心驱动力**：各国出于数据主权/技术自主/国家安全，建设本国 AI 算力基础设施（"用本国数据、本国算力训练本国模型"）。

**已验证事件**：
1. 欧盟 InvestAI 目标 2,000 亿欧元；法国 1,090 亿欧元私有 AI 承诺
2. 阿联酋 1,480 亿美元、沙特 HUMAIN 超 1,000 亿美元、韩国部署 26 万+块 GPU、菲律宾 340 亿美元
3. MTN 追踪 42 国 195 个项目、总支出 9,336 亿美元，其中 73 个主权AI项目约 3,674 亿美元（欧洲占比 43% 最高）

**趋势确认：✅ 可追踪**

---

## 二、供应链物理拆解（Layer 0-4）

```
Layer 0（终端）：各国主权 AI 平台/政府云/国家算力基础设施
Layer 1（核心组件）：GPU/加速器、HBM、AI 服务器、数据中心  ⬆ 定价充分，alpha 有限
─────────────────────────────────────────────────────────
Layer 2（子组件/材料）——重点扫描区：
  ├─ 光互连：光模块、EML 激光器、InP 衬底
  ├─ 先进封装：ABF 载板、ABF 薄膜、CoWoS
  ├─ 电力连接：变压器、变电站、断路器、电缆
  └─ 电源管理：高电流 PMIC、多相电源、GaN/SiC
Layer 3（上游设备/原料）：
  ├─ MOCVD 外延设备、精铟原料、ABF 膜原料
  └─ 取向硅钢、铜
Layer 4（基础设施）：电力/电网、核电/燃气轮机、冷却、土地/许可
```

---

## 三、瓶颈地图

### S 级瓶颈（单点故障级，最高优先级）

| # | 环节 | 瓶颈原因 | 关键供应商 |
|---|------|---------|-----------|
| 1 | **InP 衬底（磷化铟）** | 需求 260-300 万片 vs 有效产能仅 75 万片，**缺口 >70%**；6 英寸衬底涨价 >250%（$1400→$5000）；中国控制全球 70% 精铟 + 出口管制 | 住友电工 ~42%、AXT(北京通美) ~36%、JX ~13%（CR3 >90%） |
| 2 | **电力设备（变压器/变电站）** | 美国大型变压器交期 128 周、最大 4 年；GE Vernova backlog $1760 亿、Hitachi Energy $580 亿；短缺持续到 2027-2029 | GE Vernova、Hitachi Energy、Eaton、Vertiv、LS Electric、特变电工、思源电气、金盘科技 |
| 3 | **ABF 载板 + ABF 薄膜** | Ajinomoto 垄断 ABF 膜 90-95%+（新产能 2032 年才投产）；六大载板厂 2026 产能全部售罄、交期 12-14 个月；供需缺口 2028 年 42-51% | Ajinomoto（膜）、Ibiden、Unimicron 欣兴、Kinsus 景硕、Nan Ya 南亚 |

### A 级瓶颈（严重受限）

| # | 环节 | 瓶颈原因 | 关键供应商 |
|---|------|---------|-----------|
| 4 | **HBM** | SK hynix ~50% 垄断，2026 产能全部预售（Micron 2025.12 售罄、SK hynix 2025.10 锁定） | SK hynix、三星、美光 |
| 5 | **EML 激光器** | 200G EML 交期 16→40 周；InP 上二次外延、良率低；Lumentum CEO 称"比 DRAM/NAND 更缺" | Lumentum、Coherent、三菱电机；国产 源杰科技、索尔思(东山精密) |

### B 级瓶颈（有压力）

- 高电流 PMIC/多相电源/GaN/SiC（单卡功耗超 1kW）
- Chiplet 互联/SerDes/PCIe 6.0/CXL/光模块芯片

**关键洞察（主权AI 特有）**：瓶颈重心已从"芯片"迁移到"电力"——GMI Cloud CEO 直言 **"Power, not HBM, is the real AI bottleneck"**：HBM 可以溢价买到，但**电力/变压器/电网买不到**（受社区反对、许可、扩产周期 3-5 年制约）。"主权化"还叠加了**去风险化/在地化**诉求，放大对非中国产能的变压器、ABF、InP 的需求。

---

## 四、瓶颈机会看板

| 排名 | 公司 | 代码 | 瓶颈环节 | 评级 | 估值信号 | 信号强度 |
|------|------|------|---------|------|---------|---------|
| 1 | 特变电工 | 600089 | 变压器/特高压 | S | 🟢 绿灯（26E PE ~19x、PEG 0.6） | ★★★★ |
| 2 | 思源电气 | 002028 | 变压器/出海 | S | 🟢 绿灯（26E PE ~28-39x、PEG 0.85） | ★★★★ |
| 3 | Coherent | COHR | InP + EML | S/A | 🟡 黄灯（高增长需持续验证） | ★★★ |
| 4 | 金盘科技 | 688676 | 干式变压器出海 | S | 🟡 黄灯（26E PE ~47-53x、PEG 1.29） | ★★★ |
| 5 | Lumentum | LITE | EML 激光器 | A | 🟡 黄灯 | ★★★ |
| 6 | AXT | AXTI | InP 衬底 | S | 🔴 红灯（PS 15-33x、FCF 仍负，+325% YTD） | ★★ |
| 7 | Ibiden / 欣兴电子 | 日/台 | ABF 载板 | S | 待核实 | ★★ |

### 重点标的摘要

**🎯 特变电工（600089）— 变压器出海的低估值压舱石**
- 为什么是瓶颈：全球变压器缺货（花旗预测缺口到 2029），美国交期 4 年，中国出口 +36%
- 为什么是这家：特高压换流变全球龙头，在手订单超 800 亿，沙特 164 亿 + 北美 AI 数据中心双轮，海外占比 40-45%
- 估值安全边际：26E PE ~19x、PEG 0.6，是四家中最便宜 → **有安全边际**
- 结论：值得深入研究

**🎯 思源电气（002028）— 出海标杆**
- 海外收入 +85.84%，欧洲电网替代西门子/ABB 存量份额；2026 订单目标 375 亿（+30%）
- 26E PE ~28-39x、PEG 0.85 → 估值与成长匹配
- 结论：值得深入研究

**🎯 Coherent（COHR）— InP+EML 垂直整合**
- Datacom 收入 $19.5 亿（+79%），同时是 AXT 客户+竞争对手，6 英寸 InP 产能翻倍
- 结论：加入观察名单

**⚠️ AXT（AXTI）— 瓶颈最纯正但估值最危险**
- InP 衬底 36% 份额、backlog $500M+、客户分配制、Q3 营收 +162%、毛利率 56.1%
- **但**：PS 15-33x、自由现金流仍为负、股价 +325% YTD，估值已透支多年增长
- 结论：暂不追踪（瓶颈真实 ≠ 投资机会，估值是硬门槛）

---

## 五、交叉验证

**正向**：✅ 变压器（GEV/Hitachi backlog 爆表、交期 4 年）、✅ InP（AXT 收入 +162%、backlog $500M）、✅ ABF（六大厂售罄、交期 12-14 月）——瓶颈均已在收入/交期/涨价上兑现。

**反向（芒格式否定）**：
- 变压器缺货一旦 2027-2029 新产能投产会解除；中国 60% 全球产能是最大供给冲击源
- InP 地缘风险（中国出口管制）可能反噬 AXT（中资背景）
- AI 资本开支若见顶，所有瓶颈同时放松
- 主权AI 的"去中国化"可能利好日韩台产能，也可能因贸易摩擦碎片化而推高成本

---

## 六、行动建议

| 标的 | 建议 | 理由 |
|------|------|------|
| 特变电工 | 执行 `/investment-team` 深入研究 | S 级瓶颈 + 估值绿灯 + 龙头地位 |
| 思源电气 | 执行 `/investment-team` 深入研究 | S 级瓶颈 + 出海标杆 |
| Coherent / 金盘科技 | 加入观察名单，等下季财报 | 逻辑成立但估值偏高/待验证 |
| AXT | 暂不追踪 | 瓶颈最纯正但估值透支，宁可错过 |

---

## 数据来源

- [Sovereign AI Infrastructure Market Forecast (GII Research)](https://www.giiresearch.com/report/meti2165087-sovereign-ai-infrastructure-market-size-share.html)
- [Sovereign AI, investimenti a 367 miliardi (Corriere Comunicazioni)](https://www.corrierecomunicazioni.it/report/sovereign-ai-la-spesa-per-le-infrastrutture-accelera-europa-in-pole/)
- [Power, Not HBM, Is the Real AI Bottleneck (Seoul Economic Daily)](https://en.sedaily.com/world/2026/10/13/power-not-hbm-is-the-real-ai-bottleneck-we-will-find)
- [InP Shortage Emerges as AI Optical Interconnect Bottleneck (TrendForce)](https://www.trendforce.com/news/2026/08/06/news-inp-shortage-emerges-as-ai-optical-interconnect-bottleneck/)
- [InP 缺料風暴 將比記憶體更缺 (工商時報)](https://www.ctee.com.tw/news/20260812701099-430502)
- [Unimicron Warns of IC Substrate Crunch (TrendForce)](https://www.trendforce.com/news/2026/10/20/news-unimicron-warns-of-ic-substrate-crunch-up-to-30-month-equipment-lead-times-20-material-gap-in-2027/)
- [Power Equipment Becomes Next AI Bottleneck (Seoul Economic Daily)](https://en.sedaily.com/world/2026/07/12/power-equipment-bottleneck-stalls-ai-infrastructure-buildout)
- [AXT's InP Boom Is Real — $4.2B Price Is the Risk (AI Invest)](https://www.ainvest.com/news/axt-inp-boom-real-4-2-billion-price-risk-2609/)
- [中国变压器海外爆单 多股业绩有望显著增长 (华经产业研究院)](https://www.huaon.com/channel/economy/1152003.html)
- [电力设备出海-核心标的深度筛选 (韭研公社)](https://www.jiuyangongshe.com/h5/article/4egx5z95k5d)

> ⚠️ 免责声明：本报告为供应链瓶颈扫描框架输出，非投资建议。财务数据来自多机构、多时点，估值随股价波动；实时行情请以交易所为准。
