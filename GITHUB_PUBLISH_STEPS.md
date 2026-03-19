# GITHUB_PUBLISH_STEPS

以下步骤仅供你审核通过后手动执行。本项目当前已经完成本地 Git 初始化，但尚未连接远程仓库，也未推送。

## 推荐仓库命名

- 首选：`openclaw-16mbti`
- 备选：`openclaw-skill-16mbti`

## 推荐首个提交信息

```text
chore: prepare public release for openclaw-16mbti
```

## 1. 创建 GitHub 仓库

在 GitHub 网页端新建一个空仓库：

- Repository name：`openclaw-16mbti`
- Visibility：按你的需要选择 Public 或 Private
- 不要勾选自动生成 README、`.gitignore` 或 LICENSE

## 2. 进入本地发布目录

```powershell
cd E:\AIS\GitHub发布版\openclaw-16mbti-github-release
```

## 3. 检查当前状态

```powershell
git status
```

## 4. 添加文件并提交

```powershell
git add .
git commit -m "chore: prepare public release for openclaw-16mbti"
```

## 5. 关联远程仓库

将下面地址替换为你的实际 GitHub 仓库地址：

```powershell
git remote add origin https://github.com/<your-account>/openclaw-16mbti.git
```

如果之后想确认远程是否绑定成功：

```powershell
git remote -v
```

## 6. 推送主分支

```powershell
git push -u origin main
```

## 7. 如需打首个版本标签

建议标签：

```text
v1.0.0
```

创建并推送标签：

```powershell
git tag v1.0.0
git push origin v1.0.0
```

## 8. 发布前最后复查建议

- 再看一遍 `README.md`
- 再确认一次 `docs/dev/` 是否都要公开
- 再确认一次 `LICENSE` 是否符合预期
- 再跑一次 `git status`，确保没有临时文件混入
