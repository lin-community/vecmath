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
  - `Ray3`: `New`, `At`, `IntersectPlane`, `IntersectSphere`, `IntersectAabb` (deferred `Vec3` normal construction), `IntersectCapsule`
- **Batch `F32` GPU packing & transforms** (`src/batch_f32.lin`): `TransformPointsBatchF32`, `TransformVec4BatchF32`, `PackMat4F32Into`, `PackVec3F32Into`, `PackVec4F32Into` (writes into pre-sized `var dst: List[F32]` with overflow-safe bounds checks and 0 steady-state allocations). Note: Lin has no `MutSlice[T]` type (`var dst: List[F32]` is the standard mutable buffer contract).

## Installation

```toml
[dependencies]
"lin-community/vecmath" = "0.3.1"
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

Benchmarks live in `src/vecmath_bench_test.lin` (0 `B/op`, 0 `allocs/op` across all entries). Historical baseline measured serially via `lin bench . --samples 5 --time 200ms` on `aarch64-macos` (Lin 0.21.3); current package requires Lin `>=0.22.0`:

> Note: The post-split (`@file:When`) verification run experienced an ~19%–33% host-load shift on untouched scalar controls (`BenchVec3Dot` 9.5 → 11.3 ns, `BenchMat3Mul` 31.8 → 41.2 ns, `BenchVec3Len` 29.8 → 39.5 ns). Normalized ratio confirms full `Mat4.Mul` parity (`Mat4Mul / Mat3Mul` = **1.53×** vs **1.50×** Before, eliminating the earlier +51.1% runtime-dispatch overhead).

| Benchmark | Before (`0.2.3`) | After Idle (pre-split) | After `@file:When` | B/op | allocs/op |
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
| `BenchTransformPointsBatchF32_10k` *(new)* | - | 45.5 us | 51.5 us | 0 B | 0 |
| `BenchTransformVec4BatchF32_10k` *(new)* | - | 13.1 us | 15.9 us | 0 B | 0 |
| `BenchFrustumCullAabb1000` *(new)* | - | 97.1 us | 108.9 us | 0 B | 0 |
| `BenchRayIntersectAabb1000` *(new)* | - | 149.6 us | 164.2 us | 0 B | 0 |

```bash
lin bench . --samples 5 --time 200ms
```

## Known Limitations

- `TransformPointsBatchF32` / `TransformVec4BatchF32` output single-precision `F32` (for GPU VBO uploads); use `Vec3`/`Vec4` (`F64`) for high-precision physics and simulation math.
- `Frustum3.IntersectsAabb` uses the conservative p-vertex plane test (no false negatives for boxes inside the frustum; rare corner false positives are possible).
- Lin does not provide `MutSlice[T]`, so batch and packing APIs accept pre-sized `var dst: List[F32]`.

## License

Apache-2.0
