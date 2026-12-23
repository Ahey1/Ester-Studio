<div align="center">

<img src="docs/images/ester-icon.png" width="76" alt="Ester Studio">

# Ester Studio

**把建模、计算、分析与发表级出图，收进同一个 Windows 本地工作台。**

2D/3D 与晶体建模 · 指尖实时物理操控 · 毫秒级神经网络势 · 构象与反应路径 · `.cub` 与波函数绘图 · 内置 AI 助手 / MCP / Skill

<p>
  <a href="https://github.com/Ahey1/Ester-Studio/releases/download/v2.2.7/Ester-Studio-v2.2.7-Setup.exe"><strong>下载 Windows 安装程序 (v2.2.7)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Ahey1/Ester-Studio/releases/tag/v2.2.7">更新说明与校验</a>
  &nbsp;&middot;&nbsp;
  <a href="https://space.bilibili.com/3493133310495553">B 站演示视频</a>
  &nbsp;&middot;&nbsp;
  <a href="#引用与许可">BibTeX 引用</a>
  &nbsp;&middot;&nbsp;
  <a href="README_EN.md">English</a>
</p>

<p><sub>源码公开 · 非商业用途免费 · Windows x64 免管理员一键安装 · 内置 GFN0/1/2-xTB 与 GFN-FF · 本地按需 102 元素神经网络势</sub></p>

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/v221/v221-hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/v221/v221-hero-light.png">
    <img src="docs/images/v221/v221-hero-light.png" width="100%" alt="Ester Studio 昼夜自适应主工作台">
  </picture>
</p>

| 核心能力 | 在 Ester Studio 里直接完成 |
| :--- | :--- |
| **建模与量化输入** | 2D 手绘/离线识图转 3D、周期晶胞编辑，实时光纤联动生成 Gaussian / ORCA 输入文件 |
| **指尖实时物理操控** | 鼠标揪住原子或基团做 40 ms 实时松弛，挂恒力（pN）、弹簧与软边界做拉伸压缩形变 |
| **内置 xTB + 神经网络势** | 安装即带 `GFN0/1/2-xTB` 与 `GFN-FF`；按需配置 `AIMNet2` / `OrbMol-v2` / `PET-MAD` / `ORB-v3` / `MACE`（102 元素，热态低至 1.1 ms）及 `AnySolv` 隐式溶剂 |
| **构象搜索与势能面** | 组合采样、批量优化与归簇（单构象失败不拖停）；支持内坐标扫描、CI-NEB、FSM、双端 GSM、过渡态与 IRC 轨迹联动 |
| **波函数、`.cub` 与发表级出图** | 直连 Multiwfn 50+ 实空间函数，一站做 Δρ 运算、2D 等高线切片、1D 剖面、ESP / IRI / Hirshfeld、多套 3D 预设与光谱副图，自动导出规范参考文献 |
| **内置 AI 助手、MCP 与 Skill** | 窗口内自然语言直接驱动建模、优化、找过渡态与出图；开放 120+ 工具 MCP 并随软件附带可单独安装的 Ester Studio Skill，外部 Agent 装上即用 |
| **现代昼夜仪器界面** | 8 套昼夜双模皮肤（出厂「苹果通透」+ 三阶哑光 Dark Studio）与 7 套可调克制动效，数据全留在本地 `.es` 项目目录 |

---

## 一、建模、指尖实时形变与输入准备

在三维视口里搭分子、改周期晶胞，或者画完二维结构、拍照识图直接出三维初猜，建完就能顺手生成 Gaussian / ORCA 输入文件，不用在建模器和文本编辑器之间反复倒坐标。

需要调整复杂构型或做力学拉伸时，切进**指尖建模**：后台常驻 xTB 或毫秒级神经网络势，按住 `Ctrl + 鼠标中键` 揪住原子、基团或内坐标（键长/键角/二面角）拖动，其余骨架按 **40 ms 实时交互预算**同步物理松弛，松手自动继续收敛；也能直接在视口里挂拉伸箭头（恒力 pN / 弹簧 eV/Å²）与平面/球形/圆柱软边界，拖动手柄或磁吸到原子跑进优化与受控 MD。

