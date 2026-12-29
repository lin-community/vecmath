# vecmath

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency, `@NoGC` 2D/3D/4D vector, column-major 3x3 & 4x4 transformation matrix, quaternion, AABB, 3D ray/frustum/sphere/capsule geometry, and batch `F32` packing math library for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Zero-GC pure value types (`@file:NoGC`, `F64` precision)**: all vector, matrix, quaternion, AABB, and 3D geometry primitives are allocation-free value types suitable for real-time 2D/3D games, graphics pipelines, physics simulations, and WebAssembly/bare-metal loops.
- **3-tier runtime SIMD dispatch (`>=0.22.0` compatible)**:
  - `Mat4.Mul` uses a compile-time `@file:When` split: `src/mat4_mul_x64.lin` dispatches `core.simd.F64x4.Fma` on `x86_64` with `AVX2 + FMA`, while `src/mat4_mul_scalar.lin` executes the direct unrolled scalar body on non-`x86_64` (including ARM64) with zero branch or call-frame overhead.
  - `TransformPointsBatchF32`, `TransformVec4BatchF32`, and `PackMat4F32Into` dispatch `SimdUseAvx2()` (`F32x8`) → `SimdUseVec16()` (`F32x4`) → scalar tail using `fixed` pinning and pointer `Load`/`Store` (`// SAFETY:` documented).
- **Scalar helpers & constants**: `PI`, `TAU`, `HALF_PI`, `EPSILON`, `DegToRad`, `RadToDeg`, `Clamp`, `Lerp`, `SmoothStep`, `Asin`, `Acos`, `ApproxEq`, and `ApproxEqEps`.
- **Vectors (`Vec2`, `Vec3`, `Vec4`)**: operator traits (`+`, `-`, `*`, unary `-`), `Scale`, `Dot`, `Cross`, `LenSq`, `Len`, `Distance`, zero-safe `Normalize`, `Lerp`, `Reflect`, `Project`, Kahan-stable `AngleBetween`, and `ApproxEq`.
- **Column-major matrices (`Mat3`, `Mat4`)**: OpenGL / GLSL / WebGPU / Godot right-handed convention (`m[col * N + row]`, translation in last column, right-to-left `proj * view * model` composition), `MulVec4`, `TransformPoint3` (with perspective divide), `TransformDir3`, `Transpose`, `Determinant`, singularity-safe `Inverse() -> ?Mat4`, `Translate`, `Scale`, `RotateX/Y/Z`, `RotateAxis`, `FromTRS`, `LookAt`, `Perspective`, `PerspectiveZO`, and `Orthographic`.
- **Hamilton quaternions (`Quat`)**: `Identity`, `FromAxisAngle`, `FromEuler(pitch, yaw, roll)`, `ToAxisAngle`, `Normalize`, `Conjugate`, `Inverse`, `Mul` (`*`), `RotateVec3`, `ToMat3`, `ToMat4`, and `Slerp(a, b, t)`.
- **Axis-aligned bounding boxes (`Aabb2`, `Aabb3`)**: `New`, `FromCenterHalfExtents`, `ContainsPoint`, `ContainsAabb`, `Intersects`, `Intersection`, `Union`, `Expand`, `IncludePoint`, and `ClosestPoint`.
- **3D geometry primitives (`Ray3`, `RayHit3`, `Plane3`, `Frustum3`, `BoundingSphere`, `Capsule3`)**:
  - `Plane3`: `New`, `FromPointNormal`, `Normalize`, `SignedDistance`
  - `Frustum3`: Gribb-Hartmann extraction via `FromViewProj` (OpenGL NDC `z ∈ [-1, 1]`) and `FromViewProjZO` (WebGPU/Vulkan NDC `z ∈ [0, 1]`), plus `ContainsPoint`, `IntersectsSphere`, `IntersectsAabb`
  - `BoundingSphere`: `New`, `ContainsPoint`, `IntersectsSphere`, `IntersectsAabb`
  - `Capsule3`: `New`, `ClosestPointOnSegment`, `ContainsPoint`, `IntersectsSphere`, `IntersectsCapsule`
  - `Ray3`: `New`, `At`, `IntersectPlane`, `IntersectSphere`, `IntersectAabb`, `HitAabb` (fast boolean slab query), `IntersectCapsule`
