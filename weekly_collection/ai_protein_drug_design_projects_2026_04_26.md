# AI 药物设计与蛋白质设计项目周报

**收集时间**：2026-04-26  
**主题**：人工智能药物设计 - 蛋白质设计方向  
**目标受众**：适合小白学习

---

## 📊 核心推荐项目

### 🥇 **第一类：入门友好型 - 强烈推荐小白从这里开始**

#### 1. **DeepChem**
- **GitHub**: https://github.com/deepchem/deepchem
- **Stars**: ⭐ 6,698
- **语言**: Python
- **许可证**: MIT License
- **描述**: 民主化深度学习药物发现、量子化学、材料科学和生物学
- **为什么适合小白**: 
  - 完整的教程和示例
  - 活跃的社区支持 (Discussions 已启用)
  - 涵盖从基础到高级的所有主题
  - 有讨论区可以提问
- **关键特性**:
  - 分子数据集处理
  - 图神经网络 (GNN)
  - 蛋白质结构预测
  - 分子性质预测

#### 2. **TorchDrug**
- **GitHub**: https://github.com/DeepGraphLearning/torchdrug
- **Stars**: ⭐ 1,574
- **语言**: Python
- **许可证**: Apache 2.0
- **官网**: https://torchdrug.ai/
- **描述**: 强大灵活的机器学习平台，专注于药物发现
- **为什么适合小白**:
  - 官方网站有完整文档
  - 基于 PyTorch，易于学习
  - 有 Wiki 和示例代码
  - 专注于图神经网络药物设计
- **关键特性**:
  - 分子图表示学习
  - 蛋白质-配体相互作用预测
  - GNN 模型库

#### 3. **RDKit**
- **GitHub**: https://github.com/rdkit/rdkit
- **Stars**: ⭐ 3,404
- **语言**: HTML/C++/Python
- **许可证**: BSD 3-Clause
- **描述**: RDKit 库的官方源代码 - 化学信息学核心工具
- **为什么适合小白**:
  - 化学信息学领域的标准工具
  - 完善的文档和教程
  - 活跃的维护和社区
- **关键特性**:
  - 分子结构处理和分析
  - 分子性质计算
  - 分子绘制可视化

---

### 🥈 **第二类：进阶教学型 - 有一定基础后学习**

#### 4. **Awesome AI-based Protein Design**
- **GitHub**: https://github.com/opendilab/awesome-AI-based-protein-design
- **Stars**: ⭐ 304
- **描述**: AI 蛋白质设计研究论文和资源的精心策划集合
- **为什么适合学习路径**:
  - 汇集最新研究论文
  - 分类清晰，易于导航
  - 包含论文实现代码链接
- **适用场景**: 作为学习指南，了解当前研究前沿

#### 5. **ESM (Evolutionary Scale Modeling)**
- **GitHub**: https://github.com/facebookresearch/esm
- **Stars**: ⭐ 4,048
- **语言**: Python
- **许可证**: MIT License
- **描述**: Meta 开发的蛋白质预训练语言模型
- **为什么推荐**:
  - Facebook Research 出品，质量有保证
  - 在蛋白质结构预测中表现优异
  - 支持蛋白质序列理解
- **注意**: 已归档状态（不再活跃维护，但代码稳定可用）

#### 6. **Datamol**
- **GitHub**: https://github.com/datamol-io/datamol
- **Stars**: ⭐ 534
- **语言**: Python
- **许可证**: Apache 2.0
- **官网**: https://docs.datamol.io
- **描述**: 分子处理变得简单 - RDKit 的现代化包装
- **为什么推荐**:
  - 简化了 RDKit 的复杂性
  - 更友好的 API 设计
  - 现代 Python 实践
  - 适合想快速上手的学习者

#### 7. **ProLIF**
- **GitHub**: https://github.com/chemosim-lab/ProLIF
- **Stars**: ⭐ 495
- **语言**: Python
- **许可证**: Apache 2.0
- **官网**: https://prolif.readthedocs.io
- **描述**: 蛋白质-配体复合物相互作用指纹
- **为什么推荐**:
  - 专注于蛋白质-配体交互分析
  - 文档完善
  - 与分子动力学工具兼容
- **关键特性**:
  - 结合分析
  - 分子动力学 (MDAnalysis)
  - 交互可视化

