# Yufan

人工智能专业在读，平时主要做全栈开发，前端后端都写。最近在学 RAG 和 LLM 推理引擎（vLLM、SGLang）。

AI student, mostly doing full-stack development. Email me at [hi@oiya.net](mailto:hi@oiya.net).

## 项目

- [求原图](https://github.com/hiyufan/shizhen)：粘贴分享链接，下载原图和视频，也能截一段转 GIF 或实况照片。支持抖音、小红书、YouTube、B站等 30 多个平台。线上版在 [ynvan.com](https://ynvan.com)，也可以自己部署。Python
- [alcedo](https://github.com/hiyufan/alcedo)：视频平台解析库，支持 35 个平台，不依赖外部进程。Rust
- [eposctl](https://github.com/hiyufan/eposctl)：EPOS Gaming Suite 停更了，这是它的开源替代，能调 EQ、7.1 环绕和麦克风，看电量。Rust，Windows
- [edubridge](https://github.com/hiyufan/edubridge)：高校教务系统中间件。Go、Vue

## 开源贡献

[Apache TVM](https://github.com/apache/tvm)

- [#20818](https://github.com/apache/tvm/pull/20818) ONNX 前端支持 `LpNormalization`
- [#20816](https://github.com/apache/tvm/pull/20816) `RemoveUnusedOutputs` 会误删有副作用的调用
- [#20815](https://github.com/apache/tvm/pull/20815) `ReorderTakeAfterMatmul` 遇到一维权重会崩溃或算错
- [#20255](https://github.com/apache/tvm/pull/20255) 导入 PyTorch 模型时，空张量 reshape 后形状不对
- [#20254](https://github.com/apache/tvm/pull/20254) `torch.sort` / `argsort` 的索引应该是 int64
- [#20245](https://github.com/apache/tvm/pull/20245) `flatten` 没有检查越界的负维度

[kornia](https://github.com/kornia/kornia)

- [#4140](https://github.com/kornia/kornia/pull/4140) `resize` / `rescale` 输出尺寸为零时报 `ZeroDivisionError`
- [#4143](https://github.com/kornia/kornia/pull/4143) `kornia.core` 和 `kornia.color` 的 `import *` 报错
