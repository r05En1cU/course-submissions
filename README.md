# course-submissions（图论 / tau-scaling 私有收作业仓库）

通过 [graphtheory.r05en.lol](https://graphtheory.r05en.lol/) 提交的课程报告与作业扫描档会自动同步至本仓库的 Pull Request。

## 目录结构

```text
submissions/
  tau-scaling-report/
    <学号>_<GitHub用户名>/
      meta.json      # 结构化元数据（姓名、学号、提交版本、时间、文件 SHA-256、下载链接）
      README.md      # 可读摘要与私有仓库 Release 附件下载链接
  graph-theory-hw/
    <学号>_<GitHub用户名>/
      meta.json
      README.md
```

## 大文件存储说明

为避免 PDF / ZIP 撑爆 Git 历史与触发 Git 单文件 100 MB 硬限制，附件本身存储在本私有仓库对应的 Pre-release（tag 为 `assets-<项目ID>`）中。PR 与 `meta.json` 仅保存元数据和受控下载链接，登录具备本仓库权限的 GitHub 账号后即可直接点击下载。

## 自动预检

`.github/workflows/check-submission.yml` 会在每次 PR 打开或覆盖更新时自动校验：
- 是否仅改动了 `submissions/<项目>/<目录>/{meta.json,README.md}`
- `meta.json` 必填字段是否完整
- 并自动评论或更新提交摘要