---

### 🥉 **第三类：高级研究型 - 深入研究**

#### 8. **GNINA**
- **GitHub**: https://github.com/gnina/gnina
- **Stars**: ⭐ 901
- **语言**: C++
- **许可证**: Apache 2.0
- **描述**: 分子对接的深度学习框架
- **为什么推荐**:
  - 专门针对分子对接优化
  - 在药物设计中实用性强
  - 卷积神经网络方法
- **学习难度**: 中等偏高

#### 9. **Physics-aware Multiplex GNN**
- **GitHub**: https://github.com/XieResearchGroup/Physics-aware-Multiplex-GNN
- **Stars**: ⭐ 71
- **语言**: Python
- **论文**: Nature Scientific Reports
- **描述**: 分子系统的精确高效几何深度学习通用框架
- **为什么推荐**:
  - 最新的研究成果（2023）
  - 结合物理约束和机器学习
  - 蛋白质-配体相互作用预测
  - 专业性强
- **学习难度**: 高

---

## 🎯 **学习路径建议**

### **初级（第1-2周）**
```
RDKit 基础 → 分子表示 → 基础化学信息学
     ↓
Datamol → 简化分子处理
```

### **中级（第3-6周）**
```
DeepChem 教程 → 分子数据集 → GNN 基础
     ↓
TorchDrug → 药物发现框架
```

### **进阶（第7周+）**
```
Awesome AI Protein Design (阅读论文)
     ↓
ProLIF → 蛋白质-配体交互
     ↓
ESM → 蛋白质语言模型
     ↓
GNINA / Physics-aware GNN → 高级应用
```

---

## 📚 **补充资源**

### 学习资源
- **AAAI 2025 蛋白质设计教程**: https://deepgraphlearning.github.io/ProteinTutorial_AAAI2025/
- **OpenProtein.AI**: https://www.openprotein.ai/ - 用户友好的蛋白质设计平台

### 数据库
- **Protein Data Bank (PDB)**: https://www.rcsb.org/ - 蛋白质结构数据库
- **ChEMBL**: 化学和生物数据库
- **PubChem**: 公开化学数据库

---

## 📋 **快速对比表**

| 项目 | Stars | 主要用途 | 难度 | 推荐指数 |
|------|-------|--------|------|---------|
| DeepChem | 6,698 | 综合药物发现 | 易 | ⭐⭐⭐⭐⭐ |
| TorchDrug | 1,574 | GNN 药物设计 | 中 | ⭐⭐⭐⭐ |
| RDKit | 3,404 | 化学信息学基础 | 中 | ⭐⭐⭐⭐⭐ |
| Datamol | 534 | RDKit 简化版 | 易 | ⭐⭐⭐⭐ |
| ProLIF | 495 | 蛋白质交互分析 | 中 | ⭐⭐⭐⭐ |
| ESM | 4,048 | 蛋白质预测 | 中 | ⭐⭐⭐⭐ |
| GNINA | 901 | 分子对接 | 高 | ⭐⭐⭐ |
| Physics-aware GNN | 71 | 高级研究 | 高 | ⭐⭐⭐ |

---

## 🔍 **项目特色总结**

### 最适合完全初学者
✅ **DeepChem** - 有完整教程、社区活跃、涵盖全面

### 最实用的工具
✅ **RDKit** - 行业标准、文档完善

### 最现代化的选择
✅ **Datamol** - 简化 RDKit、现代 Python API

### 最专业的药物发现框架
✅ **TorchDrug** - 深度学习与图神经网络结合

### 最新的蛋白质研究
✅ **ESM** - Meta 研发、预训练模型先进

---

## 💡 **建议和注意事项**

1. **先装后用**: 在本地安装和测试这些工具，不要只是阅读文档
2. **参与社区**: 在 GitHub Issues 和 Discussions 中提问和交流
3. **边学边实践**: 找小型数据集进行实际项目练习
4. **跟进更新**: 这些项目在不断演进，定期查看更新日志
5. **论文阅读**: 理解背后的科学原理，而不仅仅是使用工具

---

**下一期收集日期**: 2026-05-03 (下周二)  
**收集人**: Copilot 自动化周报  
**最后更新**: 2026-04-26
