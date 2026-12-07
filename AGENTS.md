# XianyuWishlist

- 代码提交、PR 合并、同步与共享边界遵守 [CONTRIBUTING.md](CONTRIBUTING.md)。历史任务授权、私人账号及生产数据权限不随源码共享转移给其他成员或 Agent。

## 合并前验证

向 `main` 的改动通过 PR 提交。按 requirements-dev.txt 和 package-lock.json 安装后，运行 `python -m pytest -q` 和 `npm test` 验证模拟服务与离线会话。 仅在当前候选提交的 GitHub Actions 检查 `pr-gate` 成功、没有冲突或有效的变更请求时合并。更新候选提交后重新验证。
