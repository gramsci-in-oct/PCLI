# PCLI

**A Progressively Compensated Linear Indexer for Sparse Attention**

Gramsci Li, Heng Xu, Lele Yang, Zhu Meng, Fei Su, and Zhicheng Zhao

[Read the paper (PDF)](./PCLI.pdf) · **Code and reproduction scripts — Coming soon**

## Overview

Can a few index heads decide which keys deserve a full score? PCLI uses head activation rates from earlier query blocks to shortlist keys in a single linear scan. PCLI† then restores the nonlinear responses of a few heads at a time, narrowing the shortlist after each step. All heads score the remaining keys for final selection.

On 24 held-out LongBench v2 contexts with GLM-5.3, PCLI† reduced mean relative attention output error from **0.162% to 0.035%** compared with direct reranking at the same estimated number of scoring inner products. This comparison measures local attention error on replayed activations.
