<p align="center">
  <img src="./cover.jpeg" alt="LAEOSSD Cover" width="100%" />
</p>

<h1 align="center">LAEOSSD: Large-Scale Agile Earth Observation Satellite Scheduling Dataset</h1>

<p align="center">
  <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/"><img src="https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-blue.svg" alt="License: CC BY-NC-SA 4.0" /></a>
  <a href="https://doi.org/10.11999/JEIT260786"><img src="https://img.shields.io/badge/DOI-10.11999%2FJEIT260786-informational" alt="DOI: 10.11999/JEIT260786" /></a>
  <img src="https://img.shields.io/badge/Constellation-300%20Satellites-0070C0" alt="300 Satellites" />
  <img src="https://img.shields.io/badge/Targets-3%2C000%20Global-2EA44F" alt="3,000 Targets" />
  <img src="https://img.shields.io/badge/Scenarios-60%20Multi--Scale-orange" alt="60 Scenarios" />
</p>

<p align="center">
  <a href="./README.md">简体中文</a> | <strong>English</strong>
</p>

**LAEOSSD** is a standardized, high-fidelity benchmark dataset for the **Large-scale Agile Earth Observation Satellite Scheduling Problem (LAEOSSP)**. It models a heterogeneous optical–SAR agile satellite constellation over a 24-hour planning horizon with realistic attitude maneuvering, payload, illumination, and onboard resource constraints.

> Detailed data schema, mathematical formulation, constraint specifications, and recommended solution output format are provided in the full `README.md` included inside the dataset archive (`LAEOSSD.7z`).

---

## Dataset Download

The full dataset (`LAEOSSD.7z`) can be downloaded at:

- [Large-scale Agile Earth Observation Satellite Scheduling Dataset](https://www.scidb.cn/en/detail?dataSetId=fa8057a4779b4aa29c209702e8002fa3)
- [Releases · duyonghao15/LAEOSSD_Large_Scale_Agile_Earth_Observation_Satellite_Scheduling_Dataset](https://github.com/duyonghao15/LAEOSSD_Large_Scale_Agile_Earth_Observation_Satellite_Scheduling_Dataset/releases)

---

## Key Specifications

| Dimension | Specification |
| :--- | :--- |
| **Constellation** | Walker Delta 300/15/1 (550 km altitude, 53° inclination), 150 Optical + 150 SAR agile satellites |
| **Ephemerides** | 1 Hz J2000 inertial position & velocity over 24 hours (300 files, 86,401 rows/satellite) |
| **Targets** | 2,400 global point targets + 600 polygon area targets (within 40°S–40°N) |
| **Visible Time Windows** | Precomputed 1 s point VTWs (485k windows / 33.9M attitude rows) & area stripes (135k windows / 2.39M stripes) |
| **Benchmark Scenarios** | 60 scenarios across small, medium, and large scales (10–300 satellites, 300–15,000 tasks) |
| **Format & Size** | UTF-8 CSV — ~1.73 GiB compressed (`LAEOSSD.7z`) / ~7.91 GiB uncompressed |

---

## Multi-Scale Scenarios

| Scale | Satellites (OPT + SAR) | Tasks (Point + Area) | # Scenarios |
| :--- | :---: | :---: | :---: |
| **Small** | 10, 20, 30 | 300, 500, 800, 1,000 | 12 |
| **Medium** | 50, 60, 70, 80, 90, 100 | 1,500, 2,000, 2,500, 3,000 | 24 |
| **Large** | 200, 220, 240, 260, 280, 300 | 7,500, 10,000, 12,500, 15,000 | 24 |

---

## Dataset Structure

```text
LAEOSSD/
├── README.md                    # Full documentation (schema, constraints)
├── satellites.csv               # Parameters & orbital elements for all 300 agile satellites
├── points.csv                   # 2,400 point targets
├── areas.csv                    # 600 polygon area targets
├── points_vtws.csv              # Precomputed point-target visible time windows
├── points_vtws_attitudes.csv    # 1 s attitude angles & imaging strip footprints for point VTWs
├── areas_vtws.csv               # Precomputed area-target overpass windows
├── areas_vtws_attitudes.csv     # Candidate overlapping imaging stripes for area VTWs
├── eph/                         # 1 Hz J2000 ephemeris files (300 satellites)
└── scenarios/                   # 60 benchmark scenarios ({num_sats}-{num_tasks}/)
    └── {id}/
        ├── resource.csv         # Available satellites in the scenario
        ├── task-p.csv           # Point-target observation tasks
        └── task-a.csv           # Area-target observation tasks
```

---

## Citation

If you use **LAEOSSD** in your research, please cite our paper:

- **English**: XU Shilong, LI Lei, CHEN Yingguo, et al. Large-scale agile Earth observation satellite mission scheduling dataset[J]. *Journal of Electronics & Information Technology*, 2026. doi:[10.11999/JEIT260786](https://doi.org/10.11999/JEIT260786)
- **中文**：徐世龙, 黎磊, 陈盈果, 等. 大规模敏捷对地观测卫星任务调度数据集[J]. 电子与信息学报, 2026. doi:[10.11999/JEIT260786](https://doi.org/10.11999/JEIT260786)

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

## License

This dataset is released under the [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license (see [LICENSE](./LICENSE)).
