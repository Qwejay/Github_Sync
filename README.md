<div align="center">

# 🔄 Global Auto-Discovery Sync Hub

**全自动、零配置、多平台及独立镜像账号同步枢纽**

[![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/Qwejay/Github_Sync/sync.yml?branch=main&logo=github&label=Sync%20Status)](https://github.com/Qwejay/Github_Sync/actions)
[![License: GPL v3](https://img.shields.io/badge/License-GPL_v3-blue.svg)](LICENSE)

[✨ 核心特性](#-核心特性) • [🧱 架构图示](#-工作原理与架构) • [🚀 快速开始](#-快速开始三步配置) • [⚙️ 高级配置](#%EF%B8%8F-高级自定义配置) • [❓ 常见问题](#-常见问题)

</div>

---

> 💡 **项目说明**：本项目旨在解决开发者多平台代码同步及独立账号数据备份的问题。只需 **Fork 本仓库** 并配置对应的令牌，系统就会自动发现你主账号上的所有公开仓库，并全量镜像推送至 Gitee、GitLab、GitCode 以及**完全独立的 GitHub 镜像账号**中！

---

## 🧱 工作原理与架构

```text
               ┌───────────────────────────────────────────────┐
               │    你的 GitHub 主账号 (Auto Public Discovery)  │
               └───────────────────────┬───────────────────────┘
                                       │
                                       ▼
                       ┌──────────────────────────────┐
                       │  Sync Hub (GitHub Actions)   │
                       └───────────────┬──────────────┘
                                       │ (并行 Matrix 镜像同步)
        ┌──────────────────────────────┼──────────────────────────────┐
        ▼                              ▼                              ▼
┌──────────────┐               ┌──────────────┐               ┌──────────────┐
│  Gitee 码云  │               │ GitHub 镜像  │               │GitLab/GitCode│
│ 代码+Release │               │ 代码+Release │               │   全量代码   │
└──────────────┘               └──────────────┘               └──────────────┘
```

1. **自动诊断**：智能识别已配置 Token 的目标平台真实用户。
2. **仓库扫描**：自动拉取名下所有的**非 Fork 公开仓库**，最高支持 1000 个自动分页。
3. **自动建库**：若目标平台不存在同名仓库，自动调用 API 创建**独立仓库**（而非 Fork）。
4. **镜像推送**：完整同步所有 Commit 历史、分支及 Git Tags；并将 GitHub 主账号的 Releases 及其附件平滑搬运至 Gitee 和 GitHub 镜像账号。

---

## ✨ 核心特性

- 🛡️ **独立物理备份**：避免传统 Fork 机制带来的上游依赖风险，在镜像账号创建完全独立的底层仓库，实现真正的数据隔离备份。
- 🚀 **零代码修改**：自动感知使用者账号，无需硬编码个人信息。
- 🔌 **模块化按需启用**：支持 GitHub 镜像、Gitee、GitLab、GitCode。没填对应 Token 自动跳过，绝不报错。
- 📦 **Releases 全量搬运**：利用官方底层 API，自动提取 Release 标题、正文及二进制附件并推送到镜像仓库。
- ⏱️ **防卡死机制**：针对跨国网络波动（如 Gitee 附件上传），内置超时熔断保护，保障主同步流程稳定运行。

---

## 🚀 快速开始（三步配置）

### 第一步：Fork 本仓库
点击本项目右上角的 **`Fork`** 按钮。确保 Fork 后的仓库保持 **Public（公开）** 状态，以享受 GitHub Actions 无上限免费分钟数。

### 第二步：获取目标平台的 Access Token
根据需求申请个人访问令牌（不需要的平台可跳过）：

| 平台 | Token 申请地址 | 权限要求 (Scopes) |
| :--- | :--- | :--- |
| **GitHub (镜像账号)** | [GitHub Tokens (Classic)](https://github.com/settings/tokens) | 必须在**镜像账号**下生成，勾选 `repo` |
| **Gitee (码云)** | [Gitee 私人令牌设置](https://gitee.com/profile/personal_access_tokens) | 勾选 `projects` |
| **GitLab** | [GitLab Access Tokens](https://gitlab.com/-/user_settings/personal_access_tokens) | 勾选 `api`，Role 选 `Developer/Owner` |
| **GitCode** | [GitCode 访问令牌](https://gitcode.com/setting/tokens) | 勾选 `repo` |

### 第三步：配置 GitHub Secrets
进入你 **Fork 后仓库（主账号下）的设置页面**：
点击 **`Settings`** -> **`Secrets and variables`** -> **`Actions`** -> **`New repository secret`**，添加以下 Key（不用的留空）：

| Secret Key | 是否必填 | 说明 |
| :--- | :--- | :--- |
| `GH_MIRROR_TOKEN` | 选填 | 填入独立 GitHub 镜像账号的 Token（创建独立备份必备） |
| `GITEE_TOKEN` | 选填 | 填入 Gitee 令牌 |
| `GITLAB_TOKEN` | 选填 | 填入 GitLab 令牌 |
| `GITCODE_TOKEN` | 选填 | 填入 GitCode 令牌 |

---

## ⚡ 手动运行与测试

配置完成后：
1. 点击仓库顶部 **`Actions`**。
2. 点击大红按钮 **`I understand my workflows, enable them`**。
3. 左侧选择 **`Universal Multi-Platform Code Sync Hub`**。
4. 点击右侧 **`Run workflow`** 手动触发首次全量同步。

---

## ⚙️ 高级自定义配置

如需个性化修改，请编辑 `.github/workflows/sync.yml`：

**1. 修改同步频率 (默认每天北京时间 02:00)**
```yaml
on:
  schedule:
    - cron: '0 18 * * *' # UTC 18:00 = 北京时间 02:00
```

**2. 排除特定仓库**
找到 `gh repo list` 步骤，在 `jq` 过滤条件中添加过滤：
```bash
# 修改前
-q '[.[].name | select(. != "'$CURRENT_REPO'")]'

# 修改后 (假设要排除 test-repo)
-q '[.[].name | select(. != "'$CURRENT_REPO'" and . != "test-repo")]'
```

---

## ❓ 常见问题 (FAQ)

<details>
<summary><b>Q: 为什么不用 Fork 来备份，非要配置一个独立的镜像账号？</b></summary>
GitHub 的基础机制决定了：如果上游主仓库因任何原因消失，所有相关的 Fork 仓库也会<b>被系统自动连带清理</b>。本项目通过 API 在镜像账号创建的是完全独立的新仓库，从而实现不受上游影响的安全隔离备份。
</details>

<details>
<summary><b>Q: 仓库是 Public 的，我的 Token 会泄漏吗？</b></summary>
<b>绝对安全。</b> Secrets 经严格加密，仅在 Actions 运行时由官方底层读取，日志中会自动显示为 <code>***</code>。
</details>

<details>
<summary><b>Q: Gitee 经常报 Release 上传超时？</b></summary>
GitHub 到 Gitee 属于跨国传输，大附件上传可能被限速。代码已内置了 15 分钟超时熔断机制，Gitee 卡死不会影响 GitHub 镜像库等核心备份流程。
</details>
