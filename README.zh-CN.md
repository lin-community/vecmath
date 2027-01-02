# vecmath

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin（`[pure]`）、零依赖、`@NoGC` 2D/3D/4D 向量、列主序 3x3 & 4x4 变换矩阵、四元数、AABB 包围盒、3D 射线/视锥/球/胶囊几何基元与批量 `F32` GPU 打包数学库。

## 特性

- **零 GC 纯值类型（`@file:NoGC`，`F64` 精度）**：所有向量、矩阵、四元数、AABB 与 3D 几何基元均为零堆分配纯值类型，适用于实时 2D/3D 游戏、图形管线、物理模拟以及 WebAssembly / 裸机循环。
- **3 档运行时 SIMD 分派（兼容 `>=0.22.0`）**：
  - `Mat4.Mul` 通过编译期 `@file:When` 拆分：`src/mat4_mul_x64.lin` 在 `x86_64` `AVX2 + FMA` 上启用 `core.simd.F64x4.Fma`，`src/mat4_mul_scalar.lin` 在其余平台（含 ARM64）直接执行展开式标量公式（零分支与调用帧开销）；
  - `TransformPointsBatchF32`、`TransformVec4BatchF32` 与 `PackMat4F32Into` 按 `SimdUseAvx2()`（`F32x8`）→ `SimdUseVec16()`（`F32x4`）→ 标量尾循环分派，使用 `fixed` 钉扎与指针 `Load`/`Store`（附 `// SAFETY:` 注释）。
- **标量辅助与常量**：`PI`、`TAU`、`HALF_PI`、`EPSILON`、`DegToRad`、`RadToDeg`、`Clamp`、`Lerp`、`SmoothStep`、`Asin`、`Acos`、`ApproxEq` 与 `ApproxEqEps`。
- **向量（`Vec2`、`Vec3`、`Vec4`）**：运算符 trait（`+`、`-`、`*`、一元 `-`）、`Scale`、`Dot`、`Cross`、`LenSq`、`Len`、`Distance`、零向量安全的 `Normalize`、`Lerp`、`Reflect`、`Project`、Kahan 数值稳定的 `AngleBetween` 与 `ApproxEq`。
- **列主序矩阵（`Mat3`、`Mat4`）**：遵循 OpenGL / GLSL / WebGPU / Godot 右手坐标系约定（`m[col * N + row]`，平移在末列，自右向左 `proj * view * model` 组合），提供 `MulVec4`、`TransformPoint3`（含透视除法）、`TransformDir3`、`Transpose`、`Determinant`、奇异安全 `Inverse() -> ?Mat4`、`Translate`、`Scale`、`RotateX/Y/Z`、`RotateAxis`、`FromTRS`、`LookAt`、`Perspective`、`PerspectiveZO` 与 `Orthographic`。
- **Hamilton 四元数（`Quat`）**：`Identity`、`FromAxisAngle`、`FromEuler(pitch, yaw, roll)`、`ToAxisAngle`、`Normalize`、`Conjugate`、`Inverse`、`Mul`（`*`）、`RotateVec3`、`ToMat3`、`ToMat4` 与 `Slerp(a, b, t)`。
- **轴对齐包围盒（`Aabb2`、`Aabb3`）**：`New`、`FromCenterHalfExtents`、`ContainsPoint`、`ContainsAabb`、`Intersects`、`Intersection`、`Union`、`Expand`、`IncludePoint` 与 `ClosestPoint`。
- **3D 几何基元（`Ray3`、`RayHit3`、`Plane3`、`Frustum3`、`BoundingSphere`、`Capsule3`）**：
  - `Plane3`：`New`、`FromPointNormal`、`Normalize`、`SignedDistance`
  - `Frustum3`：Gribb-Hartmann 平面提取（OpenGL NDC `z ∈ [-1, 1]` 使用 `FromViewProj`，WebGPU/Vulkan NDC `z ∈ [0, 1]` 使用 `FromViewProjZO`），以及 `ContainsPoint`、`IntersectsSphere`、`IntersectsAabb`
  - `BoundingSphere`：`New`、`ContainsPoint`、`IntersectsSphere`、`IntersectsAabb`
  - `Capsule3`：`New`、`ClosestPointOnSegment`、`ContainsPoint`、`IntersectsSphere`、`IntersectsCapsule`
  - `Ray3`：`New`、`At`、`IntersectPlane`、`IntersectSphere`、`IntersectAabb`、`HitAabb`（快速布尔平板相交测试）、`IntersectCapsule`
- **批量 `F32` GPU 打包与变换（`src/batch_f32.lin`）**：`TransformPointsBatchF32`、`TransformVec4BatchF32`、`PackMat4F32Into`、`PackVec3F32Into`、`PackVec4F32Into`（写入预分配 `var dst: List[F32]`，带防溢出边界校验，稳态零分配）。注：Lin 无 `MutSlice[T]` 类型，统一采用 `var dst: List[F32]` 作为可变缓冲契约。