<p align="center">
  <img src="docs/images/v221/v221-fingertip-demo.gif" width="100%" alt="指尖建模 3D 手柄拖拽与软边界磁吸实录">
  <br><sub>3D 矢量手柄实时拖拽与平面软边界磁吸原子实录</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/v221/v221-fingertip-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/v221/v221-fingertip-light.png">
    <img src="docs/images/v221/v221-fingertip-light.png" width="100%" alt="指尖交互建模昼夜工作台">
  </picture>
</p>

### 分子、大分子与周期晶体渲染

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/adamantane-cpk.png"><img src="docs/images/showcase/adamantane-cpk.png" width="100%" alt="金刚烷 CPK 球棍"></a><br>
      <sub>金刚烷 · CPK 球棍</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/crown-space.png"><img src="docs/images/showcase/crown-space.png" width="100%" alt="18-冠-6 空间填充"></a><br>
      <sub>18-冠-6 · 空间填充</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/trp-cage-vmd.png"><img src="docs/images/showcase/trp-cage-vmd.png" width="100%" alt="Trp-cage VMD 青碳"></a><br>
      <sub>Trp-cage · VMD 青碳</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/barium-titanate-crystal.png"><img src="docs/images/showcase/barium-titanate-crystal.png" width="100%" alt="立方 BaTiO3 晶胞"></a><br>
      <sub>立方 BaTiO₃ 晶胞</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/copper-111-crystal.png"><img src="docs/images/showcase/copper-111-crystal.png" width="100%" alt="Cu(111) 四层表面"></a><br>
      <sub>Cu(111) 四层催化表面</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/water-cage-pastel.png"><img src="docs/images/showcase/water-cage-pastel.png" width="100%" alt="水笼 粉彩球棍"></a><br>
      <sub>水笼 · 粉彩球棍</sub>
    </td>
  </tr>
</table>

---

## 二、内置引擎、毫秒级神经网络势与反应路径

安装即带 `GFN0/1/2-xTB` 与 `GFN-FF`，打开就能跑优化、构象搜索（组合采样、批量优化与归簇，单构象失败会记录跳过不拖停整批）和势能面探索（内坐标扫描、CI-NEB、FSM、双端 GSM、过渡态与 IRC）。

需要更高精度或大体系提速时，洁净安装包**零预装沉重权重**——在选型器里按体系配置共享运行库与对应神经网络势（支持国内镜像竞速与 SHA-256 校验），直接覆盖全周期表 **102 元素（H–No）** 与 **`AnySolv` / `Δ-ALPB`** 隐式溶剂。

| 模型 | 覆盖体系与参考泛函 | 元素范围 | 电荷 / 自旋 | 热态实测 E/G（RTX 5080, 10→1200 原子） |
| :--- | :--- | :--- | :---: | ---: |
| **AIMNet2 通用 / NSE / rxn** | 有机分子、自由基与 CHNO 反应 · `(U)ωB97M-D3/def2-TZVPP` | 14 主族（rxn 限 CHNO） | `q` / `M` | **1.1 – 6.2 ms**（12 原子全解析频率 `0.14 s`） |
| **OrbMol-v2** | 离子、非共价、聚合物与过渡金属/镧系配合物 · `ωB97M-V/def2-TZVPD` | 83 元素（H–Bi） | `q` / `M` | **7.0 – 66.4 ms**（与 `AnySolv` 同泛函） |
| **PET-MAD-1.6 XS** | 固定晶胞与孤立分子跨界主力 · 全电子 `r²SCAN`（默认匹配 D3(BJ)） | **102 元素（H–No）** | 固定训练态 | **4.2 – 19.6 ms**（4,096 原子约 `60 ms`） |
| **ORB-v3 OMat / MACE-MH-1** | 无机体相、缺陷、干 MOF 与催化表面 · `PBE(+U)` / `RPBE` | 89 元素（H–Bi, Ac–Pu） | 固定训练态 | **5.7 – 196.0 ms**（默认匹配 D3；MACE 本地导入） |
| **MACE-POLAR-1-M** | 分子晶体、周期水与极化凝聚相 · `ωB97M-V` 显式极化 | 83 元素（H–Bi） | **整胞 `q` / `M`** | **65.8 – 299.0 ms**（用户自导权重） |

