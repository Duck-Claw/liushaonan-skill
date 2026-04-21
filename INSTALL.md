# 安装指南

## 前置条件

- 已安装 [Claude Code](https://docs.claude.com/claude-code)
- 具有 `~/.claude/skills/` 目录的读写权限

## 推荐安装方式

### macOS / Linux

```bash
# 进入 skills 目录（如果不存在就先创建）
mkdir -p ~/.claude/skills/
cd ~/.claude/skills/

# Clone 仓库
git clone https://github.com/<your-username>/liu-shaonan-product-thinking.git

# 确认结构正确
ls liu-shaonan-product-thinking/
# 应包含 SKILL.md
```

### Windows (PowerShell)

```powershell
# 进入 skills 目录
cd $HOME\.claude\skills\

# Clone 仓库
git clone https://github.com/<your-username>/liu-shaonan-product-thinking.git
```

## 不用 Git 的安装方式

1. 在 GitHub 页面点击 `Code > Download ZIP`
2. 解压缩后，重命名文件夹为 `liu-shaonan-product-thinking`
3. 移动到 `~/.claude/skills/` 目录下
4. 最终路径应为：`~/.claude/skills/liu-shaonan-product-thinking/SKILL.md`

## 验证安装

1. 重启 Claude Code
2. 在对话中输入 `/skills` 或查看侧边栏 Skills 列表
3. 应看到 `liu-shaonan-product-thinking`

## 首次测试

尝试向 Claude 发送：

> "我做了一款笔记工具，DAU 一直起不来，要不要加签到打卡？用刘少楠思维分析一下。"

如果 Claude 的回答开始**重新定义问题**（比如追问"去掉激励后用户还在吗"、"留存依赖什么"），说明 Skill 已经生效。

如果回答仍然是"建议引入成长体系、积分商城、排行榜……"这种常规 PM 方案，那 Skill 没被加载，请检查：

- 文件路径是否正确（`~/.claude/skills/liu-shaonan-product-thinking/SKILL.md`）
- `SKILL.md` 文件开头的 YAML frontmatter 是否完整
- 是否重启了 Claude Code

## 卸载

直接删除目录即可：

```bash
rm -rf ~/.claude/skills/liu-shaonan-product-thinking/
```

## 常见问题

**Q：可以和其他 Skill 同时使用吗？**
A：可以。Claude 会根据问题的内容选择性激活，互不干扰。

**Q：可以在 Cursor / Windsurf 里用吗？**
A：本仓库以 Claude Skill 格式组织。如果你用的是 Cursor 这类 IDE，把 `SKILL.md` 正文部分（去掉 frontmatter）作为 system prompt / custom rules 粘贴进去即可。

**Q：Skill 会泄露我的代码或数据吗？**
A：Skill 只是一段文本配置，不包含任何代码执行逻辑，也不会访问网络。它只改变 Claude 在对话中的思考方式。
