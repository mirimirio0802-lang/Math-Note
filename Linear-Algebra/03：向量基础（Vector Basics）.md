# 线性代数 03：向量基础（Vector Basics）

> **学习状态：进行中**
>
> 本笔记按学习进度持续补充。当前记录截至 2026-12-15；张成空间、子空间、基与维数等内容尚未学习，后续继续添加。

## 一、什么是向量（Vector）？

向量是一组按顺序排列的数，可以用来表示位置变化、方向和大小。

例如：

<pre>
| 3 |
| 2 |
</pre>

可以表示向右移动 3 个单位、向上移动 2 个单位。

### 标量与向量

- **标量（Scalar）**：一个普通数字，例如 3、-2、0.5。
- **向量（Vector）**：由多个有顺序的分量组成，例如 (3, 2)。

### 行向量与列向量

行向量：

<pre>
| 1  2  3 |
</pre>

列向量：

<pre>
| 1 |
| 2 |
| 3 |
</pre>

- 行向量只有一行，列向量只有一列。
- 在线性代数中，通常默认使用列向量。

### 向量的维度

向量的维度通常指它包含的分量数量。

例如：

- (2, 5) 是二维向量。
- (1, 3, 4) 是三维向量。

注意：向量的维度（分量数量）与矩阵的“行数 × 列数”写法不同。

## 二、向量的基本运算

### 1. 向量加法

相同维度的向量可以对应分量相加。

例如：

<pre>
a = | 1 |     b = | 3 |
    | 2 |         | 4 |

a + b = | 1 + 3 | = | 4 |
        | 2 + 4 |   | 6 |
</pre>

**规则：** 只有维度相同的向量才能相加，逐个对应分量相加。

### 2. 向量数乘

用一个标量乘以向量的每个分量。

例如：

<pre>
a = | 2 |
    | 3 |

2a = | 2 × 2 | = | 4 |
     | 2 × 3 |   | 6 |
</pre>

如果标量是负数，向量的每个分量也都要乘以这个负数。

## 三、向量的几何意义与长度（模）

向量不仅是数字列表，也可以表示平面或空间中的方向和大小。

例如，从原点出发，向右移动 3 个单位、向上移动 4 个单位，可以表示为：

<pre>
a = | 3 |
    | 4 |
</pre>

向量的长度称为**模（Norm / Magnitude）**，二维向量的长度可以使用勾股定理计算：

```math
|a| = \sqrt{x^2+y^2}
```

例子：

```math
a=\begin{pmatrix}3\\4\end{pmatrix}
```

```math
|a|=\sqrt{3^2+4^2}=\sqrt{25}=5
```

学习记录：对于向量 (6, 8)，其模为 10。

## 四、向量点积（Dot Product / Inner Product）

对于两个同维度的实数向量：

```math
a=\begin{pmatrix}a_1\\a_2\end{pmatrix},
\quad
b=\begin{pmatrix}b_1\\b_2\end{pmatrix}
```

点积定义为：

```math
a\cdot b=a_1b_1+a_2b_2
```

**计算方法：对应分量分别相乘，再把乘积相加。**

例子：

```math
a=\begin{pmatrix}2\\3\end{pmatrix},
\quad
b=\begin{pmatrix}4\\5\end{pmatrix}
```

```math
a\cdot b=2\times4+3\times5=23
```

点积的结果是一个**标量**，不是向量。

### 点积的几何意义

```math
a\cdot b=|a||b|\cos\theta
```

其中 $\theta$ 是两个非零向量之间的夹角。

由此可以判断：

- 点积大于 0：夹角为锐角。
- 点积等于 0：两个非零向量互相垂直（正交）。
- 点积小于 0：夹角为钝角。

特别注意：

```math
a\cdot b=0 \iff a\perp b
```

这里讨论的是两个**非零向量**。

### 点积的矩阵表示

如果 a、b 都写成列向量，那么：

```math
a\cdot b=a^Tb
```

例如：

```math
\begin{pmatrix}1&2\end{pmatrix}
\begin{pmatrix}3\\4\end{pmatrix}
=1\times3+2\times4=11
```

## 五、向量的几种“相乘”方式

向量相乘并不是只有一种规则，必须看具体使用的是哪一种运算。

### 1. 点积（Dot Product）

对应分量相乘后求和，结果是标量。

### 2. 逐元素乘法（Hadamard Product）

对应位置分别相乘，结果仍是向量。

例如：

```math
\begin{pmatrix}1\\2\end{pmatrix}
\odot
\begin{pmatrix}3\\4\end{pmatrix}
=
\begin{pmatrix}3\\8\end{pmatrix}
```

### 3. 外积（Outer Product）

列向量乘以行向量，结果是矩阵。

例如：

