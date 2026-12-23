# vecmath

Pure-Lin, zero-dependency, `@NoGC` 2D/3D/4D vector, column-major 3x3 & 4x4 transformation matrix, quaternion, and AABB geometry math library for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Zero-GC pure value types (`@file:NoGC`, `F64` precision)**: all vector, matrix, quaternion, and AABB kernels are allocation-free value types suitable for real-time 2D/3D games, graphics pipelines, physics simulations, and WebAssembly/bare-metal loops.
- **Fast hot paths & runtime-gated SIMD**: scale-safe normalization/length fast paths avoid per-component divisions for normal magnitudes while preserving overflow/underflow safety; `Vec2`/`Vec3`/`Vec4`/`Mat4` hot kernels dispatch through `core.simd.F64x2` gated by `core.cpu.Has(...)` with portable scalar fallbacks, and matrix multiplication/Add/Sub/inversion are unrolled with reciprocal scaling.
- **Scalar helpers & constants**: `PI`, `TAU`, `HALF_PI`, `EPSILON`, `DegToRad`, `RadToDeg`, `Clamp`, `Lerp`, `SmoothStep`, `Asin`, `Acos`, `ApproxEq`, and `ApproxEqEps`.
- **Vectors (`Vec2`, `Vec3`, `Vec4`)**: operator traits (`+`, `-`, `*`, unary `-`), `Scale`, `Dot`, `Cross` (`Vec3` 3D cross & `Vec2` 2D scalar wedge product), `LenSq`, `Len`, `Distance`, zero-safe `Normalize`, `Lerp`, `Reflect`, `Project`, Kahan-stable `AngleBetween`, and `ApproxEq`.
- **Column-major matrices (`Mat3`, `Mat4`)**: OpenGL / GLSL / WebGPU / Godot right-handed convention (`m[col * N + row]`, translation in last column, right-to-left `proj * view * model` composition), `MulVec4`, `TransformPoint3` (with perspective divide), `TransformDir3`, `Transpose`, `Determinant`, singularity-safe `Inverse() -> ?Mat4`, `Translate`, `Scale`, `RotateX/Y/Z`, `RotateAxis`, `FromTRS`, `LookAt`, `Perspective`, `PerspectiveZO`, and `Orthographic`.
- **Hamilton quaternions (`Quat`)**: `Identity`, `FromAxisAngle`, `FromEuler(pitch, yaw, roll)`, `ToAxisAngle`, `Normalize`, `Conjugate`, `Inverse`, `Mul` (`*`), `RotateVec3`, `ToMat3`, `ToMat4`, and `Slerp(a, b, t)` (with `dot < 0` shortest-arc handling and near-collinear linear fallback).
- **Axis-aligned bounding boxes (`Aabb2`, `Aabb3`)**: `New`, `FromCenterHalfExtents`, `ContainsPoint`, `ContainsAabb`, `Intersects`, `Intersection`, `Union`, `Expand`, `IncludePoint`, and `ClosestPoint`.

## Installation

```toml
[dependencies]
"lin-community/vecmath" = "0.2.0"
```

Requires Lin `>=0.21.0`.

```bash
lin fetch
```

## Usage

```lin
import vecmath

pub fun Main() -> I64 {
	// Quaternion rotation & shortest-arc Slerp
	let qStart = vecmath.Quat.Identity()
	let qEnd = vecmath.Quat.FromAxisAngle(vecmath.Vec3.UnitY(), vecmath.HALF_PI)
	let qMid = vecmath.Quat.Slerp(qStart, qEnd, 0.5)
	let rotated = qMid.RotateVec3(vecmath.Vec3.New(1.0, 0.0, 0.0))

	// Right-handed column-major camera & perspective projection
	let view = vecmath.Mat4.LookAt(
		vecmath.Vec3.New(0.0, 2.0, 5.0),
		vecmath.Vec3.Zero(),
		vecmath.Vec3.UnitY(),
	)
	let proj = vecmath.Mat4.Perspective(vecmath.DegToRad(60.0), 16.0 / 9.0, 0.1, 100.0)
	let model = vecmath.Mat4.FromTRS(vecmath.Vec3.New(0.0, 1.0, 0.0), qMid, vecmath.Vec3.One())
	let mvp = proj * view * model
	let ndc = mvp.TransformPoint3(rotated)

	// 3D AABB intersection
	let a = vecmath.Aabb3.FromCenterHalfExtents(vecmath.Vec3.Zero(), vecmath.Vec3.One())
	let b = vecmath.Aabb3.New(vecmath.Vec3.New(0.5, 0.5, 0.5), vecmath.Vec3.New(2.0, 2.0, 2.0))
	if a.Intersects(b) && a.Expand(2.0).ContainsPoint(ndc) {
		Println("Projected point inside expanded AABB")
	}
	0
}
```

## Performance & benchmarks

All kernels are covered by `@file:NoGC`; benchmarks live in `src/vecmath_bench_test.lin`
and cover dot/cross/normalize/length, `Mat3`/`Mat4` multiplication, vector transforms,
inversion, and quaternion multiply/rotate/slerp. Run them with:

```bash
lin bench . --samples 5 --time 200ms
```

## License

Apache-2.0
