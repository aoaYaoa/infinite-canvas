---
title: 待测试
description: 当前版本已实现但仍需人工验证的变更项
---

# 待测试

## 设置面板、视频与提示词来源上游同步

- 原因与范围：合并上游至 `7165daa`，同步设置面板改版、提示词瀑布流、HappyWan 视频支持、参数翻译中的首尾帧与音频输入、OpenAI 多图编辑修复，以及管理端和本地模式的提示词来源配置。
- 合并决策：保留 fork 已有修复；唯一冲突为上游修改已删除的测试源码，继续删除该文件，遵循不提交测试源码的要求。
- 验证范围：仅检查 Git 合并状态、差异格式与测试源码排除情况；TODO 清单无需调整。本次不执行构建、功能测试或服务器部署。
- 人工验证：需检查设置面板、提示词来源与同步、HappyWan 视频和多图编辑；本次未发起 AI 生成请求。

## MiniMax H3 与参考图处理上游同步

- 原因与范围：合并上游至 `0beced6`，同步 MiniMax H3 图片支持、参考图处理及 H3 视频分辨率修复；保留 fork 的 Grok 适配、历史媒体恢复及后台布局修复，版本号沿用上游 `v0.8.5`。
- 同步检查：合并无冲突，`git diff --check --cached` 通过，未合并文件及跟踪的测试源码均为零；TODO 清单无需调整。
- 部署验证：业务合并提交 `fc0a347` 已推送并部署，服务器 `docker compose -f docker-compose.deploy.yml build app` 成功；运行镜像与构建镜像一致（`107b06903530`），容器重启次数为零。内外网 `/api/health` 返回 `ok`，登录页均返回 200；在线数据库及独立备份的 `PRAGMA quick_check` 均返回 `ok`，启动日志未见错误，FFmpeg 6.1.4 可执行，三个平台的 Bridge 产物存在。构建使用的临时 4 GiB 交换空间已关闭并删除。
- 回滚准备：数据和配置备份位于 `/root/canvas-backups/sync-20261204-H4nm7x/data-and-config.tar.gz`，同目录 `database.sqlite3` 为 SQLite 在线备份、`build.log` 为构建日志；旧镜像保留为 `tigerowo-infinite-canvas:rollback-20261204`。
- 人工验证：需使用实际账号检查 MiniMax H3 图片生成、参考图输入和 H3 视频分辨率；不自动发起付费 AI 请求。

## v0.8.5 上游同步与部署

- 原因与范围：合并上游至 `527e358`，同步图片输出格式、参考素材拖拽排序、节点配置复制、画布复制粘贴和图片/视频渠道适配；保留 fork 的 Grok 适配、历史媒体恢复及后台布局修复。
- 合并决策：继续删除上游测试源码；图片历史恢复保留 fork 的存储键与任务图片恢复逻辑，并合入上游 MIME 类型处理，避免将所有输出格式默认为 PNG。
- 同步检查：`git diff --check --cached` 通过，未合并文件和跟踪的测试源码均为零；TODO 清单无需调整。
- 部署验证：业务合并提交 `77e9088` 已推送并部署，服务器 `docker compose -f docker-compose.deploy.yml build app` 成功；运行镜像与构建镜像一致（`3e0cd089fe62`），容器运行 `v0.8.5`，重启次数为零。内外网 `/api/health` 返回 `ok`，登录页均返回 200；在线数据库及独立备份的 `PRAGMA quick_check` 均返回 `ok`，FFmpeg 6.1.4 可执行，三个平台的 Bridge 产物存在。构建使用的临时 4 GiB 交换空间已关闭并删除。
- 回滚准备：数据和配置备份位于 `/root/canvas-backups/sync-20261202-Tx8WiJ/data-and-config.tar.gz`，同目录 `database.sqlite3` 为 SQLite 在线备份、`build.log` 为构建日志；旧镜像保留为 `tigerowo-infinite-canvas:rollback-20261202`。
- 人工验证：需使用实际账号检查输出格式、素材排序、节点配置复制和历史图片恢复；不自动发起付费 AI 请求。

## 视频分析与交互回复上游同步

- 原因与范围：同步 fork 最新代码并合并上游至 `b1f10a1`，包含 Agent/Codex 视频分析、推理流式展示、回复选项改版、视频布局及音频默认值修复；保留 fork 修复，继续排除测试源码。
- 同步检查：合并无冲突，差异检查通过，无测试源码被跟踪；TODO 清单未新增待办，无需调整。
- 部署结果：同步合并提交 `8f43e62` 已推送并部署，服务器 Docker 前后端构建成功，运行镜像与构建镜像一致，容器重启次数为零；内外网 `/api/health` 返回 `ok`，登录页返回 200；FFmpeg 6.1.4 可执行，三个平台的 Bridge 产物存在，启动日志未见错误。
- 回滚准备：数据和配置备份位于 `/root/canvas-backups/sync-20261120-3YYijF/data-and-config.tar.gz`，旧镜像保留为 `tigerowo-infinite-canvas:rollback-20261120`。
- 人工验证：需使用实际账号验证视频分析、推理流式展示和交互回复选项；不自动发起付费 AI 请求。

## Seedance 草稿与 Agent 上游同步

- 原因与范围：同步上游至 `dc1f1d7`，包含 Seedance 2.5 草稿和最终视频、Agent 上下文用量与压缩、技能切换及画布剪贴板修复；保留 fork 修复并继续排除测试源码。
- 合并与验证：无冲突，`go test ./...` 编译全部主服务包成功（仓库无测试源码），`bun run build` 生产构建成功；无测试源码被跟踪，待办清单无需调整。
- 回滚准备：服务器备份位于 `/root/canvas-backups/sync-20261117-8zmR9Z/data-and-config.tar.gz`，旧镜像保留为 `tigerowo-infinite-canvas:rollback-20261117`。
- 部署结果：业务合并提交 `d81d8c3` 已推送并部署；服务器前后端 Docker 构建成功，运行镜像与构建镜像一致，容器重启次数为零；内外网 `/api/health` 返回 `ok`，登录页返回 200，启动日志未发现错误，三个平台的 Bridge 产物存在。
- 人工验证：需使用实际账号验证 Seedance 草稿转最终视频，以及长对话压缩、技能切换和画布内外复制粘贴；本次尚未发起实际 AI 生成请求。

## 上游同步与历史图片恢复

- 原因与范围：同步上游至 `a166ac8`，保留 fork 的历史图片恢复和后台布局修复，继续排除测试源码。
- 合并决策：历史记录使用恢复后的图片列表生成 WebP 预览，同时保留图片地址、存储键及成功数量恢复逻辑。
- 验证：`go test ./...` 编译全部主服务包成功（仓库无测试源码）；`bun install --frozen-lockfile` 与 `bun run build` 成功，生产前端无依赖警告。测试源码和未合并文件检查均为零，待办清单无需调整。
- 部署结果：业务合并提交 `0a65781` 已推送并部署，服务器 Docker 构建成功，三个平台的 Bridge 产物存在。容器镜像与构建镜像一致；内外网 `/api/health` 返回 `ok`，登录页返回 200，SQLite `PRAGMA quick_check` 返回 `ok`，启动日志未发现错误。
- 回滚准备：数据和配置备份位于服务器 `/root/canvas-backups/sync-20261105-hMgtaP/data-and-config.tar.gz`，旧镜像保留为 `tigerowo-infinite-canvas:rollback-20261105`。
- 人工验证：重新进入含历史生成图片的页面，确认原图、预览和数量一致；新通道生图、生视频与语音需使用实际账号验证。