```math
\begin{pmatrix}1\\2\end{pmatrix}
\begin{pmatrix}3&4\end{pmatrix}
=
\begin{pmatrix}3&4\\6&8\end{pmatrix}
```

### 与矩阵乘法的联系

矩阵乘法遵循维度规则：

```math
(m\times n)(n\times p)\rightarrow(m\times p)
```

点积可以写成行向量乘列向量；外积可以写成列向量乘行向量。

因此，向量的某些乘法可以看作特殊形式的矩阵乘法，但不能把点积、逐元素乘法和外积混为一谈。

## 六、向量的线性组合（Linear Combination）

给定若干向量，分别乘以标量系数，再将它们相加，得到的结果称为线性组合。

一般形式：

```math
v=c_1v_1+c_2v_2+\cdots+c_nv_n
```

例子：

```math
a=\begin{pmatrix}1\\2\end{pmatrix},
\quad
b=\begin{pmatrix}3\\1\end{pmatrix}
```

计算 $2a+3b$：

```math
2a+3b
=2\begin{pmatrix}1\\2\end{pmatrix}
+3\begin{pmatrix}3\\1\end{pmatrix}
```

```math
=\begin{pmatrix}2\\4\end{pmatrix}
+\begin{pmatrix}9\\3\end{pmatrix}
=\begin{pmatrix}11\\7\end{pmatrix}
```

学习练习：已知 $a=(2,1)^T$、$b=(1,3)^T$，则：

```math
2a-b=\begin{pmatrix}3\\-1\end{pmatrix}
```

## 七、线性相关与线性无关（Linear Dependence & Independence）

### 1. 线性相关

如果一组向量中，至少有一个向量可以由其他向量通过线性组合表示，那么这组向量线性相关。

例如：

```math
a=\begin{pmatrix}1\\2\end{pmatrix},
\quad
b=\begin{pmatrix}2\\4\end{pmatrix}
```

因为 $b=2a$，所以这两个向量线性相关。它们没有提供两个不同的方向。

### 2. 线性无关

如果一组向量中，没有任何一个向量可以由其他向量通过线性组合表示，那么这组向量线性无关。

例如：

```math
a=\begin{pmatrix}1\\0\end{pmatrix},
\quad
b=\begin{pmatrix}0\\1\end{pmatrix}
```

这两个向量分别沿着横轴和纵轴，不能互相通过数乘得到，因此线性无关。

### 3. 正式判断方法

考察齐次向量方程：

```math
c_1v_1+c_2v_2+\cdots+c_nv_n=0
```

- 如果只有所有系数都为 0 时等式成立，这组向量线性无关。
- 如果存在不全为 0 的系数也能使等式成立，这组向量线性相关。

### 本节练习记录

第一组：

```math
a=\begin{pmatrix}1\\2\end{pmatrix},
\quad
b=\begin{pmatrix}3\\6\end{pmatrix}
```

因为 $b=3a$，所以线性相关。

第二组：

```math
c=\begin{pmatrix}1\\2\end{pmatrix},
\quad
d=\begin{pmatrix}2\\1\end{pmatrix}
```

两个向量不在同一直线上，所以线性无关。

## 八、本阶段练习记录

本阶段已经完成的课堂练习：

1. 判断向量的方向与分量正负。
2. 计算二维向量的长度（模）。
3. 根据点积判断两个非零向量是否垂直。
4. 计算向量的线性组合。
5. 区分点积、逐元素乘法和外积。
6. 判断二维向量组是否线性相关。

## 九、下一阶段待学习内容

以下内容尚未完成，后续学习后继续补充本文件：

1. **张成空间（Span）**：一组向量通过线性组合能够表示哪些向量。
2. **向量空间与子空间（Vector Space & Subspace）**：向量集合需要满足什么条件。
3. **基与维数（Basis & Dimension）**：如何用最少的线性无关向量描述一个空间。
4. **坐标表示与基变换（Coordinates & Change of Basis）**：同一向量在不同基底下如何表示。
5. **正交与投影（Orthogonality & Projection）**：向量的垂直关系与投影计算。

完成上述内容后，再进行向量模块综合复习与整理。

## 十、本阶段核心总结

- 向量可以表示方向和大小，也可以作为有序数字列表参与运算。
- 向量加法要求维度相同；数乘作用于每个分量。
- 向量的模表示长度。
- 点积结果是标量，可用于判断两个非零向量的夹角关系。
- 点积、逐元素乘法、外积是不同运算，结果类型也不同。
- 线性组合是对向量进行数乘后相加。
- 线性相关意味着存在冗余的向量信息；线性无关意味着每个向量都提供独立信息。

> **学习状态备注：** 本文是进行中的学习笔记，不代表向量模块已经全部完成。后续每次学习后，继续补充例题、概念和练习记录。
