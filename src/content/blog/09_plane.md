---
title: '图形学基础：平面'
description: '平面的隐式方程与 d 的几何意义、三种构造方式、有符号距离与前 / 后判定、点到平面的投影'
pubDate: 2026-12-05
category: '图形学'
tags: ['图形学', '几何', '平面']
---

这是我「图形学基础」系列的第八篇。前几篇的图元都是「有限」的——球、圆柱、圆锥，一颗颗摆在空间里；本篇的平面画风突变：**一张无穷大的薄面**，用最简单的线性隐式方程描述。它也是图形学里出场率最高的隐式图元：视锥裁剪的六个面、反射用的镜面、BSP 空间划分的 splitting plane、脚下那块 XZ 地面，全是它。第四篇说过「不共线三点确定唯一平面」，本篇就来兑现这句话；第五篇埋下的「隐式表示」伏笔，也由平面给出最简单的注脚。

> 平面 = **法向量 + 距离系数**：一张线性隐式方程 $\vec{n}\cdot\vec{P}+d=0$ 圈定整张平面，方程值的正负天然把空间分成「前 / 后」两半。
> 本篇聚焦：**隐式方程与 $d$ 的几何意义**、**三种构造方式**，以及两个最高频查询——**有符号距离**与**前 / 后 / 上判定**。

---

## 目录

