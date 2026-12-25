<h1 align="center">PCLI：A Progressively Compensated<br> Linear Indexer for Sparse Attention</h1>

<p align="center">
  Gramsci Li, Heng Xu, Lele Yang, Zhu Meng, Fei Su, and Zhicheng Zhao
</p>

<p align="center">
  <a href="./PCLI.pdf"><strong>Read the paper (PDF)</strong></a> &nbsp;·&nbsp; Code and reproduction scripts — <strong>Coming soon</strong>
</p>

## How PCLI selects keys

**PCLI** combines the index heads into one query vector using activation rates from earlier blocks of the same request. A single inner product per visible key produces a shortlist. **PCLI†** refines that shortlist before full reranking. It first corrects the heads whose approximation errors varied most across keys in the preceding block.

[![PCLI† in the GLM-5.3 prefill graph, showing the linear scan, two rounds of score correction, full reranking and feedback to the next block.](./Method.png)](./Method.png)

*At a later GLM-5.3 index layer, each round restores four more heads. The shortlist shrinks from 28,672 to 12,288 and then to 8,192 keys. All 32 heads score the remaining keys to select 2,048 positions for sparse attention.*

## Pareto frontiers

On 24 held-out LongBench v2 contexts, **PCLI† reduced mean relative attention output error from 0.162% to 0.035%** compared with direct reranking at the same estimated number of index dot products. We measured local error by replaying GLM-5.3 activations.

[![Pareto frontiers for PCLI, PCLI†, DoSA++, LISA† and ResMiSA on LongBench v2 and SWE-bench trajectories. The horizontal axis measures scoring work and the vertical axis measures relative attention output error.](./Pareto.png)](./Pareto.png)

*Points closer to the lower left use fewer dot products and produce less error. The top row covers all 21 index layers. The bottom row excludes layers 0–2. Open circles mark PCLI† with 8,192 keys entering full reranking.*

In the repeat capture shown in the upper-right panel, PCLI† reached **0.035%** error at **22.30%** of the native dot-product count. DoSA++ with 16,384 proposals reached **0.075%** error at **41.70%**. The paper reports hardware timings separately.
