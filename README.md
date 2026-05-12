# hyperf-codestyle

> 让 AI 生成的代码符合 Hyperf 3.1 框架规范。

本 Skill 为 OpenClaw 提供 Hyperf 3.1 编码规范指导，激活后 AI 将遵循框架惯例生成代码，包括注解使用、依赖注入、目录结构、API 响应格式等。

---

## 适用范围

使用 OpenClaw 并经常用 AI 生成 Hyperf 代码的开发者。

**适用版本**：Hyperf 3.1 + Swoole

**触发场景**：
- 创建 / 修改 Controller、Model、中间件
- 使用注解（`#[AutoController]`、`#[Inject]` 等）
- 编写配置文件（`config/autoload/*.php`）
- 实现事件监听、命令行、协程等 Hyperf 特色功能

---

## 安装

### 方式一：从源码（推荐）

```bash
git clone https://github.com/maskxu/hyperf-codestyle.git ~/.qclaw/skills/hyperf-codestyle
```

### 方式二：从 .skill 文件

1. 下载 [hyperf-codestyle.skill](https://github.com/maskxu/hyperf-codestyle/releases/latest/download/hyperf-codestyle.skill)
2. 放入 `~/.qclaw/skills/` 目录

安装后重启 OpenClaw 即可生效。

---

## 核心规范

| 主题 | 规范 |
|------|------|
| **路由** | 用 `#[AutoController]` 自动路由，不用手动注册 |
| **依赖注入** | 用 `#[Inject]` 注解，不用 `make()` 或 `new` |
| **配置注入** | 用 `#[Value]` / `#[ConfigBean]`，不散落 `config()` |
| **API 响应** | 统一 `{ code: 200, msg, data }`，不用 `code: 0` / `message` |
| **目录结构** | Controller → Service → Model 分层 |
| **协程安全** | 禁止全局/静态变量，用 `Hyperf\Context\Context` |

---

## 参考文档

- [项目结构规范](references/project-structure.md)
- [注解速查表](references/annotations.md)
- [配置文件规范](references/config-files.md)
- [Hyperf 官方文档](https://hyperf.wiki/3.1/)

---

## License

MIT