<sub>实测口径：Windows 11 + RTX 5080、常驻热态单帧能量与梯度（E/G）中位数；AIMNet2-rxn 在 1,200 原子大档约 409 ms，MACE-POLAR 在 1,200 原子显存峰值约 15.5 GiB。</sub>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/v221/v221-net-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/v221/v221-net-light.png">
    <img src="docs/images/v221/v221-net-light.png" width="100%" alt="新版神经网络势选型器与元素周期表">
  </picture>
  <br><sub>新版神经网络势选型器：高亮元素周期表、泛函与训练集详情、RTX 5080 实测速度、引文及 GPU 按需配置一目了然</sub>
</p>

<p align="center">
  <a href="docs/images/showcase/workbench-irc.gif">
    <img src="docs/images/showcase/workbench-irc.gif" width="100%" alt="IRC 反应路径切帧实录">
  </a><br>
  <sub>IRC 反应路径逐帧播放、键连同步与能量曲线联动</sub>
</p>

---

## 三、波函数、`.cub` 九卡格点与发表级绘图

把体数据后处理和论文出图收在一处，少写胶水脚本，也少在多个软件里来回导表：

- **生成与运算**：直连 Multiwfn **50+ 实空间函数**（ρ、∇²ρ、ELF、LOL、ESP、ALIE、RDG/NCI、IRI、IGMH、轨道加权 Fukui、STM、ICSS、ETS-NOCV 等），支持多 `.cub` 自定义表达式运算（差分密度 Δρ）与刚体几何对齐；
- **切片、剖面与积分**：**2D 平面切片**（填色图 + 可调等高线 + PNG / 矢量 SVG / CSV / TSV 导出）、**1D 直线剖面**、**2D 厚度投影**、**晶胞平均与电荷位移积分**；
- **三维表面与光谱**：**单场等值面**与**双场着色**（ESP / ALIE / sign(λ₂)ρ），以及红外、拉曼、紫外吸收光谱与主峰副图所见即编辑。

<p align="center">
  <img src="docs/images/v221/v221-cube-slice-demo.gif" width="100%" alt="香豆素 HOMO 2D 平面切片穿节面相位翻转实录">
  <br><sub>拖动香豆素 HOMO 切片法向偏移穿过分子节面，2D 填色等高线实时发生正负瓣相位翻转，悬停直读格点数值</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/v221/v221-cube-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/v221/v221-cube-light.png">
    <img src="docs/images/v221/v221-cube-light.png" width="100%" alt="CUBE 九卡格点工作台昼夜界面">
  </picture>
</p>

