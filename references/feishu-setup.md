# 飞书配置模板

首次使用时的配置文件模板，保存为 workspace 下的 `.research-workflow-config.json`：

```json
{
  "feishu": {
    "app_id": "",
    "app_secret": "",
    "push_target": "",
    "push_type": "chat",
    "timezone": "Asia/Shanghai"
  },
  "daily_report": {
    "article_enabled": true,
    "literature_enabled": true,
    "report_time": "22:00",
    "cron_timezone": "Asia/Shanghai"
  },
  "archive": {
    "article_base": "科研小助手/文章存档",
    "literature_base": "文献小助手/文献存档",
    "pdf_base": "文献小助手/文献原文",
    "daily_backup": "科研小助手/日报"
  },
  "version": "1.0.0"
}
```

## 配置向导

当 `.research-workflow-config.json` 不存在时，向用户展示：

> 🔧 **欢迎使用科研工作流！首次使用需要配置飞书信息。**
>
> 日报将通过飞书消息推送到指定对话，请提供以下信息：
>
> 1. **飞书应用 App ID**
>    - 登录 [飞书开放平台](https://open.feishu.cn/) → 创建自建应用 → 获取 App ID
>
> 2. **飞书应用 App Secret**
>    - 同一应用页面 → 获取 App Secret
>
> 3. **推送目标 ID**
>    - 推送到个人：填写你的 Open ID（在飞书开放平台 → 应用 → 权限管理中获取）
>    - 推送到群聊：填写群聊的 Chat ID（将应用添加到群聊后获取）
>
> 4. **时区**（可选，默认 Asia/Shanghai）

用户信息收集完成后：
1. 填充配置文件并保存
2. 检查 feishu 扩展是否已安装：
   - 已安装：更新配置
   - 未安装：提示用户安装（`openclaw ext install feishu`），并提供配置指引
3. 创建 cron 定时任务（每日 22:00 触发日报生成）
4. 创建存档目录结构
5. 提示配置完成，可以开始使用
