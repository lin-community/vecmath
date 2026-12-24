# vecmath

纯 Lin（`[pure]`）、零依赖、零 `unsafe` 的 2D/3D/4D 游戏与图形向量/矩阵/四元数数学库。

## 特性

- **零依赖、零 `unsafe`、零 FFI**。
- **高速精确三角运算**：`Quat.FromEuler` 使用误差 `< 1e-14` 的 `FastSinCos`（Apple M6 实测 `118.9 ns` / `0 B/op`，较 `0.20.2` 提速 **`4.61×`**）。
- **模块化结构**：已从 `2,233L` 拆分为 7 个 `<= 440L` 子文件。

## 安装与验证

```bash
lin add lin-community/vecmath
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
