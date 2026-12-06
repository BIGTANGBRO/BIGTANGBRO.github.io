---
layout: post
title: "Numerical Integration: Midpoint, Trapezium and Simpson Rules"
title_zh: "数值积分：中点法、梯形法与 Simpson 法"
date: 2020-02-09 15:05:55 +0700
author: Jiaxuan Tang
tags:
  - Matlab
  - Numerical Methods
description: 用中点法、梯形法与 Simpson 法计算 sin(x)、|sin(x)| 和 sin²(x) 在 [0, 3π] 上的积分，并比较它们的精度。
---

**Notes from the Numerical Analysis coursework at Imperial College London.** 这篇笔记用 Matlab 比较三种数值积分方法。

## 三种方法

| 方法 | 近似公式 | 误差阶 |
| --- | --- | --- |
| 中点法 Midpoint | `h * Σ f(x_i + h/2)` | `O(h²)` |
| 梯形法 Trapezium | `h/2 * [f(a) + 2Σf(x_i) + f(b)]` | `O(h²)` |
| Simpson 法 | `h/3 * [f₀ + 4f₁ + 2f₂ + ... + 4f_{n-1} + fₙ]` | `O(h⁴)` |

其中 `h = (b - a) / n`。Simpson 法要求 `n` 为偶数，因为它每次把两个相邻区间合在一起，用二次函数近似被积函数。

## 试验设置

在区间 `[0, 3π]` 上分别对 `sin(x)`、`|sin(x)|` 和 `sin²(x)` 积分，取 `n = 25, 50, 100, 200`，比较三种方法的结果。

## Matlab 实现

```matlab
clear; clc;

a = 0;
b = 3*pi;
nList = [25, 50, 100, 200];

% 每一列依次对应 sin(x)、|sin(x)|、sin²(x)
IntMid  = zeros(numel(nList), 3);
IntTrap = zeros(numel(nList), 3);
IntSimp = zeros(numel(nList), 3);

for k = 1:numel(nList)
    n = nList(k);
    h = (b - a) / n;

    % 中点法
    for i = 0:n-1
        xm = a + h*(i + 0.5);
        IntMid(k,1) = IntMid(k,1) + h*sin(xm);
        IntMid(k,2) = IntMid(k,2) + h*abs(sin(xm));
        IntMid(k,3) = IntMid(k,3) + h*sin(xm)^2;
    end

    % 梯形法
    x = a + (0:n)*h;
    for i = 1:n
        IntTrap(k,1) = IntTrap(k,1) + h*(sin(x(i)) + sin(x(i+1)))/2;
        IntTrap(k,2) = IntTrap(k,2) + h*(abs(sin(x(i))) + abs(sin(x(i+1))))/2;
        IntTrap(k,3) = IntTrap(k,3) + h*(sin(x(i))^2 + sin(x(i+1))^2)/2;
    end

    % Simpson 法：i 为偶数时权重为 2，奇数时为 4，两端为 1
    for i = 0:n
        if i == 0 || i == n
            w = 1;
        elseif mod(i,2) == 0
            w = 2;
        else
            w = 4;
        end
        IntSimp(k,1) = IntSimp(k,1) + w*sin(x(i+1));
        IntSimp(k,2) = IntSimp(k,2) + w*abs(sin(x(i+1)));
        IntSimp(k,3) = IntSimp(k,3) + w*sin(x(i+1))^2;
    end
    IntSimp(k,:) = h/3 * IntSimp(k,:);
end

% 解析解
exact = [2, 6, 3*pi/2];

% 绝对误差
errMid  = abs(IntMid  - exact);
errTrap = abs(IntTrap - exact);
errSimp = abs(IntSimp - exact);
```

## 结果观察

- 随着 `n` 增大，三种方法都收敛到解析解 `2`、`6` 和 `3π/2`。
- Simpson 法的误差下降最快：误差阶为 `O(h⁴)`，而中点法和梯形法只有 `O(h²)`。在同样的 `n` 下，Simpson 通常已经非常接近解析解。
- `|sin(x)|` 在 `π` 的整数倍处不可导，属于不够光滑的被积函数，高阶方法的优势会因此打折扣；这也是为什么它比 `sin(x)` 和 `sin²(x)` 更难积准。

## 小结

对光滑函数，优先使用 Simpson 法；如果实现简单、精度要求不高，中点法或梯形法也足够。实际工程中还要考虑函数采样成本，而不是只看误差阶。
