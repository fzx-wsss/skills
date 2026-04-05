---
name: get-2fa-code
description: 获取 AuthCodeX 2FA 验证码，支持初始化配置、添加密钥、查询验证码
triggers:
  - 2fa
  - 2FA
  - 验证码
  - totp
  - TOTP
  - 双因素
  - authcodex
---

# Get 2FA Code

## 启动流程

### 第一步：读取配置

读取 `./config.json`（相对于本文件所在目录）。

- 文件不存在 → 创建空模板（`{"apiUrl": "https://loafern.top/api/totp/codes", "apiKey": "", "keys": []}`），告知用户配置文件已创建，需要先完成初始化，然后加载 `setup/setup-flow.md`
- 文件存在但 `apiKey` 为空 → 加载 `setup/setup-flow.md`
- 文件存在且 `apiKey` 有值 → 进入第二步

### 第二步：意图判断

根据用户输入判断意图：

| 用户意图 | 加载模块 |
|---------|---------|
| 添加密钥 / 新增账号 / add key | `keys/add-key-flow.md` |
| 小程序功能 / 小程序怎么用 / 如何添加验证码 / 如何备份 | `guide/miniprogram-guide.md` |
| 其他（默认：获取验证码） | `codes/get-code-flow.md` |

不确定时直接进入 `codes/get-code-flow.md`。
