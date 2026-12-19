# yunhu_sandbox_run

面板事件：用合成消息执行词库，返回沙箱记录（`messages`）。

支持字段：`dic` 词库路径、`dic_file` 指定词库文件（可省略）、`msg` 消息正文、`private` 是否私聊、`group_id` / `user_id` 发送者目标、`user` 昵称头像、`reply_id` 引用消息 ID、`images` 图片数组。沙箱下发送类方法只记录到 `messages`，不发起真实请求。
