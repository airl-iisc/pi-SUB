# pi-SUB
π-SUB is a physics-informed synthetic underwater benchmark framework that generates hyper-realistic paired underwater images using measured Jerlov optical properties, depth-dependent radiative transfer, and biologically driven optical phenomena, enabling reproducible training and evaluation of generalizable UIE models.

![Architecture](pisub.png)

The framework makes three principal contributions:

(i) a physically consistent degradation pipeline that models depth-dependent downwelling irradiance, biological optical processes including chlorophyll-\emph{a} absorption, CDOM, and fluorescence, together with forward and backward environmental scattering across all ten Jerlov water types.
(ii) a comprehensive paired benchmark accompanied by complete physical metadata. 
(iii) a two-axis validation methodology based on \emph{hyper-realism} and \emph{generalizability}.


# Evaluation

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


FID
| **Dataset**            |  **C1** |  **C2** |  **C3** |  **C4** |  **C5** |  **C6** |  **C7** | **Global** |
| ---------------------- | ------: | ------: | ------: | ------: | ------: | ------: | ------: | ---------: |
| SUID                   |     278 |     348 |     258 |     207 |     274 |     355 |     258 |        230 |
| SUIEB                  |     254 |     248 |     316 |       — |     290 |     394 |     215 |        192 |
| PHISWID                |     291 |     271 |     278 |     256 |     392 |       — |     272 |        227 |
| **Syrea** *(2nd best)* | **249** | **235** | **232** | **203** | **234** | **262** | **225** |    **176** |
| **π-SUB** *(Best)*     | **192** | **196** | **126** | **105** | **183** | **232** | **142** |     **95** |


SIFT Matching
