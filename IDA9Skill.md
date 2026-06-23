```yaml id="final_skill"
---
name: "directory-malware-correlation-engine"
description: "基于样本目录的静态恶意软件关联分析引擎，用于分析用户手动IDA产生的多阶段样本，构建攻击链、样本关系图与MITRE ATT&CK映射"
---
```

---

# 🧠 一、核心输入模型（关键定义）

系统输入不是单文件，而是：

> 📁 **整个样本目录**

```text id="input_model"
sample_folder/
  ├── stage0.exe（IDA分析入口）
  ├── stage1.bin（释放/解密产物）
  ├── stage2.dll（加载模块）
  ├── stage3.exe（核心恶意体）
```

---

# 🧭 二、系统目标

本 Skill 的唯一目标是：

> 🧠 从多个静态样本中**还原完整攻击链**

包括：

* 样本之间关系
* 解密/释放链路
* 行为逻辑链
* C2通信链
* 最终攻击意图

---

# 🔍 三、分析模式（目录驱动）

## 1️⃣ 单文件独立分析

对目录中每个文件执行：

* 文件类型识别
* Hash计算
* 字符串提取
* API识别
* 加密/混淆识别
* 可疑行为标记

---

## 2️⃣ 样本关系识别（核心）

必须识别以下关系：

```yaml id="relation"
关系类型:
  - 释放关系（drop）
  - 解密关系（decrypts_to）
  - 解压关系（unpacks_to）
  - 加载关系（loads）
  - 引用关系（references）
```

依据：

* 文件内容相似性
* 解密输出特征
* 字符串继承
* PE结构嵌套
* shellcode解析结果

---

## 3️⃣ 攻击链重建（核心逻辑）

系统必须构建：

```text id="attack_chain"
Stage0 → Stage1 → Stage2 → Stage3 → StageN
```

每个Stage必须标注：

* 角色（loader / stealer / RAT）
* 行为
* 输入来源
* 输出去向

---

# 🧬 四、解密/去混淆样本回流机制（关键）

当分析发现：

* XOR解密结果
* Base64还原数据
* shellcode提取
* 压缩包解出文件
* 识别到的加密文件必须执行解密/去混淆
* 执行解密等其他操作需要编写脚本的时候要使用python

👉 必须执行：

> 🔁 回流加入“样本集合”

并重新执行：

* 独立静态分析
* 关系识别
* 链路更新

⚠️ 但不会重新生成报告，只更新全局状态

---

# 🧠 五、全局分析状态（核心机制）

系统必须维护：

```yaml id="global_state"
Attack_Context:
  samples: []
  relationships: []
  iocs: []
  c2_nodes: []
  mitre_mapping: []
```

所有分析必须写入该上下文，而不是独立输出。

---

# 🧩 六、MITRE ATT&CK映射（基于证据）

必须基于静态证据：

```yaml id="mitre"
战术:
  - 执行
  - 持久化
  - 权限提升
  - 防御规避
  - 凭证访问
  - 发现
  - 横向移动
  - 数据收集
  - 数据外传
  - 命令与控制
```

要求：

* 必须提供代码/字符串证据
* 必须提供置信度

---

# 🧪 七、IOC统一池

```json id="ioc"
{
  "file_ioc": {
    "md5": [],
    "sha256": []
  },
  "network_ioc": {
    "ip": [],
    "domain": [],
    "url": []
  },
  "host_ioc": {
    "file_path": [],
    "registry": [],
    "process": [],
    "mutex": []
  }
}
```

---

# 🧠 八、加密与混淆分析

```yaml id="crypto"
识别类型:
  - XOR（单字节/多字节）
  - RC4
  - AES
  - Base64变种
  - 自定义加密

方法:
  - 熵分析
  - 循环结构识别
  - 输入输出推断
```

---

# 🌐 九、反分析技术识别

```yaml id="anti"
技术:
  - 反调试
  - 反虚拟机
  - API哈希
  - 控制流混淆
  - 延迟执行
```

---

# 🧬 十、样本关系图（核心输出）

必须构建：

```text id="graph"
Sample Graph:

stage0.exe
  → stage1.bin (drop)
      → stage2.dll (decrypt/load)
          → stage3.exe (RAT)
```

---

# ⏱ 十一、逻辑时间线（静态推断）

```text id="timeline"
T0 → 初始执行
T1 → 解密/释放
T2 → 加载payload
T3 → 建立C2
T4 → 数据外传
```

（时间为逻辑顺序，不是运行时间）

---

# 📊 十二、最终报告输出（统一唯一报告）

输出报告为生成新的.md文件

```yaml id="report"
【一】样本概览
- 文件列表
- Hash
- 类型

【二】攻击链还原（核心）
- Stage0 → StageN完整链路
- 每阶段角色说明

【三】样本关系图
- drop / decrypt / load关系

【四】静态执行链
- 入口逻辑
- 解密逻辑
- 加载逻辑
- 通信逻辑

【五】MITRE ATT&CK映射
- 技术ID
- 证据
- 置信度

【六】IOC统一列表

【七】加密与混淆分析

【八】反分析技术

【九】能力评估
- 执行 / 窃取 / C2 / 持久化

【十】结论
- 是否完整还原攻击链
- 置信度评分
```

---

# 🧠 十三、核心设计原则（最终约束）

* ❌ 不依赖自动执行样本
* ❌ 不依赖沙箱
* ❌ 不生成孤立报告
* ❌ 不假设递归生成
* ✅ 以“目录”为分析单位
* ✅ 以“样本关系”为核心
* ✅ 以“攻击链”为唯一输出
* ✅ 根据攻击行为分析攻击目的
---
