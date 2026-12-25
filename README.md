<h1 align="center">PCLI：A Progressively Compensated<br> Linear Indexer for Sparse Attention</h1>

<p align="center">
  Gramsci Li, Heng Xu, Lele Yang, Zhu Meng, Fei Su, and Zhicheng Zhao
</p>

<p align="center">
  <a href="./PCLI.pdf"><strong>Read the paper (PDF)</strong></a> &nbsp;·&nbsp; Code and reproduction scripts — <strong>Coming soon</strong>
</p>

## How PCLI selects keys

Both methods use activation rates from earlier query blocks to combine the index heads into a single query vector. One inner product per visible key gives the initial ranking. The two paths in **(a)** differ in how they narrow the candidate set before full reranking.

[![GLM-5.3 prefill at a later index layer. PCLI goes from scan (b) to reranking (d). PCLI† inserts two rounds of correction (c). Feedback (e) updates the next block.](./Method.png)](./Method.png)

- **PCLI (b → d)** sends all 28,672 shortlisted keys directly to the 32-head reranker in the wide configuration.
- **PCLI† (b → c → d)** restores four heads per round, reducing the pool to 12,288 and then 8,192 keys. Both paths use all 32 heads to select the final 2,048 positions.
- **Block feedback (e)** uses scores from before the final selection to estimate activation rates for the next scan. PCLI† also ranks heads by how much their residuals vary across keys, determining which heads to restore first in the next block.

## Pareto frontiers

On 24 held-out LongBench v2 contexts, **PCLI† reduced mean relative attention output error from 0.162% to 0.035%** at the same estimated dot-product count as a separate direct reranking control. This control reranks 13,312 keys in later layers. We measured local error by replaying GLM-5.3 activations.

[![Pareto frontiers for PCLI, PCLI†, DoSA++, LISA† and ResMiSA on LongBench v2 and SWE-bench trajectories. The horizontal axis measures scoring work and the vertical axis measures relative attention output error.](./Pareto.png)](./Pareto.png)

*Points closer to the lower left use fewer dot products and produce less error. The top row covers all 21 index layers. The bottom row excludes layers 0–2. Open circles mark PCLI† with 8,192 keys entering full reranking.*

In the repeat capture shown in the upper-right panel, PCLI† reached **0.035%** error at **22.30%** of the native dot-product count. DoSA++ with 16,384 proposals reached **0.075%** error at **41.70%**. The paper reports hardware timings separately.
