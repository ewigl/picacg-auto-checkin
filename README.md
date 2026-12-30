## PicACG 哔咔漫画 定时自动签到 （打哔咔）

> 利用 Github Actions 定时任务实现自动签到，支持多账户，支持 Telegram 通知。

[![PicACG-Auto-Checkin](https://github.com/ewigl/picacg-auto-checkin/actions/workflows/Checkin.yml/badge.svg)](https://github.com/ewigl/picacg-auto-checkin/actions/workflows/Checkin.yml)

### 使用方法

1. Fork 此仓库。
2. 在 fork 后的仓库中启用 Actions。
3. 按如下格式配置仓库变量（Actions secrets and variables）。
   - **ACCOUNTS**：账户信息，多个账户配置示例如下。推荐使用 [JSON 格式化工具](https://jsoneditoronline.org/) 进行编辑以避免格式出错。

     ```json
     [
       {
         "name": "这里填写账户备注",
         "email": "这里填写邮箱",
         "passwd": "这里填写密码"
       },
       {
         "name": "这里填写账户备注，只有一个账户可以删除这一条{}记录",
         "email": "这里填写邮箱，有两个以上账号自行在下方添加新的{}记录。",
         "passwd": "这里填写密码"
       }
     ]
     ```

   - **TELEGRAM_TOKEN**: （可选）Telegram 通知的 Bot Token。
   - **TELEGRAM_TO**: （可选）Telegram 通知的 Chat ID。

### 注意事项

根据 [Github 的政策](https://docs.github.com/zh/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/disabling-and-enabling-a-workflow?tool=webui)，当 60 天内未发生仓库活动时，将自动禁用定时 Workflow。需要再次手动启用。
