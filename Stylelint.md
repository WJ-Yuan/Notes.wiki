
它的功能和使用，都和 `ESLint` 类似，不过作用目标不同而已。
用来检查样式代码。

和 `Prettier` 的区别在于，它和 `ESLint` 一样，是一个 `linter`，会进行语义分析，能发现一些模式问题。在 Stylelint 15 之前，如果同时使用 `Stylelint` 和 `Prettier`，也需要使用 `stylelint-config-prettier`。Stylelint 15 废弃了所有风格规则，不会和 Prettier 冲突。

## 使用

### 安装

```sh
npm init stylelint
```

### 配置规则文件

1. 配置规则文件有三种类型：

- `package.json` 中的 `stylelint` 属性
- `.stylelintrc` 文件不带扩展名可以是 JSON 或 YAML 格式的。（或者添加一个文件扩展名：`.stylelintrc.json`，`.stylelintrc.yaml`，`.stylelintrc.js`）
- `stylelint.config.js` 文件输出的 JS 对象

以上三种文件，按顺序只会有一个文件生效，将该文件进行解析，使用解析后的对象

2. 安装额外的包

需要安装 `stylint-config-standard` 和 `stylelint-order`[CSS 属性排序插件(先写定位，再写盒模型，再写内容区样式，最后写 CSS3 相关属性)]，以及 `stylelint-scss` 插件(执行各种各样的 SCSS 语法特性检测规则(插件包))

```sh
npm install stylelint-config-standard stylelint-order stylelint-scss  -D
```

3. 编写配置文件

一般规则比较简单，如下：

```js
module.exports = {
  extends: ['stylelint-config-standard', 'stylelint-config-recess-order'],
  plugins: ['stylelint-scss'],
  ignoreFiles: [
    '**/*.{png,jpg,jpeg,gif,bmp,swf,svg,ico}',
    '**/*.{ttf,woff,eot}',
    '**/*.{yml,json}',
  ],
  rules: {
    'at-rule-no-unknown': null,
    'scss/at-rule-no-unknown': true,
  },
};
```

### 检测

#### 命令行

```sh
stylelint 'src/*.css'

stylelint "**/*.{css,scss,sass}"
```

#### VSCode Stylelint 插件

1. 删除代码，不再使用 prettier 来格式化样式文件(也可以不删不影响)

**setting.json**

```diff
- "[css]": {
-    "editor.defaultFormatter": "esbenp.prettier-vscode"
-  },
-  "[less]": {
-    "editor.defaultFormatter": "esbenp.prettier-vscode"
-  },
-  "[scss]": {
-    "editor.defaultFormatter": "esbenp.prettier-vscode"
-  },
```

2. 新增 styleint 保存文件格式化样式文件配置

```json
{
  "stylelint.enable": true,
  // 关闭编辑器内置样式检查（避免与stylelint冲突）
  "css.validate": false,
  "less.validate": false,
  "scss.validate": false,
  "stylelint.validate": ["css", "less", "postcss", "scss", "vue", "sass"],
  "editor.codeActionsOnSave": {
    // "source.fixAll": true, // 加这句会造成多次格式化，造成style误删
    "source.fixAll.eslint": true,
    "source.fixAll.stylelint": true // 开启stylelint自动修复
  }
}
```