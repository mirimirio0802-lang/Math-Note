# 线性代数 03：向量基础（Vector Basics）

> **学习状态：进行中**
>
> 本笔记按学习进度持续补充。当前记录截至 2026-12-17；已学习向量基础、线性组合、线性相关与无关、张成空间、向量空间与子空间、基与维数，以及坐标表示与基变换的核心概念和二维计算。正交与投影尚未学习，向量模块仍在进行中。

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

## 八、张成空间（Span）

### 1. 定义

一组向量的**张成空间（Span）**，是由这组向量所有可能的线性组合构成的集合。

对于向量 $v_1,v_2,\ldots,v_k$：

```math
\mathrm{Span}\{v_1,\ldots,v_k\}
=\{c_1v_1+\cdots+c_kv_k\mid c_i\in\mathbb R\}
```

也可以直观理解为：给定这些向量，允许它们任意数乘、再相加，最终能够到达的所有位置。

### 2. 二维空间中的例子

- 两个线性无关的二维向量可以张成整个 $\mathbb R^2$。
- 两个非零且线性相关的二维向量，只能张成一条经过原点的直线。
- 如果两个向量都沿水平方向，那么它们的任意线性组合仍然满足纵坐标为 0，因此只能张成水平直线。
- 一个水平向量和一个竖直向量方向独立，可以张成整个二维平面。

### 3. 增加向量不一定扩大 Span

如果：

```math
c=a+b
```

那么 $c$ 已经可以由 $a,b$ 线性组合得到。把 $c$ 加入向量组，不会扩大原来的张成空间。

**核心理解：** Span 关注的是一组向量能够覆盖哪些方向和位置，而不是向量的数量本身。

## 九、向量空间与子空间（Vector Space & Subspace）

### 1. 子空间的含义

子空间是一个向量空间内部的子集合，并且这个集合本身也满足向量空间所需的基本运算条件。

判断一个集合 $W$ 是否为子空间，重点检查以下三个条件：

1. **包含零向量：** 零向量必须属于 $W$。
2. **加法封闭：** 如果 $u,v\in W$，那么 $u+v\in W$。
3. **数乘封闭：** 如果 $u\in W$、$c\in\mathbb R$，那么 $cu\in W$。

“封闭”的意思是：在集合内进行规定的运算，结果仍然留在这个集合内。

### 2. 二维空间中的直线例子

以下经过原点的直线都是 $\mathbb R^2$ 的子空间：

- $y=0$：水平直线。
- $x=0$：竖直直线。
- $y=3x$。
- $x=2y$。

例如，$y=3x$ 上的向量可以写成：

```math
\begin{pmatrix}x\\3x\end{pmatrix}
=x\begin{pmatrix}1\\3\end{pmatrix}
```

它包含零向量，并且加法和数乘后仍然满足 $y=3x$。

以下直线不是子空间：

- $x+y=1$。
- $y=2x+1$。
- $x+y=5$。

原因是它们都不经过原点，因此不包含零向量。

**注意：** 整个 $\mathbb R^2$ 也是它自己的子空间，并且当然包含零向量。

## 十、基与维数（Basis & Dimension）

### 1. 基（Basis）的定义

一组向量要成为某个空间的基，必须同时满足：

1. 这组向量能够张成整个空间（Span）。
2. 这组向量线性无关（Linear Independence）。

因此可以记为：

```math
\mathrm{Basis}=\mathrm{Span}+\mathrm{Linear\ Independence}
```

基不要求向量互相垂直，也不要求向量必须沿着坐标轴。

### 2. 二维空间中的基

标准基：

```math
e_1=\begin{pmatrix}1\\0\end{pmatrix},
\quad
e_2=\begin{pmatrix}0\\1\end{pmatrix}
```

另一组同样有效的基：

```math
u_1=\begin{pmatrix}1\\1\end{pmatrix},
\quad
u_2=\begin{pmatrix}1\\-1\end{pmatrix}
```

这两组向量都线性无关，并且都能张成整个二维平面。

如果：

```math
c=a+b
```

那么 $a,b,c$ 虽然仍然可以张成整个二维平面，但三个向量线性相关，因此它们**不是一组基**。

### 3. 维数（Dimension）

维数是一个空间的一组基中所包含的向量数量，也可以理解为这个空间拥有多少个独立方向。

```math
\dim(\mathbb R^2)=2,\quad
\dim(\mathbb R^3)=3,\quad
\dim(\mathbb R^4)=4
```

例如：

- 一条经过原点的直线只需要一个非零向量作为基，因此维数为 1。
- 三维空间中的一个平面需要两个线性无关向量作为基，因此维数为 2。
- 整个三维空间需要三个线性无关向量作为基，因此维数为 3。

