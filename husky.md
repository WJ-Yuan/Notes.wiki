
## 什么是 husky

`husky` 是一个为 `git` 客户端增加 `hook` 的工具。安装后，它会自动在仓库中的 .git/ 目录下增加相应的钩子；比如 `pre-commit` 钩子就会在你执行 `git commit` 的触发。

安装：

```sh
npm install husky -D
```

## git hooks

`git hook` 的作用是在 git 执行特定事件（如 commit、push、receive 等）前后触发运行的自定义脚本类似于“钩子函数”，没有设置可执行的钩子将被忽略。这些动作包括提交，合并，推送等。

git hook 分为`客户端 hook `和`服务端 hook`。

### 客户端 hook

主要有四个：

- `pre-commit`：提交信息前运行，可检查暂存区的代码
- `prepare-commit-msg`： 不常用
- `commit-msg`： 非常重要，检查提交信息就用这个钩子
- `post-commit`：提交完成后运行

### 服务端 hook

- `pre-receive`：非常重要，推送前的各种检查都在这
- `post-receive`：不常用
- `update`：不常用

## 自动配置 husky

> 前置条件：需要项目目录已经有 git 仓库了

执行命令，初始化 husky 配置

```sh
npx husky-init && npm install
```

## pre-commit hook 检查提交代码是否符合规范

1. 安装 lint-staged 包

```sh
npm install lint-staged -D
```

这个包有以下两个功能：

- 只检查本次修改更新的代码
- 出现错误的时候，自动修复并且推送

2. 配置 `package.json`

`lint-staged` 仅仅是文件过滤器，不会帮你格式化任何东西，所以没有代码规则配置文件，需要自己配置一下，如：`.eslintrc`、`.stylelintrc` 等，然后在 `package.json`（也可以是 `lintstagedrc.js` 文件中配置） 中引入。

```json
{
  "scripts": {
    "lint:lint-staged": "lint-staged"
  },
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      // "prettier --write",// 如果报错可以删除 折行 因为json文件不能用注释
      "git add"
    ],
    "{!(package)*.json,*.code-snippets,.!(browserslist)*rc}": [
      "prettier --write--parser json"
    ],
    "package.json": ["prettier --write", "git add"],
    "*.{scss,less,styl,html}": [
      "stylelint --fix",
      // "prettier --write",// 如果报错可以删除 折行 因为json文件不能用注释
      "git add"
    ],
    "*.md": ["prettier --write", "git add"]
  }
}
```

3. 新增 pre-commit 脚本

在 `.husky` 文件夹中创建 `pre-commit` 文件， 路径为 `.husky/pre-commit`

**pre-commit**

```shell
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# Format and submit code according to lintstagedrc.js configuration
npm run lint:lint-staged
```

## commit-msg hook 检查提交信息

1. 安装 commitlint 相关包

```sh
npm install -D @commitlint/config-conventional @commitlint/cli
```

2. 配置 commitlint 规则

可以创建 `.commitlintrc.js` 文件，也可以在 `package.json` 中配置

```js
module.exports = {
  // 继承的规则
  extends: ['@commitlint/config-conventional'],
  // 定义规则类型
  rules: {
    // type 类型定义，表示 git 提交的 type 必须在以下类型范围内
    'type-enum': [
      2,
      'always',
      [
        'feat', // 新功能 feature
        'fix', // 修复 bug
        'docs', // 文档注释
        'style', // 代码格式(不影响代码运行的变动)
        'refactor', // 重构(既不增加新功能，也不是修复bug)
        'perf', // 性能优化
        'test', // 增加测试
        'chore', // 构建过程或辅助工具的变动
        'revert', // 回退
        'build', // 打包
      ],
    ],
    // subject 大小写不做校验
    'subject-case': [0],
  },
};
```

3. 新增 commit-msg 脚本

在 `.husky` 文件夹中创建 `commit-msg` 文件， 路径为 `.husky/commit-msg`

**commit-msg**

```shell
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npx --no-install commitlint --edit $1
```

## 【可选】自动生成 commit 信息以及使用 Emoji

1. 安装相关包

