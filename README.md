# pi-SUB
Physics-informed synthetic underwater benchmark framework (pi-SUB) generated dataset comprising of paired synthetic underwater--reference images spanning shallow-to-deep and coastal-to-oceanic environments.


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
\begin{table}[htbp]
    \centering
    \caption{Cluster-wise and global FID against real distributions (UIEB + RUIE + SQUID + OceanDark + FishTrac).
    Lower is better. Best per column in \cellcolor{best}{cyan}.}
    \setlength{\tabcolsep}{4.5pt}
    \begin{tabular}{lccccccccc}
        \toprule
        Dataset & C1 & C2 & C3 & C4 & C5 & C6 & C7 & Global \\
        \midrule
        SUID & 278 & 348 & 258 & 207 & 274 & 355 & 258 & 230 \\
        SUIEB & 254 & 248 & 316 & --- & 290 & 394 & 215 & 192 \\
        PHISWID & 291 & 271 & 278 & 256 & 392 & --- & 272 & 227 \\
        Syrea &\cellcolor{second}{249} &\cellcolor{second}{235} &\cellcolor{second}{232} & \cellcolor{second}{203} &\cellcolor{second}{234} &\cellcolor{second}{262} &\cellcolor{second}{225} &\cellcolor{second}{176} \\

        \textbf{$\pi$-SUB} &\cellcolor{best}{\textbf{192}} &\cellcolor{best}{\textbf{196}} &\cellcolor{best}{\textbf{126}} &\cellcolor{best}{\textbf{105}} &\cellcolor{best}{\textbf{183}} &\cellcolor{best}{\textbf{232}} &\cellcolor{best}{\textbf{142}} &\cellcolor{best}{\textbf{95}}\\
        \bottomrule
    \end{tabular}  \label{tab:fid_clusters}
\end{table}

OOD

Perceptual Clustering

SIFT Matching