- [一、平面的定义](#一平面的定义)
  - [1.1 隐式方程](#11-隐式方程)
  - [1.2 d 的几何意义](#12-d-的几何意义)
  - [1.3 法向量归一化的意义](#13-法向量归一化的意义)
  - [1.4 代码表示：Plane](#14-代码表示plane)
- [二、构造平面](#二构造平面)
  - [2.1 点 + 法向量：fromPointNormal](#21-点--法向量frompointnormal)
  - [2.2 三点确定平面：fromThreePoints](#22-三点确定平面fromthreepoints)
- [三、点到平面的有符号距离](#三点到平面的有符号距离)
- [四、点在平面前 / 后 / 上的判定](#四点在平面前--后--上的判定)
- [五、点到平面的投影](#五点到平面的投影)
- [六、概念速览](#六概念速览)

---

## 一、平面的定义

### 1.1 隐式方程

平面由一个**法向量** $\vec{n}$ 和一个**距离系数** $d$ 共同确定：

$$
\vec{n} = (A,\ B,\ C),\quad \text{平面方程:}\ Ax + By + Cz + d = 0
$$

用向量点积形式写成（$\vec{P} = (x, y, z)$ 为空间中任意一点）：

$$
\vec{n} \cdot \vec{P} + d = 0
$$

**几何解读：**

- $\vec{n} = (A, B, C)$ 是平面的**法向量**，垂直于平面内所有直线，指向「正前方」；
- 凡满足方程的点 $\vec{P}$ 都在这个平面上；不满足的点，方程值的正负代表它在哪一侧。

注意这是一条**线性**方程——第五篇球的 $x^2+y^2+z^2=r^2$ 是二次隐式，平面是隐式家族里「学历最低」也最便宜的成员：求值一次点积加一次加法。而它比球更进一步的威力在于：方程的**符号**天然把整个空间切成两半——这正是后面「前 / 后判定」的根源。

### 1.2 d 的几何意义

当 $\vec{n}$ 是**单位法向量**时，$d$ 有明确的几何含义——**原点到平面的有符号距离（取负号）**。

**推导：** 设平面上任意一点 $\vec{P}_0$，它必满足平面方程：

$$
\vec{n} \cdot \vec{P}_0 + d = 0 \quad\Longrightarrow\quad d = -\vec{n} \cdot \vec{P}_0
$$

而 $\vec{n} \cdot \vec{P}_0$ 正是 $\vec{P}_0$ 在法线方向上的投影长度——从原点沿法线方向走到平面的那条垂线的长度。因此：

$$
d = -(\text{原点到平面的距离})
$$

> **直观记忆：** 平面经过原点，则 $d = 0$（无论法向量朝哪边）；平面离原点越远，$|d|$ 越大；$d$ 的符号由法向量朝向与平面相对原点的位置共同决定。

### 1.3 法向量归一化的意义

平面方程 $\vec{n} \cdot \vec{P} + d = 0$ 有一个自由度：用 $k\vec{n}$ 和 $kd$（$k\neq 0$）表示的是**同一个平面**——方程两边同乘非零常数，解集不变。同一张平面有无穷多种写法，因此习惯上**约定 $\vec{n}$ 取单位向量**，锁定唯一表示。

这一约定带来两大好处：

1. **$d$ 直接代表距离**（上节所述），无需再除以 $\|\vec{n}\|$；
2. **有符号距离公式最简**：$\text{signedDistance}(\vec{P}) = \vec{n} \cdot \vec{P} + d$ 直接得到真实长度（见第三节）。

> **工程注意：** 如果 $\vec{n}$ 不是单位向量，上述公式算出的值需要除以 $\|\vec{n}\|$ 才是真实距离。典型实现的构造函数都会**自动归一化**法向量，使用者无需手动处理。

### 1.4 代码表示：Plane

两个字段就是全部状态，与前几篇的图元一脉相承：

```cpp
template <typename T>
struct Plane {
    Vec3<T> n;    // 单位法向量（构造时自动归一化）
    T       d;    // 距离系数：n·P + d = 0

    static Plane fromPointNormal(const Vec3<T>& p0, const Vec3<T>& n);            // 点 + 法向量
    static Plane fromThreePoints(const Vec3<T>& v0, const Vec3<T>& v1,
                                 const Vec3<T>& v2);                               // 三点定面

    T      signedDistance(const Vec3<T>& p) const;    // 有符号距离
    int    side(const Vec3<T>& p, T eps) const;       // +1 / -1 / 0（前 / 后 / 上）
    Vec3<T> projectPoint(const Vec3<T>& p) const;     // 投影到平面
};

using Planef = Plane<float>;
using Planed = Plane<double>;
```

| 字段 | 类型 | 含义 |
|---|---|---|
| `n` | `Vec3<T>` | 单位法向量（构造时自动归一化） |
| `d` | `T` | 距离系数，$\vec{n}\cdot\vec{P}+d=0$ 中的 $d$ |

```cpp
using namespace gm;

Planef ground;   // 默认构造: n=(0,1,0), d=0 → XZ 地平面，法线朝 +Y
```

---

## 二、构造平面

造一张平面有三种常见入口：**默认构造**直接给出 XZ 地平面（见 1.4），另两个工厂函数覆盖任意平面。

### 2.1 点 + 法向量：fromPointNormal

已知平面上一点 $\vec{P}_0$ 和法向量 $\vec{n}$，求 $d$。

**推导：** 因为 $\vec{P}_0$ 在平面上，它必满足平面方程：

$$
\vec{n} \cdot \vec{P}_0 + d = 0 \quad\Longrightarrow\quad d = -\vec{n} \cdot \vec{P}_0
$$

```cpp
using namespace gm;

// XZ 地平面：过原点，法线 +Y
Planef ground = Planef::fromPointNormal(
    Vec3f(0, 0, 0),    // 平面上的点 P0
    Vec3f(0, 1, 0));   // 法向量 n（会自动归一化）
// 结果: n = (0,1,0), d = 0
```

### 2.2 三点确定平面：fromThreePoints

第四篇的三角形说过：**不共线三点确定唯一平面**。这里正是那句话的算法兑现——而且你会认出，求法线的那一步就是三角形的 `normal()`。

已知平面上三个不共线的点 $v_0, v_1, v_2$，分两步。

**第一步——求法向量。** 平面上两个向量 $\vec{e}_1 = v_1 - v_0$、$\vec{e}_2 = v_2 - v_0$ 都与法线垂直。由叉积性质，$\vec{e}_1 \times \vec{e}_2$ 同时垂直于两者，即为法向量：

$$
\vec{n} = \text{normalize}\big((v_1 - v_0) \times (v_2 - v_0)\big)
$$

> 法向量方向由顶点绕序决定（右手定则）：$(v_0 \to v_1 \to v_2)$ 逆时针则 $\vec{n}$ 朝向观察者一侧——与三角形篇的正面 / 背面约定同源。

**第二步——求 d。** 法向量已知后，代入点法式 $d = -\vec{n} \cdot v_0$（用哪个顶点都行，它们都在平面上）。

```cpp
using namespace gm;

// 三点定面: 构造 XZ 地平面（法线方向取决于绕序）
Planef p = Planef::fromThreePoints(
    Vec3f(0, 0, 0),    // v0
    Vec3f(1, 0, 0),    // v1
    Vec3f(0, 0, 1));   // v2
// (v1-v0)×(v2-v0) = (1,0,0)×(0,0,1) = (0,-1,0)
// 结果: n = (0,-1,0), d = 0
```

> **注意法线方向：** 上例中三点绕序 $(v_0\to v_1 \to v_2)$ 使法线指向 $-Y$。若想得到 $+Y$ 法线，交换 $v_1$、$v_2$ 即可。法线方向直接影响后续「前 / 后」判定，需与业务约定一致。

---

## 三、点到平面的有符号距离

给定空间中任意一点 $\vec{P}$，它到平面的**有符号距离**为：

$$
\text{signedDistance}(\vec{P}) = \vec{n} \cdot \vec{P} + d
$$

> 前提：$\vec{n}$ 必须是**单位向量**，否则结果需再除以 $\|\vec{n}\|$ 才是真实距离。

**符号含义：**

| 返回值 | 几何意义 | 位置 |
|:---:|---|---|
| $> 0$ | $\vec{P}$ 在法线 $\vec{n}$ **指向的一侧** | 平面「前方」 |
| $< 0$ | $\vec{P}$ 在法线 $\vec{n}$ **背向的一侧** | 平面「后方」 |
| $= 0$ | $\vec{P}$ 恰在平面上 | 面上 |

**推导：** 设 $\vec{P}_0$ 为平面上一点，则 $\vec{P} - \vec{P}_0$ 在单位法线 $\vec{n}$ 上的投影为：

$$
\vec{n} \cdot (\vec{P} - \vec{P}_0) = \vec{n}\cdot\vec{P} - \vec{n}\cdot\vec{P}_0 = \vec{n}\cdot\vec{P} + d
$$

这正是有符号距离——**绝对值是垂线长度，正负号代表在法线的哪一侧**，一鸡两吃。

> 还记得第五篇球体里的 $d(P)=\|P-C\|-r$ 吗？那是「非线性 SDF」；平面的有符号距离则是**线性 SDF**——最简单的连续有向距离函数，ray marching 里平面永远是第一个能解析处理的形状。

```cpp
using namespace gm;

Planef ground = Planef::fromPointNormal(Vec3f(0, 0, 0), Vec3f(0, 1, 0));

ground.signedDistance(Vec3f(5, 0, -3));  // = 0   （在面上）
ground.signedDistance(Vec3f(0, 2, 0));   // = +2  （法线 +Y 一侧，前方）
ground.signedDistance(Vec3f(0, -3, 0));  // = -3  （法线 -Y 一侧，后方）
```

---

## 四、点在平面前 / 后 / 上的判定

在视锥剔除、BSP 划分等场景中，我们只需知道点在平面的哪一侧，不需要精确距离。`side()` 在有符号距离的基础上引入**容差阈值** $\epsilon$，把连续值离散成三态：

| 返回值 | 条件 | 含义 |
|:---:|---|---|
| `+1` | $\text{signedDistance} > \epsilon$ | 前方（法线侧） |
| `-1` | $\text{signedDistance} < -\epsilon$ | 后方（法线背侧） |
| `0` | $\|\text{signedDistance}\| \le \epsilon$ | 面上（容差内） |

引入 $\epsilon$ 的目的是避免浮点误差导致的误判：点几乎在面上时，微小的正负波动会让「硬判」反复跳变，容差给了一个稳定的缓冲带。典型实现默认取 $\epsilon = 100 \times \text{numeric\_limits<T>::epsilon()}$。

```cpp
using namespace gm;

Planef ground = Planef::fromPointNormal(Vec3f(0, 0, 0), Vec3f(0, 1, 0));

ground.side(Vec3f(0, 1, 0));   // = +1  （上方 / 前方）
ground.side(Vec3f(0, -1, 0));  // = -1  （下方 / 后方）
ground.side(Vec3f(5, 0, -3));  // =  0  （面上）
```

> **应用：** 视锥剔除（Frustum Culling）中，视锥的 6 个裁剪面就是 6 张平面——把物体包围球中心逐一 `side()` 判定，即可快速判断可见性；BSP 用 splitting plane 的三态递归划分空间；「角色在地面上方还是下方」的碰撞检测，同样是这一判据。

---

## 五、点到平面的投影

将空间中一点 $\vec{P}$ 投影到平面上，得到垂足 $\vec{P}'$。做法是：沿法线方向**退回**有符号距离那么多。

$$
\vec{P}' = \vec{P} - \vec{n} \cdot \text{signedDistance}(\vec{P})
$$

**直觉：** 若 $\vec{P}$ 在法线前方（距离为正），沿 $-\vec{n}$ 后退该距离即落到面上；若在后方（距离为负），$-\vec{n}\times(\text{负值})$ 实际是沿 $+\vec{n}$ 前进，同样回到面上。和第一篇的 `projectOnto` 一个思想——**把法向分量减掉，剩下的自然躺在目标上**。

```cpp
using namespace gm;

Planef ground = Planef::fromPointNormal(Vec3f(0, 0, 0), Vec3f(0, 1, 0));

Vec3f proj = ground.projectPoint(Vec3f(1, 5, 1));
// proj = (1,5,1) - (0,1,0)*5 = (1, 0, 1) → 落到 XZ 地面上
```

> **顺手的推广——镜像点：** 沿法线退回**两倍**有符号距离，就得到 $\vec{P}$ 关于平面的镜像（平面反射）：
>
> $$\vec{P}^* = \vec{P} - 2\,\vec{n}\cdot\text{signedDistance}(\vec{P})$$
>
> 镜面反射、对称建模、阴影投射里都用它——投影退一次，镜像退两次，好记。

---

## 六、概念速览

### 核心公式速查

| 操作 | 公式 | 前提 |
|---|---|---|
| 平面方程 | $\vec{n}\cdot\vec{P} + d = 0$ | $\vec{n}$ 单位向量 |
| 点法式定面 | $d = -\vec{n}\cdot\vec{P}_0$ | $\vec{P}_0$ 在面上 |
| 三点定面 | $\vec{n}=\text{normalize}((v_1{-}v_0)\times(v_2{-}v_0))$，$d=-\vec{n}\cdot v_0$ | 三点不共线 |
| 有符号距离 | $\text{sd}(\vec{P})=\vec{n}\cdot\vec{P}+d$ | $\vec{n}$ 单位 |
| 点投影 | $\vec{P}'=\vec{P}-\vec{n}\cdot\text{sd}(\vec{P})$ | $\vec{n}$ 单位 |
| 镜像点 | $\vec{P}^*=\vec{P}-2\vec{n}\cdot\text{sd}(\vec{P})$ | $\vec{n}$ 单位 |

### 必记口诀

- **平面 = 法向量 + 距离系数**：四个数 $(A,B,C,d)$ 定一张平面；$\vec{n}$ 单位时，$d = -$（原点到平面的距离）。
- **法向量必须归一化**：否则有符号距离和投影都不是真实长度。
- **有符号距离一鸡两吃**：绝对值 = 垂线长度，正负号 = 在法线哪一侧——一切剔除 / 划分的判据。
- **三态判定带容差**：$\text{sd}>\epsilon$ 前、$\text{sd}<-\epsilon$ 后、$|\text{sd}|\le\epsilon$ 面上；$\epsilon$ 防浮点抖动。
- **三点定面法线看绕序**：右手定则，交换两点法线反向——与三角形 `normal()` 同源。
- **投影退一次，镜像退两次**：沿法线退回 $\text{sd}$ 落到面上，退回 $2\,\text{sd}$ 得镜像点。

### 本文 API 速查（命名空间 `gm`）

| API | 作用 |
|---|---|
| `Planef` / `Planed` | float / double 平面类型别名 |
| `Planef::fromPointNormal(p0, n)` | 由平面上一点 + 法向量构造（自动归一化） |
| `Planef::fromThreePoints(v0, v1, v2)` | 由三点构造（叉积求法线） |
| `plane.n` / `plane.d` | 单位法向量 / 距离系数字段 |
| `plane.signedDistance(p)` | 点到平面的有符号距离 |
| `plane.side(p, eps)` | 返回 `+1 / -1 / 0`（前 / 后 / 上） |
| `plane.projectPoint(p)` | 将点投影到平面上 |

---
