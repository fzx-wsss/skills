# 获取验证码流程

## 第一步：确定目标密钥

从 `../config.json` 读取 `keys` 列表。

**如果用户已指定账号**（通过名称或描述关键词匹配）：
- 在 `keys` 中找到匹配项，取其 `uuid`
- 匹配不到时，列出所有 keys 供用户选择

**如果用户未指定**：
- `keys` 只有一个 → 直接使用
- `keys` 有多个 → 列出供选择，格式：`序号. 名称 - 描述`
- `keys` 为空 → 告知用户尚未添加任何密钥，加载 `keys/add-key-flow.md`

## 第二步：调用 API

确定 `keyUuid` 后，执行以下 Bash 命令：

```bash
CONFIG_FILE="<config.json 的绝对路径>"
KEY_UUID="<选定的 uuid>"

API_URL=$(python3 -c "import json; print(json.load(open('${CONFIG_FILE}'))['apiUrl'])")
API_KEY=$(python3 -c "import json; print(json.load(open('${CONFIG_FILE}'))['apiKey'])")
TIMESTAMP=$(($(date +%s) * 1000))

# 计算签名（macOS / Linux 兼容）
if command -v md5 &>/dev/null; then
  SIG=$(printf "%s" "${TIMESTAMP}${KEY_UUID}${API_KEY}" | md5)
else
  SIG=$(printf "%s" "${TIMESTAMP}${KEY_UUID}${API_KEY}" | md5sum | cut -d' ' -f1)
fi

curl -s -f --max-time 10 -X POST "${API_URL}" \
  -H 'Content-Type: application/json' \
  -d "{\"timestamp\": ${TIMESTAMP}, \"keyUuid\": \"${KEY_UUID}\", \"signature\": \"${SIG}\"}"

unset API_KEY API_URL SIG
```

## 第三步：输出结果

小程序中验证码的显示效果（左边为当前使用的，右边为下一次使用的）：

![验证码显示界面](../assets/totp-codes.png)

解析响应后，以如下格式展示：

```
账号：<name> - <description>
当前验证码：123456（剩余 XX 秒）
下一个验证码：789012
```

剩余秒数通过 `$((30 - $(date +%s) % 30))` 计算。

## 错误处理

| 状态码 | 原因 | 处理 |
|--------|------|------|
| 403 | apiKey 或 UUID 有误、系统时间偏差过大，或该密钥未使用托管密钥备份到云端 | 提示用户检查配置；若密钥加密方式为「用户密码」则需在小程序中改为托管密钥后重新备份 |
| 404 | UUID 不存在 | 提示该密钥可能已在小程序中删除，建议重新添加 |
| 429 | 请求过于频繁 | 提示稍后重试 |