```sh
npm install @commitlint/cz-commitlint commitizen -D
```

2. 修改 package.json

在 `package.json` 中 新增以下内容

```json
{
  "scripts": {
    "commit": "git add . && git-cz"
  },
  "config": {
    "commitizen": {
      "path": "@commitlint/cz-commitlint"
    }
  }
}
```

3. 修改 commitlint 配置文件

```diff
module.exports = {
  rules: {
    // type 类型定义，表示 git 提交的 type 必须在以下类型范围内
    'type-enum': [
      2,
      'always',
-      [
-        'feat', // 新功能 feature
-        'fix', // 修复 bug
-        'docs', // 文档注释
-        'style', // 代码格式(不影响代码运行的变动)
-        'refactor', // 重构(既不增加新功能，也不是修复bug)
-        'perf', // 性能优化
-        'test', // 增加测试
-        'chore', // 构建过程或辅助工具的变动
-        'revert', // 回退
-        'build', // 打包
-      ],
+      [
+        '✨feat',
+       '🐛fix',
+        '📚docs',
+        '💎style',
+        '📦refactor',
+        '🚀perf',
+        '🚨test',
+        '🛠build',
+        '⚙️ci',
+        '🗑revert',
+      ],
    ],
  },
+  prompt: {
+    questions: {
+      type: {
+        description: '选择当前 commit 的类型',
+        enum: {
+          '✨feat': {
+            description: '新功能',
+            title: '✨Features',
+            emoji: '✨',
+          },
+          '🐛fix': {
+            description: '修复bug',
+            title: '🐛Bug Fixes',
+            emoji: '🐛',
+          },
+          '📚docs': {
+            description: '文档更新',
+            title: '📚Documentation',
+            emoji: '📚',
+          },
+          '💎style': {
+            description: '代码风格的更改(空格，逗号，缺少分号等)',
+            title: '💎Styles',
+            emoji: '💎',
+          },
+          '📦refactor': {
+            description: '代码重构(即不修复bug也不增加新功能)',
+            title: '📦Code Refactoring',
+            emoji: '📦',
+          },
+          '🚀perf': {
+            description: '性能提升',
+            title: '🚀Performance Improvements',
+            emoji: '🚀',
+          },
+          '🚨test': {
+            description: '添加测试文件或者更改测试文件',
+            title: '🚨Tests',
+            emoji: '🚨',
+          },
+          '🛠build': {
+            description:
+              '构建系统的更改或新的依赖更新，如webpack、gulp更改或者npm',
+            title: '🛠Builds',
+            emoji: '🛠',
+          },
+          '⚙️ci': {
+            description: 'ci配置的更改，如 travis、gitlab-ci',
+            title: '⚙️Continuous Integrations',
+            emoji: '⚙️',
+          },
+          '🗑revert': {
+            description: '恢复以前的提交（如git revert）',
+            title: '🗑Reverts',
+            emoji: '🗑',
+          },
+        },
+      },
+      scope: {
+        description: '变动访问，模块或者文件名(可skip)',
+      },
+      subject: {
+        description: '写一个简短的描述',
+      },
+      body: {
+        description: '提供更改的详细说明(可skip)',
+      },
+      isBreaking: {
+        description: '是否有破坏性更新',
+      },
+      breakingBody: {
+        description: '破坏性变更的详细描述',
+      },
+      breaking: {
+        description: '破坏性变更的详细描述简短描述',
+      },
+    },
+  },
};
```

4. 运行 `yarn commit` 进行选择

## 【可选】增加 changelog

1. 安装 `conventional-changelog-cli` 包

```sh
npm install conventional-changelog-cli -D
```

2. `package.json` 增加 script

```json
{
  "scripts": {
    "changelog": "conventional-changelog -p -i CHANGELOG.md -s"
  }
}
```

- 如果是第一次使用并且想要生成之前的所有 `changlog` 可以改为 `conventional-changelog -p -i CHANGELOG.md -s -r 0`。
- 同时也可以将 `yarn changelog` 的命令放在 `pre-commit` 中，每次提交自动生成 `changelog`。
