---
layout: post
title: "Divide and Conquer: Binary Search and Sorting"
title_zh: "分治算法：二分搜索与排序"
date: 2020-03-01 15:05:55 +0700
author: Jiaxuan Tang
tags:
  - Python
  - Algorithms
description: 分治法的基本思想、主定理，以及二分搜索与几种经典排序的 Python 实现。
---

**Notes from the Coursera course Data Structures and Algorithms.** 分治法（divide and conquer）把问题拆成更小的子问题，分别求解后再合并。二分搜索、归并排序和快速排序都是典型例子。

## 主定理

递归式 `T(n) = a·T(n/b) + O(n^d)` 的时间复杂度可以通过比较 `d` 和 `log_b a` 得到：

- `d > log_b a`：`T(n) = O(n^d)`
- `d = log_b a`：`T(n) = O(n^d log n)`
- `d < log_b a`：`T(n) = O(n^(log_b a))`

## 二分搜索

二分搜索要求数组已经排好序。每次比较中间元素，就能排除一半的区间：

```python
def binary_search(a, low, high, key):
    if high < low:
        return -1
    mid = low + (high - low) // 2
    if a[mid] == key:
        return mid
    if key < a[mid]:
        return binary_search(a, low, mid - 1, key)
    return binary_search(a, mid + 1, high, key)
```

时间复杂度为 `O(log n)`。作为对比，线性搜索需要逐个检查，最坏情况是 `O(n)`：

```python
def linear_search(a, key):
    for i, value in enumerate(a):
        if value == key:
            return i
    return -1
```

## 排序中的分治

### 选择排序

选择排序每一轮都从未排序部分选出最小值，放到当前位置。它更接近「暴力枚举」，时间复杂度为 `O(n²)`：

```python
def selection_sort(a):
    for i in range(len(a)):
        min_index = i
        for j in range(i + 1, len(a)):
            if a[j] < a[min_index]:
                min_index = j
        a[i], a[min_index] = a[min_index], a[i]
    return a
```

### 归并排序

归并排序把数组对半拆分，分别排序后再合并。合并两个有序数组是线性的，因此总复杂度为 `O(n log n)`：

```python
def merge_sort(a):
    if len(a) <= 1:
        return a
    mid = len(a) // 2
    return merge(merge_sort(a[:mid]), merge_sort(a[mid:]))


def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

### 计数排序

计数排序不比较元素大小，而是统计每个值出现的次数。它只适用于非负整数，时间复杂度为 `O(n + k)`，其中 `k` 是最大值：

```python
def counting_sort(a):
    if not a:
        return []
    counts = [0] * (max(a) + 1)
    for value in a:
        counts[value] += 1

    result = []
    for value, count in enumerate(counts):
        result.extend([value] * count)
    return result
```

### 快速排序

快速排序选择一个基准值，把数组分成「小于等于基准」和「大于基准」两部分，再递归处理。平均复杂度为 `O(n log n)`，最坏情况（每次划分极不平衡）会退化为 `O(n²)`：

```python
def quick_sort(a, low, high):
    if low < high:
        pivot = partition(a, low, high)
        quick_sort(a, low, pivot - 1)
        quick_sort(a, pivot + 1, high)
    return a


def partition(a, low, high):
    pivot = a[low]
    j = low
    for i in range(low + 1, high + 1):
        if a[i] <= pivot:
            j += 1
            a[j], a[i] = a[i], a[j]
    a[low], a[j] = a[j], a[low]
    return j
```

## 复杂度对比

| 算法 | 平均时间 | 最坏时间 | 额外空间 | 稳定 |
| --- | --- | --- | --- | --- |
| 选择排序 | `O(n²)` | `O(n²)` | `O(1)` | 否 |
| 归并排序 | `O(n log n)` | `O(n log n)` | `O(n)` | 是 |
| 计数排序 | `O(n + k)` | `O(n + k)` | `O(n + k)` | 是 |
| 快速排序 | `O(n log n)` | `O(n²)` | `O(log n)` | 否 |

## 小结

分治的核心是「拆分、递归求解、合并」。二分搜索展示了如何用有序性把问题规模减半；归并和快速排序则展示了两种不同的拆分思路：前者先拆分再合并，后者先划分再递归。