### 4. 三维空间中的标准基

```math
e_1=\begin{pmatrix}1\\0\\0\end{pmatrix},
\quad
e_2=\begin{pmatrix}0\\1\\0\end{pmatrix},
\quad
e_3=\begin{pmatrix}0\\0\\1\end{pmatrix}
```

这三个向量互相线性无关，并且能够张成整个 $\mathbb R^3$。

### 5. 子空间的维数与所在空间的维数不同

例如：

```math
W=\left\{
\begin{pmatrix}x\\y\\0\end{pmatrix}
\middle|x,y\in\mathbb R
\right\}
```

$W$ 位于三维空间中，但它本身只是 $z=0$ 平面。它的一组基是：

```math
\begin{pmatrix}1\\0\\0\end{pmatrix},
\quad
\begin{pmatrix}0\\1\\0\end{pmatrix}
```

所以 $\dim(W)=2$，而不是 3。

再例如：

```math
W=\left\{
\begin{pmatrix}0\\0\\z\end{pmatrix}
\middle|z\in\mathbb R
\right\}
```

它是三维空间中的 $z$ 轴，一组基为：

```math
\begin{pmatrix}0\\0\\1\end{pmatrix}
```

因此 $\dim(W)=1$。

### 6. $\mathbb R^n$ 中向量数量与基的关系

- 在 $\mathbb R^n$ 中，恰好 $n$ 个线性无关向量构成一组基。
- 少于 $n$ 个向量，不可能张成整个 $\mathbb R^n$。
- 多于 $n$ 个向量，一定线性相关。

**核心提醒：** 判断子空间的维数，要看子空间本身有多少个独立方向，而不是只看它处于几维空间中。

## 十一、本阶段练习记录

本阶段已经完成的课堂练习：

1. 判断向量的方向与分量正负。
2. 计算二维向量的长度（模）。
3. 根据点积判断两个非零向量是否垂直。
4. 计算向量的线性组合。
5. 区分点积、逐元素乘法和外积。
6. 判断二维向量组是否线性相关。
7. 根据向量方向判断 Span 是直线还是整个平面。
8. 判断简单集合是否满足子空间条件。
9. 根据基向量的数量判断空间维数。
10. 区分三维空间中的直线、平面与整个空间各自的维数。


## 十二、坐标表示与基变换（Coordinates & Change of Basis）

### 1. 同一个向量可以有不同坐标

向量本身与坐标表示不是同一个概念。

- **向量**：被描述的对象，本身不因坐标系改变而改变。
- **基（Basis）**：描述空间时选用的一组基本方向。
- **坐标**：相对于某一组基，表示向量需要的系数。

因此，同一个向量在不同基下可以有不同坐标。改变的是参照基，不是向量本身。

### 2. 用线性组合表示新基坐标

设二维空间中的一组新基为：

```math
a=\begin{pmatrix}1\\1\end{pmatrix},
\quad
b=\begin{pmatrix}1\\-1\end{pmatrix}
```

若目标向量为：

```math
v=\begin{pmatrix}3\\1\end{pmatrix}
```

设：

```math
v=c_1a+c_2b
```

比较分量得到：

```math
c_1+c_2=3,\quad c_1-c_2=1
```

解得：

```math
c_1=2,\quad c_2=1
```

所以标准坐标为 `(3,1)^T`，而新基坐标为 `(2,1)^T`。验证：

```math
2\begin{pmatrix}1\\1\end{pmatrix}
+\begin{pmatrix}1\\-1\end{pmatrix}
=\begin{pmatrix}3\\1\end{pmatrix}
```

### 3. 基矩阵（Basis Matrix）

把基向量依次作为矩阵的列：

```math
P=[a\ b]
=\begin{pmatrix}1&1\\1&-1\end{pmatrix}
```

一般来说，二维基的两个向量作为两列组成基矩阵。基向量的排列顺序必须与坐标系数的顺序一致。

若 `[v]_B` 表示向量 `v` 在基 `B` 下的坐标，则：

```math
v=P[v]_B
```

这表示：**新基坐标乘以基矩阵，得到标准坐标。**

例如：

```math
\begin{pmatrix}1&1\\1&-1\end{pmatrix}
\begin{pmatrix}2\\1\end{pmatrix}
=\begin{pmatrix}3\\1\end{pmatrix}
```

### 4. 逆矩阵与反向坐标变换

如果已知标准坐标，想求新基坐标，则使用基矩阵的逆矩阵：

```math
[v]_B=P^{-1}v
```

