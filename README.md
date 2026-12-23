# using-business-knowledge-base

`business-knowledge-base` 的消费端 skill：当仓库已有业务知识库时，用它按基线、属主文档和代码核验来回答业务问题。当前版本 **2.10.0**。

本 skill 需要与 producer skill 安装为同级目录：

```powershell
git clone https://github.com/WZZQS/business-knowledge-base-skill.git "$HOME\.dsh\skills\business-knowledge-base"
git clone https://github.com/WZZQS/using-business-knowledge-base-skill.git "$HOME\.dsh\skills\using-business-knowledge-base"
```

入口说明见 [SKILL.md](SKILL.md)。
