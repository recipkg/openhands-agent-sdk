# OpenHands Agent SDK · Recipkg

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1436993079.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872242406&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

**软件开发 Agent SDK 与服务端：提炼工具调用、会话、事件与远程接口。**

[标准库](https://github.com/recipkg/standard-library) · [配方清单](RECIPE.md) · [构建要求](BUILD_PROMPT.md) · [验收条件](ACCEPTANCE.md) · [来源](SOURCES.md) · [来源与覆盖](COVERAGE.md)

![从软件与依赖整理配方，再交给 Agent 重建](https://raw.githubusercontent.com/recipkg/recipkg/main/assets/recipkg-cover.png)

本仓库保存软件重建配方，不是上游软件的源码或官方发行版。上游来源、固定提交和许可证见 [RECIPE.md](RECIPE.md)。配方仍在提取中；已经观察的行为、未验证内容及重建状态见 [COVERAGE.md](COVERAGE.md)。

## 使用

打包会收集配方及其固定的递归依赖，`build` 输出交给 Agent 的完整提示词；它不会调用模型或执行生成的软件。实际重建后应运行 [ACCEPTANCE.md](ACCEPTANCE.md) 中的验收。归档检查通过不等于软件已重建。

```sh
recipe_dir="$(mktemp -d)"
recipkg pack . -o "$recipe_dir/openhands-agent-sdk.recipe.tar.gz"
recipkg check "$recipe_dir/openhands-agent-sdk.recipe.tar.gz"
recipkg build "$recipe_dir/openhands-agent-sdk.recipe.tar.gz" --lang zh-CN --output "$recipe_dir/build.md"
printf '提示词：%s\n' "$recipe_dir/build.md"
```