### 波函数、2D 切片、弱相互作用与光谱成图精选

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="docs/images/v221/v221-cube-coumarin-homo-2d.png"><img src="docs/images/v221/v221-cube-coumarin-homo-2d.png" width="100%" alt="香豆素 HOMO 2D 等高线切片"></a><br>
      <sub>香豆素 HOMO · 2D 填色等高线切片</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/v221/v221-cube-uracil-viridis-2d.png"><img src="docs/images/v221/v221-cube-uracil-viridis-2d.png" width="100%" alt="激发态电子密度青绿渐变等高线"></a><br>
      <sub>激发态电子密度 · 2D 青绿渐变等高线</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/dopamine-esp-arial.png"><img src="docs/images/showcase/dopamine-esp-arial.png" width="100%" alt="分子表面静电势 ESP"></a><br>
      <sub>多巴胺分子表面静电势（ESP）</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/dopamine-homo.png"><img src="docs/images/showcase/dopamine-homo.png" width="100%" alt="多巴胺 HOMO"></a><br>
      <sub>多巴胺 HOMO 轨道</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/benzene-stack-iri-arial.png"><img src="docs/images/showcase/benzene-stack-iri-arial.png" width="100%" alt="苯二聚体 IRI"></a><br>
      <sub>苯二聚体 IRI 弱相互作用</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/water-cage-hirshfeld-arial.png"><img src="docs/images/showcase/water-cage-hirshfeld-arial.png" width="100%" alt="水笼 Hirshfeld 表面"></a><br>
      <sub>水笼 Hirshfeld 表面（dₙₒᵣₘ 着色）</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.3%">
      <a href="docs/images/spectra/s03.png"><img src="docs/images/spectra/s03.png" width="100%" alt="紫外吸收与主峰副图"></a><br>
      <sub>紫外吸收与主峰副图</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/spectra/s10.png"><img src="docs/images/spectra/s10.png" width="100%" alt="红外与指纹区副图"></a><br>
      <sub>红外与指纹区副图</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/water-cage-fingerprint.png"><img src="docs/images/showcase/water-cage-fingerprint.png" width="100%" alt="水笼指纹图"></a><br>
      <sub>水笼 Hirshfeld 指纹图</sub>
    </td>
  </tr>
</table>

<details>
<summary><strong>展开更多外观预设、晶体与完整光谱图集（24 张）</strong></summary>
<br>

<table>
  <tr>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-es-default.png"><img src="docs/images/showcase/dopamine-es-default.png" width="100%" alt="多巴胺 ES 内置"></a><br><sub>多巴胺 · ES 内置</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-lumo.png"><img src="docs/images/showcase/dopamine-lumo.png" width="100%" alt="多巴胺 LUMO"></a><br><sub>多巴胺 LUMO</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-density.png"><img src="docs/images/showcase/dopamine-density.png" width="100%" alt="多巴胺电子密度"></a><br><sub>多巴胺电子密度</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/caffeine-pearl.png"><img src="docs/images/showcase/caffeine-pearl.png" width="100%" alt="咖啡因 铜棕珠光"></a><br><sub>咖啡因 · 铜棕珠光</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/images/showcase/benzene-stack-igmh-arial.png"><img src="docs/images/showcase/benzene-stack-igmh-arial.png" width="100%" alt="苯二聚体 IGMH"></a><br><sub>苯二聚体 IGMH</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-homo-vesta.png"><img src="docs/images/showcase/dopamine-homo-vesta.png" width="100%" alt="VESTA 风格 HOMO"></a><br><sub>VESTA 风格 HOMO</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-lumo-vesta.png"><img src="docs/images/showcase/dopamine-lumo-vesta.png" width="100%" alt="VESTA 风格 LUMO"></a><br><sub>VESTA 风格 LUMO</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-density-vesta.png"><img src="docs/images/showcase/dopamine-density-vesta.png" width="100%" alt="VESTA 风格密度"></a><br><sub>VESTA 风格电子密度</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/images/showcase/diamond-vmd.png"><img src="docs/images/showcase/diamond-vmd.png" width="100%" alt="金刚石 VMD"></a><br><sub>金刚石 · VMD 青碳</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/nacl-crystal.png"><img src="docs/images/showcase/nacl-crystal.png" width="100%" alt="岩盐型 NaCl"></a><br><sub>岩盐型 NaCl</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/diamond-crystal.png"><img src="docs/images/showcase/diamond-crystal.png" width="100%" alt="金刚石晶胞"></a><br><sub>金刚石晶胞</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/nacl-space.png"><img src="docs/images/showcase/nacl-space.png" width="100%" alt="NaCl 空间填充"></a><br><sub>NaCl · 空间填充</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/images/showcase/barium-titanate-pearl.png"><img src="docs/images/showcase/barium-titanate-pearl.png" width="100%" alt="BaTiO3 铜棕珠光"></a><br><sub>BaTiO₃ · 铜棕珠光</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/barium-titanate-space.png"><img src="docs/images/showcase/barium-titanate-space.png" width="100%" alt="BaTiO3 空间填充"></a><br><sub>BaTiO₃ · 空间填充</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/copper-111-space.png"><img src="docs/images/showcase/copper-111-space.png" width="100%" alt="Cu(111) 空间填充"></a><br><sub>Cu(111) · 空间填充</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/workbench-periodic.png"><img src="docs/images/showcase/workbench-periodic.png" width="100%" alt="周期晶体界面"></a><br><sub>周期晶体编辑界面</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/images/spectra/s16.png"><img src="docs/images/spectra/s16.png" width="100%" alt="拉曼 Stokes 副图"></a><br><sub>拉曼 Stokes 与主峰副图</sub></td>
    <td align="center" width="25%"><a href="docs/images/spectra/s20.png"><img src="docs/images/spectra/s20.png" width="100%" alt="水的 O-H 伸缩区"></a><br><sub>水的 O–H 伸缩区</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-orbital-levels.png"><img src="docs/images/showcase/dopamine-orbital-levels.png" width="100%" alt="多巴胺轨道能级"></a><br><sub>多巴胺分子轨道能级</sub></td>
    <td align="center" width="25%"><a href="docs/images/spectra/s06.png"><img src="docs/images/spectra/s06.png" width="100%" alt="ORCA 振子强度"></a><br><sub>ORCA 振子强度</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/images/spectra/s13.png"><img src="docs/images/spectra/s13.png" width="100%" alt="红外积分强度"></a><br><sub>红外积分强度</sub></td>
    <td align="center" width="25%"><a href="docs/images/spectra/s17.png"><img src="docs/images/spectra/s17.png" width="100%" alt="拉曼活性"></a><br><sub>拉曼活性</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/benzene-stack-iri-scatter.png"><img src="docs/images/showcase/benzene-stack-iri-scatter.png" width="100%" alt="IRI 散点"></a><br><sub>IRI 散点图</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-optimization-hollow.png"><img src="docs/images/showcase/dopamine-optimization-hollow.png" width="100%" alt="优化收敛曲线"></a><br><sub>多巴胺优化收敛曲线</sub></td>
  </tr>
