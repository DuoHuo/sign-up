# 多火社团 · 报名仓库

南京信息工程大学「多火」社团报名入口。提交一个 Pull Request，把信息填在 PR 正文里，即完成报名。

## 怎么报名

1. **Fork** 本仓库到自己的账号
2. 在 fork 里新建分支，推一个**空提交**（报名信息不放进文件，而是填在 PR 正文里）：
   ```bash
   git checkout -b sign-up
   git commit --allow-empty -m "sign up"
   git push origin sign-up
   ```
3. 向 `main` 分支发起 **Pull Request**，按模板填好个人信息，等待审核 ✅

## 用 AI 代劳？

把你的信息（姓名 / 学院 / 专业 / 联系方式 / 爱好）发给 AI，让它读 [`.agents/skills/sign-up/SKILL.md`](.agents/skills/sign-up/SKILL.md) 替你完成整个流程。

---

Git 教程：https://liaoxuefeng.com/books/git/introduction/index.html
