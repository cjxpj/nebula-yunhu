# 云湖机器人

HTTP 回调 → 事件分发 → 执行用户词库 → 回复；支持完整消息类型、群组管理与看板接口。

- 版本：3.3.2
- 适配版本：7（引擎词库 API 代次；不一致会提示更新库或引擎）
- 地址：`github.com/cjxpj/nebula-yunhu`

## 引入

```n
$引入 云湖机器人$
```

`[广播函数]服务器启动 服务器` 直接从参数取 `%服务器%`，按 `访问路径` 注册 `POST /<访问路径>` 回调路由，并登记面板事件。为兼容旧配置，同时保留 `POST /yunhu` 路由。

## 配置

`private/system/config/云湖.yaml`：

```yaml
启用: true
词库: private/bot/yunhu/dic.n
密钥: <token>
访问路径: yunhu-bot
调试打印: false
```

| 键 | 含义 |
| --- | --- |
| `启用` | `true` 才处理回调事件 |
| `词库` | 用户词库：单个 `.n` 文件，或目录（执行其 `dic/*.n`） |
| `密钥` | 云湖开放接口 token（发送消息 / 查询接口用） |
| `访问路径` | 回调路径，缺省 `yunhu-bot`；留空使用 `yunhu`；始终兼容 `POST /yunhu` |
| `调试打印` | 输出收发报文与词库执行明细 |

在云湖控制台机器人配置中，把「消息订阅接口」填为 `http(s)://<域名>/<访问路径>`，并把机器人 Token 填入 `密钥`。

## 事件

事件按 `header.eventType` 分发；词库目录下每个 `.n` 都会按触发词执行，非空输出分别回复到来源会话。

| 事件 | 触发方式 |
| --- | --- |
| `message.receive.normal` | 消息正文；图片 / 视频 / 语音 / 文件消息触发 `【图片】` / `【视频】` / `【语音】` / `【文件】` |
| `message.receive.instruction` | 指令消息按正文触发（或有 `/%指令名%` 兜底） |
| `bot.followed` | `[内部]关注机器人` |
| `bot.unfollowed` | `[内部]取消关注` |
| `group.join` | `[群事件]群成员进群` |
| `group.leave` | `[群事件]群成员退群` |
| `button.report.inline` | `[按钮事件]<按钮 value>` |
| `bot.shortcut.menu` | `[菜单事件]<menuId>` |
| `a2ui.button.report` | `[按钮事件]A2UI_<actionName>` |
| `bot.setting` | `[群事件]机器人设置` |

同一 `header.eventId` 的重复投递会去重。事件变量见 [变量说明](管理面板/文档/变量.md)。

## 用户词库变量

```n
%来源%          // 群聊 / 私聊
%群号%          // 群 ID；私聊为空
%目标%          // 回复目标（群聊为群 ID，私聊为用户 ID）
%QQ%            // 发送者 / 操作用户 ID
%昵称% %头像%    // 昵称 / 头像 URL
%管理%          // owner / administrator / member / unknown
%主人%          // admin.txt 命中时为该用户 ID，否则为 null
%MsgId% %消息ID% // 消息 ID
%引用ID%        // 引用消息 ID
%消息类型%       // text / image / markdown / file / video / audio / html …
%data%          // 原始事件对象（event）JSON
```

`admin.txt` 放在词库根目录（`词库` 为文件时取其父目录），每行或用 `,` 分隔填写管理员用户 ID。

## 回复与主动发送

分发链路用 `$创建执行 独立$` 执行用户词库，并把 `接口/机器人函数.n` 中带 `@$机器人函数$` 的函数整表注入；账号词库直接按裸名调用，无需 `$引入`，也不用建实例。

### 当前会话

```n
$发送文本 你好$
$发送MD "**标题**" 按钮JSON$
$发送HTML "<b>你好</b>" 按钮JSON$
$发送图片 database/test.png$
$发送视频 database/demo.mp4$
$发送文件 database/doc.pdf$
$撤回 消息ID$
```

### 显式目标

```n
$发送 group 群号 你好$
$发送MD group 群号 "**内容**" 按钮JSON
$发送MD user 用户ID "**内容**" 按钮JSON
$发送图片 group 群号 database/test.png
$发送图片 user 用户ID database/test.png
$群单发 文本$                  // 目标读注入的 %群号%
$私聊 文本$                    // 目标读注入的 %QQ%
$群单发MD 群号 "**内容**" 按钮JSON
$私聊MD 用户ID "**内容**" 按钮JSON
$群单发图 群号 图片路径
$私聊图 用户ID 图片路径
$群单发视频 群号 视频路径
$私聊视频 用户ID 视频路径
$群单发文件 群号 文件路径
$私聊文件 用户ID 文件路径
$群撤回 群号 消息ID
$私聊撤回 用户ID 消息ID
```