</table>

</details>

---

## 四、内置 AI 助手、MCP / Skill 与现代仪器界面

- **内置 AI 助手**：支持接入多家主流模型服务商，与手动操作共用同一套科学状态、参数设置与撤销栈——用自然语言就能直接驱动建模、结构优化、构象搜索、找过渡态与 IRC 端点、算波函数和画表面静电势。
- **原生 MCP（120+ 工具）与独立 Skill**：开放完整 MCP 工具接口，并随软件附带可单独安装的 **Ester Studio Skill**（面板支持查看版本与一键复制同步提示词），让 Claude Code、Codex、Antigravity 等外部 AI Agent 装上即可按科学规范自动接管建模、计算与出图。
- **8 套昼夜双模皮肤 + 7 套克制动效 + 跨栏光纤**：出厂默认「苹果通透」，附带「宋瓷玉釉」「清透薄荷」「青岚科技」「晴空冰川」「温润 Bento」「极光薄纱」「精密工程」与三阶哑光暗黑 **Dark Studio**；动效默认「克制」档久看不晃眼，写 Gaussian / ORCA 输入时悬停参数卡会射出跨栏光纤直指对应关键词行。

<p align="center">
  <img src="docs/images/v221/v221-motion-fiber-demo.gif" width="100%" alt="昼夜换肤、液态滑块与输入页跨栏光纤联动实录">
  <br><sub>昼夜一键换肤 · 液态滑块弹性飞移 · 输入参数卡与右侧代码的跨栏光纤实时联动</sub>
</p>

---

## 下载与使用

