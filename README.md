<p align="center">
  <img src="./cover.jpeg" alt="LAEOSSD 封面图" width="100%" />
</p>

<h1 align="center">LAEOSSD：大规模敏捷对地观测卫星任务调度数据集</h1>

<p align="center">
  <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/"><img src="https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-blue.svg" alt="License: CC BY-NC-SA 4.0" /></a>
  <a href="https://doi.org/10.11999/JEIT260786"><img src="https://img.shields.io/badge/DOI-10.11999%2FJEIT260786-informational" alt="DOI: 10.11999/JEIT260786" /></a>
  <img src="https://img.shields.io/badge/Constellation-300%20Satellites-0070C0" alt="300 Satellites" />
  <img src="https://img.shields.io/badge/Targets-3%2C000%20Global-2EA44F" alt="3,000 Targets" />
  <img src="https://img.shields.io/badge/Scenarios-60%20Multi--Scale-orange" alt="60 Scenarios" />
</p>

<p align="center">
  <strong>简体中文</strong> | <a href="./README_en.md">English</a>
</p>

**LAEOSSD**（Large-scale Agile Earth Observation Satellite Scheduling Dataset）是面向 **大规模敏捷对地观测卫星任务调度问题（LAEOSSP）** 的标准化、高保真基准数据集。数据集构建了 24 小时规划周期内的光学–SAR 异构敏捷卫星星座，涵盖真实的姿态机动、载荷成像、光照及星上资源约束。

> 完整的数据字段说明、数学模型、约束定义与推荐调度方案输出格式，请参阅数据集压缩包（`LAEOSSD.7z`）内附带的详细说明文档 `README.md`。

---

## 数据下载

完整数据集（`LAEOSSD.7z`）可在以下地址下载:

- [Large-scale Agile Earth Observation Satellite Scheduling Dataset](https://www.scidb.cn/en/detail?dataSetId=fa8057a4779b4aa29c209702e8002fa3)
- [Releases · duyonghao15/LAEOSSD_Large_Scale_Agile_Earth_Observation_Satellite_Scheduling_Dataset](https://github.com/duyonghao15/LAEOSSD_Large_Scale_Agile_Earth_Observation_Satellite_Scheduling_Dataset/releases)

---

## 核心规格

| 数据维度 | 规格说明 |
| :--- | :--- |
| **星座构型** | Walker Delta 300/15/1（轨高 550 km，倾角 53°），150 颗光学敏捷卫星 + 150 颗 SAR 敏捷卫星 |
| **轨道星历** | 24 小时 1 Hz J2000 惯性系位置与速度星历（300 个文件，每星 86,401 条记录） |
| **观测目标** | 2,400 个全球点目标 + 600 个多边形区域目标（分布于南北纬 40° 以内） |
| **可见时间窗** | 预计算 1 s 粒度点目标时间窗（48.5 万条窗口 / 3,391 万条姿态记录）与区域条带（13.5 万条窗口 / 238 万条条带） |
| **基准场景** | 覆盖小、中、大三个规模梯度的 60 个标准调度场景（10–300 颗卫星，300–15,000 项任务） |
| **格式与大小** | 标准 UTF-8 CSV —— 压缩包 `LAEOSSD.7z` 约 1.73 GiB / 解压后约 7.91 GiB |

---

## 多尺度评测场景

| 规模层级 | 卫星数量（光学 + SAR） | 任务数量（点目标 + 区域目标） | 场景数量 |
| :--- | :---: | :---: | :---: |
| **小规模** | 10, 20, 30 | 300, 500, 800, 1,000 | 12 |
| **中规模** | 50, 60, 70, 80, 90, 100 | 1,500, 2,000, 2,500, 3,000 | 24 |
| **大规模** | 200, 220, 240, 260, 280, 300 | 7,500, 10,000, 12,500, 15,000 | 24 |

---

## 数据集目录结构

```text
LAEOSSD/
├── README.md                    # 完整数据使用说明（字段定义、约束规范）
├── satellites.csv               # 300 颗敏捷卫星的能力参数与初始轨道六根数
├── points.csv                   # 2,400 个全球点目标坐标
├── areas.csv                    # 600 个全球区域目标边界多边形
├── points_vtws.csv              # 预计算点目标可见时间窗主表
├── points_vtws_attitudes.csv    # 点目标可见时间窗 1 s 姿态角与条带角点明细
├── areas_vtws.csv               # 预计算区域目标过境可见时间窗主表
├── areas_vtws_attitudes.csv     # 区域目标候选重叠成像条带明细
├── eph/                         # 300 颗卫星 1 Hz J2000 轨道星历
└── scenarios/                   # 60 个标准基准调度场景（命名格式：{卫星数}-{任务数}/）
    └── {id}/
        ├── resource.csv         # 当前场景可用卫星列表
        ├── task-p.csv           # 点目标观测任务
        └── task-a.csv           # 区域目标观测任务
```

---

## 论文引用

如果你在研究中使用了 **LAEOSSD** 数据集，请引用以下论文：

- **中文**：徐世龙, 黎磊, 陈盈果, 等. 大规模敏捷对地观测卫星任务调度数据集[J]. 电子与信息学报, 2026. doi:[10.11999/JEIT260786](https://doi.org/10.11999/JEIT260786)
- **English**: XU Shilong, LI Lei, CHEN Yingguo, et al. Large-scale agile Earth observation satellite mission scheduling dataset[J]. *Journal of Electronics & Information Technology*, 2026. doi:[10.11999/JEIT260786](https://doi.org/10.11999/JEIT260786)

```bibtex
@article{xu2026laeossd,
  title   = {Large-scale agile Earth observation satellite mission scheduling dataset},
  author  = {Xu, Shilong and Li, Lei and Chen, Yingguo and Yu, Xiaogang and Wu, Guohua and Du, Yonghao},
  journal = {Journal of Electronics \& Information Technology},
  year    = {2026},
  doi     = {10.11999/JEIT260786}
}
```

---

## 许可协议

本数据集遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可协议发布（详见 [LICENSE](./LICENSE)）。
