# 冷月系—第三方平台

让 AstrBot 在一个面板里安排 B 站和小黑盒的浏览活动，并把值得分享的内容带回聊天。

## 可以做什么

- 分别管理两个平台的账号、浏览来源和互动权限。B 站支持推荐、分区和特别关注，小黑盒支持选择帖子分区。
- 通过日程表查看今天的安排、调整单项活动，或重新生成剩余时段。已完成、正在进行和手动安排的活动会保留。
- 结合字幕和视频画面分析 B 站内容，按评分、权限和额度决定是否分享或互动。
- 查看实际活动和浏览记录，按需生成 B 站活动回顾、日报或周报。

## 如何使用

1. 在 AstrBot 插件市场安装本插件，或通过本仓库地址安装。需要 **AstrBot 4.29.4 或以上版本**。
2. 在左侧扩展功能打开「（月）第三方平台」。选择要使用的平台，在「账号连接」添加账号并扫码登录。
3. 在总览打开全局配置，选择 AstrBot 的模型、设置允许活动的时间窗。绑定接收会话后可接收分享。
4. 按需设置各账号的浏览、分享及互动权限，再启动自主活动。总览可同时查看各平台的今日安排。

B 站抽帧需要 **FFmpeg** 和支持图片输入的模型。视频直读依赖所选模型的媒体支持，失败时可回退到抽帧。小黑盒接入依赖当前平台接口和账号状态。

如从旧 B 站或小黑盒插件迁移，可先备份原数据并停用旧插件，再启用新版。详细设置、资料存储和旧版差异见[使用与配置](docs/CONFIGURATION.md)和[新旧版功能对照](docs/COMPARISON.md)。

## 同系列插件

由 **YepStar** 维护，属于「冷月系」，可按需搭配使用。

- 搭配自然意图分析，可以说「看看今晚有什么安排」或「把小黑盒浏览挪到九点」。查看、调整和重排日程仍受原有权限控制。 [自然意图分析](https://github.com/YepStar/astrbot_plugin_intent_bridge)
- 搭配并行记忆分支，可以整理实际发生的公开浏览经历。平台私信保留各自的范围。 [并行记忆分支](https://github.com/YepStar/astrbot_plugin_memory_branches)
- 搭配网易云音乐 1.4.8 或以上版本，可以把自主听歌排进统一日程。播放和「一起听」仍由音乐插件负责。 [网易云音乐](https://github.com/YepStar/astrbot_plugin_netease_browser)

## 使用细节

- 重排只影响今天剩余的自动安排。一个可用时间窗可以包含多轮，全局平台权重留空时由插件结合偏好自主规划。
- 自然语言日程工具分别为 `third_party_schedule_list`、`third_party_schedule_change` 和 `third_party_schedule_regenerate`，可在自然意图分析的「工具」页查看。
- 听歌会话最长一小时，普通平台网络动作默认 45 秒。超时或送达不确定时保留实际状态。具体联动场景见[音乐调度测试](tests/test_music_execution.py)。
- B 站的「生活与总结」「安全与工具」「视频分析」分别管理活动总结、对外行为与视频处理。私信图片和只读查询可分别设置。 [配置说明](docs/CONFIGURATION.md)

## 来源与致谢

- **chenluQwQ、claude** 的 B 站 AI Bot 提供了 B 站接口、扫码登录、视频分析、自动浏览和互动的基础。 [B 站 AI Bot](https://github.com/chenluQwQ/astrbot_plugin_bilibili_ai_bot) · [MIT 许可证](docs/LICENSE-bilibili_ai_bot)
- **RyanVaderAn** 的小黑盒适配器提供了登录、分区和帖子读取、通知、评论、多账号与去重的基础。 [小黑盒适配器](https://github.com/674537331/astrbot_plugin_xiaoheihe_adapter) · [MIT 许可证](docs/LICENSE-xiaoheihe_adapter)

YepStar 负责统一日程、平台工作台与系列联动。原作者声明和许可证保留在仓库中。 [项目许可证](LICENSE) · [源码来源与审计](docs/source-audit.json)
