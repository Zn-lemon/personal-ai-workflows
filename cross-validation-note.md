# GitHub 上传步骤

## 网页端上传

1. 打开 GitHub，点击右上角 New repository。
2. 仓库名可以填写 `personal-ai-workflows` 或 `ai-workflow-system`。
3. 选择 Public 或 Private。如果包含任何个人细节，建议先设为 Private。
4. 不要勾选自动生成 README，因为本仓库已经包含 README.md。
5. 创建仓库后，点击 upload an existing file。
6. 把本文件夹内所有文件拖进去，提交 commit。

## 命令行上传

```bash
git init
git add .
git commit -m "init: add personal ai workflow system"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/personal-ai-workflows.git
git push -u origin main
```

## 上传前检查

上传前请确认没有包含手机号、邮箱、真实地址、API key、账户信息、真实持仓、私密路径、未公开项目细节或不希望公开的个人经历。

如果只是给活动方展示，建议使用 Public 仓库；如果后续还要继续加入私人工作流和真实项目记录，建议使用 Private 仓库。