## 安装

```toml
[dependencies]
"lin-community/vecmath" = "0.3.4"
```

需要 Lin `>=0.22.0`。

```bash
lin fetch
```

## 使用示例

```lin
import vecmath

pub fun Main() -> I64 {
	// 四元数插值与右手列主序相机
	let qMid = vecmath.Quat.Slerp(
		vecmath.Quat.Identity(),
		vecmath.Quat.FromAxisAngle(vecmath.Vec3.UnitY(), vecmath.HALF_PI),
		0.5
	)
	let view = vecmath.Mat4.LookAt(vecmath.Vec3.New(0.0, 2.0, 10.0), vecmath.Vec3.Zero(), vecmath.Vec3.UnitY())
	let proj = vecmath.Mat4.PerspectiveZO(vecmath.DegToRad(60.0), 16.0 / 9.0, 0.1, 100.0)
	let frustum = vecmath.Frustum3.FromViewProjZO(proj * view)

	// 射线-AABB 求交与视锥剔除
	let box3 = vecmath.Aabb3.FromCenterHalfExtents(vecmath.Vec3.Zero(), vecmath.Vec3.One())
	let ray = vecmath.Ray3.New(vecmath.Vec3.New(0.0, 0.0, 5.0), vecmath.Vec3.New(0.0, 0.0, -1.0))
	let hit = ray.IntersectAabb(box3)
	if frustum.IntersectsAabb(box3) && hit.hit {
		Println("hit distance=" + hit.distance.ToString())
	}

	// 将列主序 Mat4 打包为 F32 供 GPU uniform 上传
	var ubo: List[F32] = List[F32].WithCapacity(16)
	var i: I64 = 0
	for i < 16 {
		ubo.Push(0.0f32)
		i += 1
	}
	_ = vecmath.PackMat4F32Into(proj * view, var ubo, 0)
	0
}
```

## 性能基线

基准测试位于 `src/vecmath_bench_test.lin`（全部 20 项均为 `0 B/op`、`0 allocs/op`）。于 `Lin 0.22.0-rc.1`（`aarch64-macos`，`--opt speed --samples 5 --time 300ms`）实测：

| 基准测试 | `0.3.1` 中位数 | `0.3.2` 中位数 | 加速比 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchTransformPointsBatchF32_10k` | 37.8 us | **10.1 us** | **3.74x** | 0 B | 0 |
| `BenchQuatRotateVec3` | 49.6 ns | **17.4 ns** | **2.85x** | 0 B | 0 |
| `BenchVec3Len` | 23.4 ns | **10.0 ns** | **2.34x** | 0 B | 0 |
| `BenchQuatSlerp` | 289.1 ns | **130.2 ns** | **2.22x** | 0 B | 0 |
| `BenchVec3Normalize` | 19.8 ns | **12.0 ns** | **1.65x** | 0 B | 0 |
| `BenchTransformVec4BatchF32_10k` | 10.4 us | **8.1 us** | **1.28x** | 0 B | 0 |
| `BenchRayIntersectAabb1000` | 83.8 us | **67.8 us** | **1.24x** | 0 B | 0 |
| `BenchRayHitAabb1000` *(新增)* | - | **41.2 us** | - | 0 B | 0 |
| `BenchVec3Dot` | 5.8 ns | **4.9 ns** | **1.18x** | 0 B | 0 |
| `BenchVec3AngleBetween` | 67.4 ns | **58.8 ns** | **1.15x** | 0 B | 0 |
| `BenchFrustumCullAabb1000` | 28.8 us | **25.4 us** | **1.13x** | 0 B | 0 |
| `BenchMat4Inverse` | 81.7 ns | **73.8 ns** | **1.11x** | 0 B | 0 |
| `BenchMat4MulInverse` | 110.0 ns | **103.5 ns** | **1.06x** | 0 B | 0 |
| `BenchMat4Mul` | 35.4 ns | **32.5 ns** | **1.09x** | 0 B | 0 |
| `BenchMat3Mul` | 33.4 ns | **32.0 ns** | **1.04x** | 0 B | 0 |
| `BenchQuatMul` | 7.8 ns | **7.9 ns** | 0.99x | 0 B | 0 |
| `BenchQuatFromEuler` | 92.7 ns | **92.0 ns** | 1.01x | 0 B | 0 |

```bash
lin bench --opt speed --samples 5 --time 300ms .
```

## 已知限制

- `TransformPointsBatchF32` / `TransformVec4BatchF32` 输出为单精度 `F32`（面向 GPU VBO 上传），高精度物理计算请继续使用 `Vec3`/`Vec4`（`F64`）。
- `Frustum3.IntersectsAabb` 采用保守 p-vertex 平面测试（视锥内物体零漏剔，极少数角外情况可能保守保留）。
- Lin 不提供 `MutSlice[T]`，批量与打包接口统一接收预分配 `var dst: List[F32]`。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
