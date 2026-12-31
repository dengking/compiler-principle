# GPU

 - 峰值算力（peak compute）= 每拍 MAC（multiply-accumulate，乘累加）数 × 2 × 主频，其中位宽（bit width）决定同一阵列在不同精度下的吞吐倍数；
- 峰值带宽（peak bandwidth）= HBM 通道数 × 位宽 × 速率；
- 二者之比就是这台机器的 ridge point（拐点算力比）。H100 SXM5 约 3.35 TB/s HBM3、约 989 TFLOPS BF16 稠密（dense），ridge point 约 300 FLOP/Byte。**任何想把利用率显著提上去的优化，第一步都是先把这个数算出来。**