- `P`：新基坐标 → 标准坐标。
- `P^{-1}`：标准坐标 → 新基坐标。

矩阵的逆矩阵满足：

```math
PP^{-1}=P^{-1}P=I
```

其中 `I` 是单位矩阵。

### 5. 二阶矩阵的行列式与逆矩阵

对于：

```math
A=\begin{pmatrix}a&b\\c&d\end{pmatrix}
```

行列式：

```math
\det(A)=ad-bc
```

当 `ad-bc\neq0` 时，逆矩阵存在：

```math
A^{-1}=\frac{1}{ad-bc}
\begin{pmatrix}d&-b\\-c&a\end{pmatrix}
```

若行列式为 0，则矩阵不可逆。

例子：

```math
P=\begin{pmatrix}2&1\\1&1\end{pmatrix}
```

```math
\det(P)=2\times1-1\times1=1
```

```math
P^{-1}=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}
```

已知标准坐标：

```math
v=\begin{pmatrix}5\\3\end{pmatrix}
```

则新基坐标：

```math
[v]_B=P^{-1}v
=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}
\begin{pmatrix}5\\3\end{pmatrix}
=\begin{pmatrix}2\\1\end{pmatrix}
```

也可以反向验证：

```math
P[v]_B
=\begin{pmatrix}2&1\\1&1\end{pmatrix}
\begin{pmatrix}2\\1\end{pmatrix}
=\begin{pmatrix}5\\3\end{pmatrix}
```

### 6. 符号速查表

| 符号 | 含义 |
|---|---|
| `a,b` | 基向量 |
| `P=[a\ b]` | 基矩阵，基向量按列排列 |
| `v` | 向量的标准坐标表示 |
| `[v]_B` | 向量在基 `B` 下的坐标 |
| `P^{-1}` | 将标准坐标转换为新基坐标的矩阵 |
| `\det(P)` | 基矩阵的行列式，用于判断是否可逆 |

### 7. 本次学习练习记录（2026-12-17）

- 已正确完成多组二维新基坐标计算，例如：
  - 基向量 `(1,1)^T`、`(1,-1)^T`，标准向量 `(4,2)^T`，新基坐标为 `(3,1)^T`。
  - 基向量 `(2,1)^T`、`(1,1)^T`，标准向量 `(5,3)^T`，新基坐标为 `(2,1)^T`。
- 已掌握基矩阵的列排列规则、行列式、二维逆矩阵公式，以及两个方向的坐标转换。
- 符号辨认练习中，能够识别 `P`、`P^{-1}`、`\det(P)` 和 `[v]_B` 的含义。
- 在综合选择练习中，已作答 4/6 题，其中 2 题正确、2 题错误；另有 2 题未作答。错误主要提示需要继续巩固“标准坐标”和“新基坐标”的区分。该练习未完成，不记录为完整测试成绩。

### 8. 本节核心总结

- 同一个向量在不同基下可以有不同坐标，向量本身不变。
- 基矩阵由基向量按列组成。
- `v=P[v]_B`：新基坐标转换为标准坐标。
- `[v]_B=P^{-1}v`：标准坐标转换为新基坐标。
- 二阶矩阵行列式为 `ad-bc`；行列式非零时逆矩阵存在。
- 计算后可以用 `P[v]_B=v` 反向验证结果。

## 十三、下一阶段待学习内容

以下内容尚未完成，后续学习后继续补充本文件：

1. **正交与投影（Orthogonality & Projection）**：向量的垂直关系、正交向量组、投影及其计算。
2. **向量模块综合复习与测试**：完成知识串联、错题回顾和模块测试。

完成上述内容后，再整理并确认向量模块完成。

## 十四、本阶段核心总结

- 向量可以表示方向和大小，也可以作为有序数字列表参与运算。
- 向量加法要求维度相同；数乘作用于每个分量。
- 向量的模表示长度。
- 点积结果是标量，可用于判断两个非零向量的夹角关系。
- 点积、逐元素乘法、外积是不同运算，结果类型也不同。
- 线性组合是对向量进行数乘后相加。
- 线性相关意味着存在冗余的向量信息；线性无关意味着每个向量都提供独立信息。
- Span 是一组向量所有线性组合构成的集合。
- 子空间需要包含零向量，并且对加法和数乘封闭。
- 基必须同时满足张成整个空间和线性无关。
- 维数等于一组基中向量的数量，表示空间中的独立方向数。

> **学习状态备注：** 本文是进行中的学习笔记。截至 2026-12-17，已完成 Span、子空间、基与维数，以及坐标表示与基变换的核心学习；正交与投影及向量模块综合复习仍待完成。
