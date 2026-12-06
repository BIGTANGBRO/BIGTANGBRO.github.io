---
layout: post
title: "Greedy Algorithms: Building the Largest Number"
title_zh: "贪心算法：拼接最大数"
date: 2020-02-20 15:05:55 +0700
author: Jiaxuan Tang
tags:
  - Python
  - Algorithms
description: 贪心算法的基本思路，以及一个很容易写错的例子：把一组数字拼成最大的数。
---

**Notes from the Coursera course Data Structures and Algorithms.** 这篇笔记用「拼接最大数」说明贪心算法里比较规则的重要性。

## 贪心的基本思路

贪心算法在每一步都选择当前看起来最好的方案，并且不回溯。它实现简单、通常也很快，但只有当问题满足「局部最优能推出全局最优」时，贪心解才是正确的。因此，难点往往不是写循环，而是证明比较规则是对的。

## 例子：拼接出最大的数

给定一组非负整数，把它们按某种顺序拼接成一个最大的数。

直觉是按数值从大到小排序，但这对 `[9, 97]` 不成立：

- 按数值降序：`97` + `9` = `979`
- 正确结果：`9` + `97` = `997`

所以比较规则不应该是 `a > b`，而应该是「`a` 拼在 `b` 前面是否比 `b` 拼在 `a` 前面更大」，也就是比较 `str(a) + str(b)` 和 `str(b) + str(a)`。

## Python 实现

```python
from functools import cmp_to_key


def largest_number(nums):
    def compare(a, b):
        ab = str(a) + str(b)
        ba = str(b) + str(a)
        if ab > ba:
            return -1
        if ab < ba:
            return 1
        return 0

    ordered = sorted(nums, key=cmp_to_key(compare))
    result = "".join(str(n) for n in ordered)

    # 处理 [0, 0, 0] 这类全零输入
    return "0" if result.lstrip("0") == "" else result


if __name__ == "__main__":
    print(largest_number([1, 2, 3, 5, 1, 3, 8]))  # 8533211
    print(largest_number([9, 97]))                # 997
    print(largest_number([0, 0, 0]))              # 0
```

## 复杂度

排序需要 `O(n log n)` 次比较，每次比较会拼接两个字符串，代价与数字位数 `L` 有关，因此总时间复杂度可以写成 `O(n log n · L)`。除了排序结果之外不需要额外空间。

## 小结

贪心算法的关键是找到正确的局部比较规则。像「按数值降序」这种看似自然的做法，在 `[9, 97]` 上就会失效；把比较对象换成拼接后的字符串，问题才真正变成可以贪心求解的形式。
