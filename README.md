# $\pi$-SUB (Code base will be released soon)
$\pi$-SUB is a physics-informed synthetic underwater benchmark framework that generates hyper-realistic paired underwater images using measured Jerlov optical properties, depth-dependent radiative transfer, and biologically driven optical phenomena, enabling reproducible training and evaluation of generalizable UIE models.


<p align="center">
  <img src="pisub.png" alt="Ablation Study" width="400" height="500">
</p>

The framework makes three principal contributions:

1. A physically consistent degradation pipeline that models depth-dependent downwelling irradiance, biological optical processes including chlorophyll-a absorption, CDOM, and fluorescence, together with forward and backward environmental scattering across all ten Jerlov water types.
2. A comprehensive paired benchmark accompanied by complete physical metadata.
3. A two-axis validation methodology based on *hyper-realism* and *generalizability*.

<!-- # Degradation with Depth Variation of different water types

<p align="center">
  <img src="Media/depth_prog.png" alt="Ablation Study" width="500" height="300">
</p> -->


# $\pi$-SUB Generated Images 


<p align="center">
  <img src="Media/type1&1C.png" alt="Ablation Study" width="500" height="400">
</p>

# Hyper-realism

Per-Cluster Grid
<p align="center">
  <img src="Media/cluster_grid.png" alt="Ablation Study" width="600" height="600">
</p> 

# Evaluation
<!--
UIQM and NIQE
| Training Dataset | Avg. UIQM ($\uparrow$) | Avg. NIQE ($\downarrow$) |
| :--------------- | ---------------------: | -----------------------: |
| PHISWID          |                 3.0552 |                   7.1704 |
| Syrea            |                 2.9079 |                   4.8312 |
| **$\pi$-SUB**    |             **3.1829** |               **3.6725** |

| Compared with | UIQM Improvement ($\uparrow$) | NIQE Reduction ($\downarrow$) |
| :------------ | ----------------------------: | ----------------------------: |
| **PHISWID**   |                    **+4.18%** |                    **48.78%** |
| **Syrea**     |                    **+9.46%** |                    **23.98%** |
-->

FID
| **Dataset**            |  **C1** |  **C2** |  **C3** |  **C4** |  **C5** |  **C6** |  **C7** | **Global** |
| ---------------------- | ------: | ------: | ------: | ------: | ------: | ------: | ------: | ---------: |
| SUID                   |     278 |     348 |     258 |     207 |     274 |     355 |     258 |        230 |
| SUIEB                  |     254 |     248 |     316 |       — |     290 |     394 |     215 |        192 |
| PHISWID                |     291 |     271 |     278 |     256 |     392 |       — |     272 |        227 |
| **Syrea** *(2nd best)* | **249** | **235** | **232** | **203** | **234** | **262** | **225** |    **176** |
| **$\pi$-SUB** *(Best)*     | **192** | **196** | **126** | **105** | **183** | **232** | **142** |     **95** |

<!--
# SIFT Matching

![Images](Media/sift.png) -->

# Ablation of $\pi$--SUB

![Ablation](Media/ablation.png)

| **Variant**       | **UIQM ↑** | **NIQE ↓** |
| ----------------- | ---------: | ---------: |
| Base              |     2.8713 |     4.7283 |
| Base + Bio        |     3.1138 |     3.7961 |
| Base + Haze       |     3.0941 |     3.9254 |
| Base + SP         |     2.9851 |     4.3382 |
| **Full** *(Best)* | **3.1829** | **3.4129** |

# Data 
The dataset is available on the following websites:
1. [IEEE DataPort](https://ieee-dataport.org/documents/p-sub-physics-informed-synthetic-underwater-benchmark-dataset-underwater-image)
2. [Huggingface](https://huggingface.co/datasets/rajinimakam/pi-SUB/tree/main)



# Citation
```tex
@article{maddali2026,
      title={$\pi$-SUB: A Physics-Informed Synthetic Underwater Benchmark Dataset for Underwater Image Enhancement}, 
      author={Namritha Lasyapriya Maddali and Rajini Makam and Suresh Sundaram and Narasimhan Sundararajan},
      year={2026},
      eprint={2608.10589},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2608.10589} 
}
```
