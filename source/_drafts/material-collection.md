---
title: 材质模型整理
date: 2026-12-28
---

## 关系图

TODO: mermaid docs

## 折射率

IOR = 2 意味着是 1/2 光速。实际来源于介质内 Maxwell 方程，其中平面波解的波速是和 IOR 相关的？//这里为啥只有电介质的 eta，没有别的



## Lambertian

$$
f(p, w_i, w_o) = \frac{1}{\pi}
$$
聚四氟乙烯的 BRDF 比较接近完美漫反射。


## Perfect Specular - Fresnel

$$
\begin{aligned}
\eta &= \eta_t / \eta_i \\

\omega_t &= - \frac{\omega_i}{\eta} + \left[ \frac{(\omega_i \cdot \mathbf n )}{\eta} - \cos \theta_t \right] \mathbf n \\

F_r &= \frac{1}{2} \left( r_{||}^2 + r_{\perp}^2 \right) 
= \frac{1}{2} \left[ \left( \frac{\eta \cos \theta_i - \cos \theta_t}{\eta \cos \theta_i + \cos \theta_t} \right)^2 + \left( \frac{\cos \theta_i - \eta \cos \theta_t}{ \cos \theta_i + \eta \cos \theta_t } \right)^2 \right] \\

f_r(p, w_o, w_i) &= F_r(w_r) \frac{\delta(\omega_i - \omega_r)}{|\cos \theta_r|}

\end{aligned}
$$

### Schlick 近似

$$F_0 = \left(\frac{\eta_i - \eta_t}{\eta_i + \eta_t}\right)^2$$

$$F_{Schlick}(\omega_i, \mathbf{n}) = F_0 + (1 - F_0)(1 - (\omega_i \cdot \mathbf{n}) )^5$$


<details>
<summary>推导</summary>
https://www.pbr-book.org/4ed/Reflection_Models/Conductor_BRDF
需要点注意力，delta 函数积分多出来个项

</details>


## 简单透射

$$
f(w_i, w_o) = \frac{\eta_o^2}{\eta_i^2} \cdot \frac{(1 - F_r(w_i, w_o))}{| \cos(\theta_i)|}
$$


<details>
<summary>推导</summary>
123123123

</details>

## Thin Dielectric BSDF

$$
\begin{aligned}
R' &= R + TRT + TRRRT + ... = R + \frac{T^2 R}{1 - R^2} \\
T' &= 1 - R'
\end{aligned}
$$

相当于给 Reflectance 增加一项。相应的 T' 可以简单计算下。

## Microfacet

https://www.pbr-book.org/4ed/Reflection_Models/Roughness_Using_Microfacet_Theory