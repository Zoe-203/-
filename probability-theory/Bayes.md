# 对贝叶斯公式的理解

## Odds（胜算）形式 
```math
\underbrace{\frac{P(H_1\mid D)}{P(H_0\mid D)}}_{\text{后验 odds}}=\underbrace{\frac{P(H_1)}{P(H_0)}}_{\text{先验 odds}}\cdot\underbrace{\frac{P(D\mid H_1)}{P(D\mid H_0)}}_{\text{似然比}}
```

## Extra Conditioning Form

```math
\boxed{
P(H\mid D,K)
=
\frac{P(D\mid H,K)\,P(H\mid K)}
{P(D\mid K)}
}
```

实则仍然是胜算形式的想法。

```math
\frac{P(H\mid D,K)}{P(D\mid D,K)}
=
\frac{P(H\mid K)}{P(D\mid K)}
\cdot
\frac{P(D\mid H,K)}{P(D\mid D,K)}
```

本质都是根据新证据的似然比不断进行贝叶斯更新。