按钮参数是云湖接口的 `buttons` 数组（按行分组）：

```n
按钮:[[{"text":"确认","actionType":3,"value":"confirm"},{"text":"查看","actionType":1,"url":"https://www.yhchat.com"}]]
$发送MD "请选择操作" %按钮%$
```

`actionType`：`1` 跳转 URL（配 `url`）、`2` 复制（配 `value`）、`3` 点击汇报（配 `value`，触发 `[按钮事件]<value>`）。

Markdown / HTML 发送还支持末尾追加 at 列表 JSON（仅群聊生效），例如 `$发送MD "**通知**" %空% %引用ID% ["用户1","用户2"]$`；类方法 `$湖.发送Markdown 接收类型 接收ID 文本 按钮 引用ID at列表$` 同样支持。

### 媒体、消息管理与查询

```n
$上传图片 图片源$               // 返回 imageKey
$上传视频 视频源$               // 返回 videoKey
$上传文件 文件路径$             // 返回 fileKey
$发送图片 key %按钮% %引用ID%
$编辑消息 消息ID group 群号 新文本
$编辑MD 消息ID group 群号 新Markdown
$编辑HTML 消息ID user 用户ID 新HTML
$撤回消息 消息ID group 群号
$批量发送 group "群1,群2" 通知内容
$批量MD user ["用户1","用户2"] 通知内容
$消息列表 group 群号 消息ID 前10 后10
$流式发送 group 群号 流式文本 text
```

`批量发送` / `批量MD` 的接收 IDs 支持逗号分隔或 JSON 数组；`消息列表` 返回接口 JSON。

### 机器人与群组

```n
$机器人信息$                    // 机器人基本信息 / 停用 / 封禁状态
$机器人群列表 页码 每页
$群信息 群ID
$群成员列表 群ID 页码 每页
$禁言 群ID 用户ID 秒数          // 0 解除，-1 永久
$移出群 群ID 用户ID
$群消息类型 群ID "text,image"   // 空串表示不限制
$创建标签 群ID 标签 颜色 描述 排序
$标签列表 群ID
$修改标签 群ID 标签 新标签 颜色 描述 排序
$删除标签 群ID 标签
$添加用户标签 群ID 用户ID 标签
$移除用户标签 群ID 用户ID 标签
```

### 看板

```n
$设置看板 group 群号 markdown "# 看板内容" 成员ID 过期时间戳
$设置全局看板 text "全局看板"
$取消看板 group 群号 成员ID
$取消全部看板
```

### 类方式

需要固定 token / 自定义基址或调用底层方法时，可使用类 `云湖`（构造时从配置读密钥）：

```n
湖:new $云湖$
$湖.设置密钥 <token>$
$湖.设置基址 https://chat-go.jwzhd.com/open-apis/v1$
$湖.群单发 群号 文本$
$湖.私聊 用户ID 文本$
$湖.发送Markdown group 群号 "**内容**" 按钮JSON$
```

类方法与上面的裸名函数一一对应，另提供 `上传`、`请求`、`文本体`、`媒体体`、`编辑体`、`ID列表` 等底层辅助方法。库内发送共用同一个实例，密钥每次按配置刷新；`$云.密钥$` 读取当前 token。

## 面板事件

| 事件 | 说明 |
| --- | --- |
| `yunhu_status` | 启用、回调路径、词库、密钥是否配置与最近事件统计 |
| `yunhu_sandbox_run` | 合成消息 / 私聊 / 图片执行词库，返回沙箱记录 |

## 数据目录

```text
private/bot/yunhu/dic.n               # 默认用户词库（支持单文件或目录 dic/*.n）
private/bot/yunhu/admin.txt            # 可选：管理员用户 ID 列表
private/system/config/云湖.yaml        # 云湖库配置
资源/云湖默认词库.n                    # 默认词库模板：启用后、词库文件夹不存在时自动释放
```

## 子包 / 模块

| 路径 | 说明 |
| --- | --- |
| `配置/main.n` | 数据根、配置读取、默认词库目录 |
| `公共.n` | 调试日志、共享实例、词库根 / 主人判定、状态表 |
| `网络回调.n` | 回调入口、事件解析与分发、多文件执行 |
| `注册管理面板.n` | 面板状态与沙箱事件 |
| `接口/main.n` | 类 `云湖` 的构造、请求、上传与基础辅助 |
| `接口/消息.n` | 发送、编辑、撤回、批量、消息列表、流式发送 |
| `接口/群组.n` | 机器人信息、群组管理、群标签 |
| `接口/看板.n` | 用户看板 / 全局看板 |
| `接口/机器人函数.n` | 注入账号词库的私有裸名函数（装饰器收集进 `f`） |
