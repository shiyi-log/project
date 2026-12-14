# 技能库

共收录 **31 个用户与共享技能**、**4 个内置技能副本**。另有 [59 个插件技能及对应的版本和来源](EXTERNAL.md)。原有的 [project-documentation](../SKILL.md) 仍位于仓库根目录，独立使用。

## 按需安装

从下方选择技能，保留该目录中的说明、界面配置和引用文件。在仓库根目录运行以下示例可安装项目验收技能。目标已存在时会跳过，避免覆盖本机定制内容。

```sh
name=project-acceptance
dest="${CODEX_HOME:-$HOME/.codex}/skills"
if [ -e "$dest/$name" ] || [ -L "$dest/$name" ]; then
  printf '已存在，跳过 %s\n' "$name"
else
  mkdir -p "$dest" && cp -R "skill-library/skills/$name" "$dest/$name"
fi
```

新会话中可直接点名技能，例如「请使用 `$project-acceptance` 验收测试环境的订单流程，分别记录界面、持久化和实际送达结果」。涉及登录、服务管理或生产环境时，先核对目标及本次任务授权。

## 本次新增的 7 个技能

| 技能 | 用途 |
| --- | --- |
| [vue-vben-admin](skills/vue-vben-admin/SKILL.md) | 沿现有 Vben 工作区开发菜单、表格与弹窗，核对权限和数据回显 |
| [django-best-practices](skills/django-best-practices/SKILL.md) | 检查 Django 查询、并发写入、事务边界与历史迁移 |
| [project-review](skills/project-review/SKILL.md) | 按项目、PR 或工作区范围审查业务回归，区分新增问题与基线问题 |
| [project-acceptance](skills/project-acceptance/SKILL.md) | 核对浏览器、接口、存储和外部结果，记录验收结论与复验条件 |
| [docker-management](skills/docker-management/SKILL.md) | 核实 Compose 实例和挂载，处理定向变更、备份和恢复 |
| [production-deployment](skills/production-deployment/SKILL.md) | 核对上线范围、恢复点、分批切换、暂停条件与回滚兼容性 |
| [cc-switch-project](skills/cc-switch-project/SKILL.md) | 维护 CC Switch 的 Django 代理桥，验证额度、转发、流式响应和用量记录 |

## 开发流程

| 技能 | 用途 |
| --- | --- |
| [chinese-code-comments](skills/chinese-code-comments/SKILL.md) | 中文注释、提交信息和 PR 文案 |
| [implement-and-commit](skills/implement-and-commit/SKILL.md) | 限定改动范围、验证并创建本地提交 |
| [pr-to-release](skills/pr-to-release/SKILL.md) | 按仓库约定完成 PR、检查、合并与发布 |
| [project-ledger](skills/project-ledger/SKILL.md) | 维护项目台账、接口登记与版本记录 |
| [local-port-management](skills/local-port-management/SKILL.md) | 核对和登记开发端口，依赖本地端口管理器 |
| [resource-registration](skills/resource-registration/SKILL.md) | 盘点共享资源、登记归属并核对活动记录 |

## 界面与前端

| 技能 | 用途 |
| --- | --- |
| [accelint-ts-best-practices](skills/accelint-ts-best-practices/SKILL.md) | TypeScript 和 JavaScript 编码规范 |
| [apple-design](skills/apple-design/SKILL.md) | 按 Apple 平台设计规范检查界面和交互 |
| [frontend-design](skills/frontend-design/SKILL.md) | 设计前端视觉、布局和交互 |
| [vercel-react-best-practices](skills/vercel-react-best-practices/SKILL.md) | React 和 Next.js 性能实践 |
| [vue-best-practices](skills/vue-best-practices/SKILL.md) | Vue 组件与应用开发 |
| [vue-testing-best-practices](skills/vue-testing-best-practices/SKILL.md) | Vue 组件测试、模拟和端到端测试 |

## Python 与后端

| 技能 | 用途 |
| --- | --- |
| [fastapi](skills/fastapi/SKILL.md) | FastAPI 接口、模型与依赖 |
| [python-anti-patterns](skills/python-anti-patterns/SKILL.md) | 识别 Python 常见反模式 |
| [python-code-style](skills/python-code-style/SKILL.md) | 代码风格、命名和文档 |
| [python-patterns](skills/python-patterns/SKILL.md) | Python 编程惯例和类型提示 |

## 项目和运维

| 技能 | 用途 |
| --- | --- |
| [fuwu-production-login](skills/fuwu-production-login/SKILL.md) | 核对 Fuwu 线上版本及管理台访问 |
| [fuwu-release-management](skills/fuwu-release-management/SKILL.md) | 维护 Fuwu 发行服务和升级契约 |
| [mtproxy-node-repair](skills/mtproxy-node-repair/SKILL.md) | 核对受管节点服务归属、重启异常和健康状态 |
| [shop-protected-server](skills/shop-protected-server/SKILL.md) | 按当前授权只读核对 Shop 生产资产 |
| [sub2api-local-login](skills/sub2api-local-login/SKILL.md) | 验证 Sub2API 原站后台 |
| [sub2api-manager-local-login](skills/sub2api-manager-local-login/SKILL.md) | 验证 Sub2API 多站点管理台 |

## 共享工具

| 技能 | 用途 |
| --- | --- |
| [codexhost-delegation](skills/codexhost-delegation/SKILL.md) | 通过 CodexHost 委派和跟踪任务，依赖本地 CLI |
| [douyin-ide](skills/douyin-ide/SKILL.md) | 使用抖音开发者工具进行编译、预览和调试，依赖本地应用 |

## 内置技能副本

[imagegen](builtin/imagegen/SKILL.md) · [openai-docs](builtin/openai-docs/SKILL.md) · [skill-creator](builtin/skill-creator/SKILL.md) · [skill-installer](builtin/skill-installer/SKILL.md)

内置技能保留随附许可和资源，建议优先使用宿主自带的版本。单独复制目录不会安装工具、应用、连接或登录配置。

## 公开副本与本机差异

- 登录与服务器维护说明使用可移植步骤，省去特定机器的地址、账号、认证配置和资源位置。发布检查与代理委派以当前环境配置为准。
- 共享技能按实际文件收录，未提交指向本机应用的绝对符号链接。
- Vue 和 CodexHost 的部分元数据已整理为当前校验器支持的格式。TypeScript 和 React 资料整理了空白与引用，原目录缺失的延伸阅读已标明。
- 第三方内容沿用各目录内的作者、来源和许可说明。插件依赖及额外内置项见[外部清单](EXTERNAL.md)。