下载 [Windows x64 安装程序（v2.2.7）](https://github.com/Ahey1/Ester-Studio/releases/download/v2.2.7/Ester-Studio-v2.2.7-Setup.exe) 运行即可一键完成安装，**免管理员权限**、免配 Python，也不依赖 WSL。

> **从 v2.2.1 便携版升级** 请将安装程序指向新目录，在向导中选择原 2.2.1 目录导入数据与环境。保留旧目录，确认新版本可用后再自行处理。更早的版本请先备份项目，再用安装程序新装。

| 类别 | 包含与配置方式 | 说明 |
| :--- | :--- | :--- |
| **安装内置** | `GFN0/1/2-xTB`、`GFN-FF` | 装好即算结构预优化、指尖形变、构象、波函数与基础势能面 |
| **按需一键装** | `AIMNet2` / `OrbMol-v2` / `PET-MAD` / `ORB-v3` / `AnySolv` | 在选型器或「全局设置 → 工具与文件」按需下载共享运行库与权重（支持国内镜像竞速、SHA-256 校验，激活后自动清缓存省约 2.7 GB；`ORB-v3` 与 `AIMNet2` 亦支持本地导入） |
| **用户自导权重 / 外部程序** | `MACE-MH-1`、`MACE-POLAR-1-M`、`Multiwfn`、`Gaussian`、`ORCA`、`g-xTB` | `MACE-MH-1` 与 `MACE-POLAR-1-M` 采用 ASL 学术许可，不内置亦不代托管，在卡片上游官方页（`MACE-MH-1` 附 GitHub 与 `hf-mirror` 链接）下载原版权重后本地校验导入；外部程序在设置里指定本机路径，`g-xTB` 请从[官方发布页](https://github.com/grimme-lab/g-xtb/releases)获取 |

- **从 2.2.3 至 2.2.6 正式版升级** 请在「全局设置 → 自动更新」检查更新。离线时可下载 [update.zip](https://github.com/Ahey1/Ester-Studio/releases/download/v2.2.7/Ester-Studio-v2.2.7-update.zip)，在「本地更新包」直接选择原 ZIP，无需解压。建议先保存项目。
- **源码** 下载 [2.2.7 应用源码](https://github.com/Ahey1/Ester-Studio/releases/download/v2.2.7/Ester-Studio-v2.2.7-app-source.zip)。第三方组件对应源码沿用 [2.2.3 固定归档](https://github.com/Ahey1/Ester-Studio/releases/download/v2.2.3/Ester-Studio-v2.2.3-source-code.zip)，路径与校验值见应用源码内的 `THIRD-PARTY-SOURCES.md`。

[所有历史版本](https://github.com/Ahey1/Ester-Studio/releases) · [B 站教程与实录](https://space.bilibili.com/3493133310495553) · [问题反馈与建议](https://github.com/Ahey1/Ester-Studio/issues)

---

### 社区移植版本（非官方社区维护）

以下版本均由社区成员独立修改与维护，**非官方发行，未获得原作者审核、科学验证或商业认可**；使用与分发请遵循各版本说明及本仓库 `LICENSE.txt` 的许可与声明要求：

- **[Lactone Studio](https://github.com/mcardZH/Lactone-Studio)**（维护者 [`mcardZH`](https://github.com/mcardZH)）：跨平台（macOS arm64/x64、Windows、Linux）非官方修改版，内置自包含 Python、原生 xTB、MolVec OCR 与跨平台 MCP 集成，安装包见其 [Releases](https://github.com/mcardZH/Lactone-Studio/releases)；维护者已在 [Issue #1](https://github.com/Ahey1/Ester-Studio/issues/1) 中向社区报备。
- **Ester Studio macOS arm64 社区移植**（维护者 [`KevinLu0713`](https://github.com/KevinLu0713)，基于官方 `v2.2.7`）：面向 Apple Silicon 的轻量移植（内嵌 Python 3.12 / RDKit 建模环境，支持 SSH / SSH+Slurm 远程 Linux 任务），对应源码与安装包见其[源码仓库](https://github.com/KevinLu0713/Ester-Studio-Mac)及 [Release](https://github.com/KevinLu0713/Ester-Studio-Mac/releases/tag/v2.2.7-kmac.1)。

---

## 引用与许可

发表论文时请写明实际使用的 Ester Studio 版本及所用于的步骤，并同时引用研究中使用的量化方法、神经网络势模型、外部程序与数据来源（软件右上角「导出文献」可一键核对与补录条目）。

> Zhang, Z. *Ester Studio*, version 2.2.7 [computer software]. GitHub, 2026. https://github.com/Ahey1/Ester-Studio/releases/tag/v2.2.7

```bibtex
@software{zhang2026esterstudio,
  author  = {Zhang, Zixuan},
  title   = {Ester Studio},
  version = {2.2.7},
  year    = {2026},
  url     = {https://github.com/Ahey1/Ester-Studio/releases/tag/v2.2.7}
}
```

Ester Studio 2.2.7 **非商业用途免费、源码公开**，商业用途须事先取得作者书面许可。条款见 [LICENSE.txt](LICENSE.txt)，第三方组件与模型权重沿用各自许可。

作者 **Zixuan Zhang** · 许可事务 `ddwz@sciyue.cn`

<details>
<summary><strong>展开本页示例图的计算参数与神经网络势参考文献</strong></summary>
<br>

- **电子结构与格点**：多巴胺用 GFN2-xTB 优化并计算波函数，使用 Multiwfn 生成轨道、静电势与总电子密度格点；轨道等值 ±0.030 bohr⁻³ᐟ²，密度与静电势表面 ρ = 0.001 e/bohr³。CUBE 2D 切片图分别取自香豆素 HOMO 波函数与尿嘧啶激发态电子密度格点。[GFN2-xTB](https://doi.org/10.1021/acs.jctc.8b01176) · [Multiwfn](https://doi.org/10.1002/jcc.22885)
- **神经网络势**：AIMNet2（[Chem. Sci. 2025](https://doi.org/10.1039/D4SC08572H) · [Angew. Chem. 2026](https://doi.org/10.1002/anie.202516763) · [Sci. Adv. 2026](https://doi.org/10.1126/sciadv.aea1557)）；OrbMol-v2 / ORB-v3（[arXiv:2504.06231](https://arxiv.org/abs/2504.06231)）；PET-MAD-1.6（[arXiv:2603.02089](https://arxiv.org/abs/2603.02089)）；MACE-MH-1（[arXiv:2510.25380](https://arxiv.org/abs/2510.25380)）；MACE-POLAR-1-M（[arXiv:2602.19411](https://arxiv.org/abs/2602.19411)）。
- **相互作用与分子表面**：苯二聚体取自 S66 并经 GFN2-xTB 优化绘制 IRI / IGMH；水笼取 Hirshfeld 权重 0.5 按 dₙₒᵣₘ 着色。[S66](https://doi.org/10.1021/ct2002946) · [IRI](https://doi.org/10.1002/cmtd.202100007) · [IGMH](https://doi.org/10.1002/jcc.26812) · [Hirshfeld](https://doi.org/10.1039/B818330A) · [指纹图](https://doi.org/10.1039/B203191B)
- **光谱与结构来源**：Gaussian 与 ORCA 实算结果（二乙烯基苯采用 cclib 公共测试数据）；UV-Vis 高斯展宽 0.24 eV，IR/Raman 洛伦兹展宽 20 cm⁻¹，Raman Stokes 532 nm / 298.15 K。晶体与小分子来源 [PubChem](https://pubchem.ncbi.nlm.nih.gov/)、[COD](https://www.crystallography.net/cod/)、[PDB 1L2Y](https://www.rcsb.org/structure/1L2Y)，外观参考 [VMD](https://doi.org/10.1016/0263-7855(96)00018-5) 与 [VESTA 3](https://doi.org/10.1107/S0021889811038970)。

</details>
