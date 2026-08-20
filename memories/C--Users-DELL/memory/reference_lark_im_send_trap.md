---
name: reference_lark_im_send_trap
description: lark-cli im 发送消息的 @文件/stdin 陷阱 + 本机 lark 机器人身份是 codex虾
metadata: 
  node_type: memory
  type: reference
  originSessionId: 43fb9f2d-2e87-4185-85cb-23193f7294e9
---

`lark-cli im +messages-send` 的 `--markdown` / `--text` **不展开 `@file`、也不读 stdin（`-`）**——会把字面量 "@xxx.md" 或 "-" 当正文发出去（会返回 message_id 但内容是错的）。正确方式：`--markdown "$(cat file.md)"` 内联，或直接内联字符串。发完务必用 `im +messages-mget --message-ids <id>` 回读 `content` 字段验证真送达。

（注意：`docs +update --content @file` 是支持 @文件的；只有 `im send` 不支持。别混淆。）

撤回自己发的消息：`lark-cli im messages delete --message-id <id> --yes --as bot`（scope im:message:recall，7 天内、机器人发的可撤）。

本机 lark-cli 的 app 身份 = **codex虾**（cli_aa83798ac4615cc8）。`--as bot` 发的消息发送方就是 codex虾。用户的 **cc虾**（"Claude code控"智能体）是另一套集成，本工具**没有其凭证，无法冒充 cc虾 发送**。给用户发飞书消息只能走 codex虾 P2P，或 `--as user` 以用户本人身份。相关：[[project_feishu_bridge]]