- **Batch `F32` GPU packing & transforms** (`src/batch_f32.lin`): `TransformPointsBatchF32`, `TransformVec4BatchF32`, `PackMat4F32Into`, `PackVec3F32Into`, `PackVec4F32Into` (writes into pre-sized `var dst: List[F32]` with overflow-safe bounds checks and 0 steady-state allocations). Note: Lin has no `MutSlice[T]` type (`var dst: List[F32]` is the standard mutable buffer contract).

## Installation

```toml
[dependencies]
"lin-community/vecmath" = "0.3.2"
```

Requires Lin `>=0.22.0`.

```bash
lin fetch
```

## Usage

```lin
import vecmath

pub fun Main() -> I64 {
	// Quaternion rotation & right-handed column-major camera
	let qMid = vecmath.Quat.Slerp(
		vecmath.Quat.Identity(),
		vecmath.Quat.FromAxisAngle(vecmath.Vec3.UnitY(), vecmath.HALF_PI),
		0.5
	)
	let view = vecmath.Mat4.LookAt(vecmath.Vec3.New(0.0, 2.0, 10.0), vecmath.Vec3.Zero(), vecmath.Vec3.UnitY())
	let proj = vecmath.Mat4.PerspectiveZO(vecmath.DegToRad(60.0), 16.0 / 9.0, 0.1, 100.0)
	let frustum = vecmath.Frustum3.FromViewProjZO(proj * view)

	// Ray-AABB intersection & frustum culling
	let box3 = vecmath.Aabb3.FromCenterHalfExtents(vecmath.Vec3.Zero(), vecmath.Vec3.One())
	let ray = vecmath.Ray3.New(vecmath.Vec3.New(0.0, 0.0, 5.0), vecmath.Vec3.New(0.0, 0.0, -1.0))
	let hit = ray.IntersectAabb(box3)
	if frustum.IntersectsAabb(box3) && hit.hit {
		Println("hit distance=" + hit.distance.ToString())
	}

	// Pack column-major Mat4 as F32 for GPU uniform upload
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

## Performance Baselines

Benchmarks live in `src/vecmath_bench_test.lin` (`0 B/op`, `0 allocs/op` across all 20 entries). Measured with `lin bench --opt speed --samples 5 --time 300ms .` on `Lin 0.22.0-rc.1` (`aarch64-macos`):

| Benchmark | `0.3.1` Median | `0.3.2` Median | Speedup | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchTransformPointsBatchF32_10k` | 37.8 us | **10.1 us** | **3.74x** | 0 B | 0 |
| `BenchQuatRotateVec3` | 49.6 ns | **17.4 ns** | **2.85x** | 0 B | 0 |
| `BenchVec3Len` | 23.4 ns | **10.0 ns** | **2.34x** | 0 B | 0 |
| `BenchQuatSlerp` | 289.1 ns | **130.2 ns** | **2.22x** | 0 B | 0 |
| `BenchVec3Normalize` | 19.8 ns | **12.0 ns** | **1.65x** | 0 B | 0 |
| `BenchTransformVec4BatchF32_10k` | 10.4 us | **8.1 us** | **1.28x** | 0 B | 0 |
| `BenchRayIntersectAabb1000` | 83.8 us | **67.8 us** | **1.24x** | 0 B | 0 |
| `BenchRayHitAabb1000` *(new)* | - | **41.2 us** | - | 0 B | 0 |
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

## Known Limitations

- `TransformPointsBatchF32` / `TransformVec4BatchF32` output single-precision `F32` (for GPU VBO uploads); use `Vec3`/`Vec4` (`F64`) for high-precision physics and simulation math.
- `Frustum3.IntersectsAabb` uses the conservative p-vertex plane test (no false negatives for boxes inside the frustum; rare corner false positives are possible).
- Lin does not provide `MutSlice[T]`, so batch and packing APIs accept pre-sized `var dst: List[F32]`.

## License

Apache-2.0
