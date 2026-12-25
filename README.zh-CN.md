# vecmath

纯 Lin（`[pure]`）、零依赖、基于 `>=0.21.0` 兼容 3 档 SIMD 分派的 2D/3D/4D 向量、列主序矩阵、四元数、3D 几何基元与批量 `F32` GPU 打包数学库。

## 特性

- **零依赖、零 FFI**，核心几何与矩阵文件均为 `@file:NoGC`。
- **3 档运行时 SIMD 分派**（`SimdUseAvx2()` → `SimdUseVec16()` → 标量尾循环，使用 `fixed` 与指针 `Load`/`Store` + `// SAFETY:`）：
  - `Mat4.Mul` 通过编译期 `@file:When` 拆分：`src/mat4_mul_x64.lin` 在 `x86_64` `AVX2 + FMA` 上启用 `F64x4.Fma`，`src/mat4_mul_scalar.lin` 在其余平台（含 ARM64）直接执行展开式标量公式（零分支/调用帧开销）；
  - `TransformPointsBatchF32`、`TransformVec4BatchF32` 与 `PackMat4F32Into` 启用 `F32x8` / `F32x4` + 标量回退。
- **3D 几何与剔除基元**（`src/geometry3d.lin`、`src/ray3.lin`）：`Ray3`、`RayHit3`、`Plane3`、`Frustum3`（区分 OpenGL `FromViewProj` 与 WebGPU/Vulkan `FromViewProjZO`）、`BoundingSphere`、`Capsule3`。
- **批量 `F32` 变换与零分配打包**（`src/batch_f32.lin`）：`TransformPointsBatchF32`、`TransformVec4BatchF32`、`PackMat4F32Into`、`PackVec3F32Into`、`PackVec4F32Into`（写入预分配 `var dst: List[F32]`，防溢出边界校验）。

## 安装与验证

```toml
[dependencies]
"lin-community/vecmath" = "0.3.0"
```

需要 Lin `>=0.21.0`。

```bash
lin fetch
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 快速示例

```lin
import vecmath

pub fun Main() -> I64 {
	let view = vecmath.Mat4.LookAt(vecmath.Vec3.New(0.0, 2.0, 10.0), vecmath.Vec3.Zero(), vecmath.Vec3.UnitY())
	let proj = vecmath.Mat4.PerspectiveZO(vecmath.DegToRad(60.0), 16.0 / 9.0, 0.1, 100.0)
	let frustum = vecmath.Frustum3.FromViewProjZO(proj * view)
	let box3 = vecmath.Aabb3.FromCenterHalfExtents(vecmath.Vec3.Zero(), vecmath.Vec3.One())
	let ray = vecmath.Ray3.New(vecmath.Vec3.New(0.0, 0.0, 5.0), vecmath.Vec3.New(0.0, 0.0, -1.0))
	if frustum.IntersectsAabb(box3) && ray.IntersectAabb(box3).hit {
		Println("visible and hit")
	}
	0
}
```

## 性能基线（Performance Baselines）

基准测试位于 `src/vecmath_bench_test.lin`（全部项均为 `0 B/op`、`0 allocs/op`），于 `Lin 0.21.3`（`aarch64-macos`）串行实测 `lin bench . --samples 5 --time 200ms`：

> 注：拆分 `@file:When` 后的复测窗口存在约 19%–33% 宿主机负载波动（未改动对照项 `BenchVec3Dot` 9.5 → 11.3 ns、`BenchMat3Mul` 31.8 → 41.2 ns、`BenchVec3Len` 29.8 → 39.5 ns）。按比值归一化后 `Mat4Mul / Mat3Mul` 为 **1.53×**（基线 `0.2.3` 为 **1.50×**），已完全消除此前运行时分支带来的 +51.1% 开销。

| Benchmark | Before (`0.2.3`) | After 空闲（拆分前） | After `@file:When` | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchVec3Dot` | 9.5 ns | 9.5 ns | 11.3 ns | 0 B | 0 |
| `BenchVec3Cross` | 15.2 ns | 15.3 ns | 18.9 ns | 0 B | 0 |
| `BenchVec3Normalize` | 27.1 ns | 26.5 ns | 36.4 ns | 0 B | 0 |
| `BenchVec3Len` | 29.8 ns | 30.8 ns | 39.5 ns | 0 B | 0 |
| `BenchMat3Mul` | 31.8 ns | 32.6 ns | 41.2 ns | 0 B | 0 |
| `BenchMat4Mul` | 47.6 ns | 71.9 ns | 63.2 ns | 0 B | 0 |
| `BenchMat4MulVec4` | 28.0 ns | 29.2 ns | 33.9 ns | 0 B | 0 |
| `BenchMat4TransformPoint3` | 36.2 ns | 37.7 ns | 43.2 ns | 0 B | 0 |
| `BenchMat4Inverse` | 101.4 ns | 81.5 ns | 99.8 ns | 0 B | 0 |
| `BenchQuatMul` | 39.1 ns | 36.5 ns | 45.3 ns | 0 B | 0 |
| `BenchQuatRotateVec3` | 74.8 ns | 63.9 ns | 68.8 ns | 0 B | 0 |
| `BenchQuatSlerp` | 534.7 ns | 459.2 ns | 509.4 ns | 0 B | 0 |
| `BenchVec3AngleBetween` | 111.4 ns | 103.0 ns | 106.1 ns | 0 B | 0 |
| `BenchMat4MulInverse` | 144.3 ns | 153.2 ns | 140.6 ns | 0 B | 0 |
| `BenchQuatFromEuler` | 116.8 ns | 106.7 ns | 122.2 ns | 0 B | 0 |
| `BenchTransformPointsBatchF32_10k` *(新增)* | - | 45.5 us | 51.5 us | 0 B | 0 |
| `BenchTransformVec4BatchF32_10k` *(新增)* | - | 13.1 us | 15.9 us | 0 B | 0 |
| `BenchFrustumCullAabb1000` *(新增)* | - | 97.1 us | 108.9 us | 0 B | 0 |
| `BenchRayIntersectAabb1000` *(新增)* | - | 149.6 us | 164.2 us | 0 B | 0 |

```bash
lin bench . --samples 5 --time 200ms
```

## 已知限制（Known Limitations）

- `TransformPointsBatchF32` / `TransformVec4BatchF32` 输出为单精度 `F32`（面向 GPU VBO 上传），高精度物理计算请继续使用 `Vec3`/`Vec4`（`F64`）。
- `Frustum3.IntersectsAabb` 采用保守 p-vertex 平面测试（视锥内物体零漏剔，极少数角外情况可能保守保留）。
- Lin 不提供 `MutSlice[T]`，批量与打包接口统一接收预分配 `var dst: List[F32]`。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
