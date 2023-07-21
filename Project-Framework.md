# Eslint

## 什么是 Eslint

JS 代码格式和风格检查器。

- 查出 JS 代码语法问题
- 根据配置的规则，标记不符合规范的代码
- 自动修复一些结构、风格问题

## 快速上手

### 1. 安装

```sh
npm install -D eslint
```

### 2. 初始化 eslintrc 文件

```sh
# （可以根据问题生成 rc）
npx eslint --init
#or
npm init @eslint/config
```

生成的 `.eslintrc.*` 文件如下：

```js
/**
*
√ How would you like to use eslint? · style
√ What type of modules does your project use? · esm
√ Which framework does your project use? · vue
√ Does your project use TypeScript? · No / Yes
√ Where does your code run? · browser
√ How would you like to define a style for your project? · guide
√ Which style guide do you want to follow? · standard-with-typescript
√ What format do you want your config file to be in? · JavaScript
Checking peerDependencies of eslint-config-standard-with-typescript@latest
The config that you've selected requires the following dependencies:

eslint-plugin-vue@latest eslint-config-standard-with-typescript@latest @typescript-eslint/eslint-plugin@^5.50.0 eslint@^8.0.1 eslint-plugin-import@^2.25.2 eslint-plugin-n@^15.0.0 || ^16.0.0  eslint-plugin-promise@^6.0.0 typescript@*
√ Would you like to install them now? · No / Yes
√ Which package manager do you want to use? · yarn
*
*/

module.exports = {
  env: {
    browser: true,
    es2021: true,
  },
  extends: ['standard-with-typescript', 'plugin:vue/vue3-essential'],
  overrides: [
    {
      env: {
        node: true,
      },
      files: ['.eslintrc.{js,cjs}'],
      parserOptions: {
        sourceType: 'script',
      },
    },
  ],
  parserOptions: {
    ecmaVersion: 'latest',
    sourceType: 'module',
  },
  plugins: ['vue'],
  rules: {},
};
```

### 3. 配置个性化规则

参见后续配置部分

### 4. 检查代码

#### 在命令行中使用

现在很少使用。

1. 检查并打印发现的问题

语法 `npx eslint [file|dir|glob]*`

```sh
# 检查多个文件
npx eslint file1.js file2.js

# 使用 glob 正则，检查目录下所有文件
npx eslint lib/**
```

2. 使用 `--fix` 自动修复问题

```sh
# index.js 中可自动修复的问题会被修复并忽略
npx eslint --fix index.js
```

#### 在 VSCode 中使用

安装 vscode Eslint 插件

> 需要注意，插件并不内置 Eslint 核心代码，而是自动查找项目中的 Eslint 库，在用户每次输入时调用 lint 命令，并在编辑器中标记代码问题。

如果希望在每次保持时，自动 fix 可修复问题，可以在 VSCode 中设置保存时修复：

**settings.json**

```json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

## 配置

配置文件是 Eslint 最主要的配置方式。

- 支持多种格式，按照 Eslint 查找顺序为 `.eslintrc.js`, `.eslintrc.cjs`, `.eslintrc.yaml`, `.eslintrc.yml`, `.eslintrc.json`, `package.json` 下的 `eslintConfig` 字段，相同目录下只有一个配置文件会生效。
- Eslint 配置的主要内容包括 执行环境 `env`、全局变量 `globals`、规则 `rules`。

### 语言环境配置

不同的执行环境会向 JS 注入不同的全局变量。另外不同 ES 语法版本支持的语法和特性有所不同。
为了 Eslint 能正确识别代码是否规范合法，我们必须配置代码的执行环境和支持的语法选项。

#### 环境 env

Eslint 默认不开启任何环境，可以在 env 字段下使用 `"[env_name]": true` 的方式开启，环境之间不会互斥，可以同时开启多个环境，如：

```json
{
  "env": {
    "browser": true,
    "node": true,
    "es6": true
  }
}
```

常见的环境有：

`browser`: 浏览器全局变量。
`node`: `Node.js` 全局变量和作用域。
`es6`: 支持 `ES6` 语法（不含 `ES module`），并开启 `ES6` 语法解析选项。

#### 全局变量 globals

> 每个模块和外部依赖都有可能注入自己的全局变量，为了避免这被识别成错误，需要在配置中指出代码中用到的外部全局变量。

`globals` 字段用于设置代码中的全局变量，语法为 `{"var_name": "off"|"readonly"|"writable"}`, 如：

```json
{
  "globals": {
    "$": "readonly",
    "globalState": "writable"
  }
}
```

`"off"` 的作用在于关闭 `env` 带来的全局变量，如在支持大部分 `ES2015` 语法，但不支持 `Promise` 的浏览器中，可以设置：

```json
{
  "env": {
    "es6": true
  },
  "globals": {
    "Promise": "off"
  }
}
```

#### 解析选项 parserOptions

在 `Eslint` 解析的时候提供一些语言特性的支持，如 ES 语法、JSX。Eslint 默认支持 ES5 语法。

```json
{
  "parserOptions": {
    /* ecmaVersion: 指定 ECMA 语法版本
     *  取值：
     *      - "latest": 使用最新版本，现在 (2021) 等同于 12
     *      - 版本号：3, 5（默认）, 6, 7, 8, 9, 10, 11, 12
     *      - 年份命名法：2015(=6), 2016(=7), 2017(8) ...
     */
    "ecmaVersion": "latest",

    /* sourceType: 脚本类型，普通脚本 或 ES 模块脚本
     *  取值："script"（默认） | "module"(ES 模块脚本）
     */
    "sourceType": "module",

    /* ecmaFeatures: 支持的特性语法*/
    "ecmaFeatures": {
      // 支持在全局使用 return
      "globalReturn": true,

      // 默认使用严格模式（ES 5 或 以上）
      "impliedStrict": true,

      // 支持 JSX 语法
      "jsx": true
    }
  }
}
```

**开启更高的 ES 解析选项并不会自动支持对应的 ES 全局变量**。所以，为了支持最新的 ES 语法：

```json
{
  "env": {
    // 支持 es 语法全局变量识别，这是必须的
    "es202": true
  }
  /* 下面是可选的，因为 es2021 会自动设置 "ecmaVersion": 12
  "parserOptions": {
    "ecmaVersion": latest
  }
  */
}
```

#### 使用其他解析器 parser

Eslint 默认使用的是 `Espree` 解析器。你也可以通过 `parser` 字段使用其他解析器。

解析器需要满足两个条件：

- 必须是一个 Node 模块，并且在配置文件所在目录下能找到。比如同目录下的 npm 包，一个由路径指定的 js 文件。
- 满足 Eslint 解析器接口。

> 如果项目中用到一些语言增强工具（TypeScript、Babel）或者框架（React、Vue），就需要使用与之对应的解析器。

以 ts 为例：

1. 在 `.eslintrc.json` 对应的目录下安装解析器

```sh
npm install -D @typescript-eslint/parser
```

2. 在配置文件中配置解析器

```json
{
  "parser": "@typescript-eslint/parser"
}
```

> **使用其他插件时，parserOptions 仍然有效，它会作为参数传递给解析器。**

### 规则配置 rules

`rules` 是 Eslint 中最重要的配置，里面规定了将采用哪些规则去约束代码。

#### 规则语法

Eslint 提供了大量内置规则。
规则的配置语法是

```json
{
  "rules": {
    "rule_name": state | [state, ...options]
  }
}
```

其中，`state` 代表枚举值：

- `"off"` 或者 `0`: 关闭规则，常用于关闭某个来自 extends 中的规则。
- `"warn"` 或者 `1`: 规则校验不通过时发出 warning 提示。
- `"error"` 或者 `2`: 规则校验不通过时发出 error 提示，返回 1，表示 lint 检查不通过。

示例如下：

```json
{
  "rules": {
    // 使用 "off", "warn", "error"
    "no-console": "warn",
    // 使用数字（不推荐，语义不明确）
    "for-direction": 1,
    // 数组语法，但没有额外配置项
    "no-else-return": ["error"],
    // 数组语法，一个配置项
    "eqeqeq": ["error", "always"],
    // 数组语法，多个配置项
    "quotes": ["error", "double", { "avoidEscape": true }]
  }
}
```

### 使用插件 plugins

`plugins` 插件插件用于为 Eslint 新增额外的处理器、配置、解析器、自定义 Eslint 规则等等，以增强 Eslint 的功能。

一个插件能带来：

- `额外的规则`，如`{"rules": {"react/boolean-prop-naming": "warning"}}`。
- `环境`，如`{"env": {"jest/global": true}}`。
- `配置`，如`{"extends": ["plugin:react/recommended"]}`。
- `预处理器`，如`{"process": "a-plugin/a-processor"}`。

- 插件使用前，需要先在配置文件的目录上安装对应的 npm 包。安装插件之后，就可以在 Eslint 的 plugins 数组中添加该配置文件需要使用的插件。
- **插件的各项规则配置都是默认关闭的**，所以 plugins 只是使用插件功能的前提，你必须在 `rules`, `extends`, `env` 中开启你需要的规则特性。

#### 插件的命名

插件包必须以 `eslint-plugin-<plugin-name>` 形式命名，在 `.eslintrc` 文件中，可以按照一以下方法使用：

- `eslint-plugin-<plugin-name>` 缩写 `<plugin-name>`: 如 `eslint-plugin-jquery` 缩写 `jquery。`
- `@<scope>/eslint-plugin-<plugin-name>` 缩写 `@<scope>/<plugin-name>`: 如 `@jquery/eslint-plugin-jquery` 缩写 `@jquery/jquery`。
- `@<scope>/eslint-plugin` 缩写 `@<scope>`: 如 `@jquery/eslint-plugin` 缩写 `@jquery`。

### 继承配置 extends

使用 `extends` 能很方便地继承已有配置，包括 rules, env, extends 等。
配置继承与面向对象中“类的继承”类似。
extends 数组包含了配置中继承的所有父配置，当只有一个父配置时，也可以使用 `{"extend": "config-name"}` 的形式。

父配置可以有以下几种来源指定方式：

- Eslint 内置配置 `"eslint:recommended"` 和 `"eslint:all"`。
- 共享配置的包名称 `"eslint-config-<config-name>"`, 命名及其缩写和插件命名类似。

```json
{
  "extends": ["standard"] // 同 eslint-config-standard
}
```

- 插件内导出的配置 `"plugin:a-plugin/config"`, `plugin:`前缀为了区分简写下的配置和插件包名。

```json
{
  // 别忘了 plugins
  "plugins": ["react"],
  "extends": ["plugin:react/recommended"]
}
```

### 通过 Glob 匹配应用配置 overrides

`overrides` 支持通过 `Glob 模式` 匹配特定文件集合，以额外应用不同的配置。也就是对某些特定的文件执行额外的特定检查。

- overrides 是一个`配置对象数组`，里面的对象支持大部分的 Eslint 配置，而且多了用于匹配文件的 `files` 数组和 `excludedFiles` 数组。当对文件进行 lint 检查时，目标文件相对于配置文件的相对路径会与这两组 glob 模式进行匹配。

比如，我们经常需要在项目中根据文件类型应用不同的规则。

```json
/* ./src 目录下除了 a.js 下的 js 文件应用 no-alert 规则 */
{
  "overrides": [
    {
      "files": ["src/*.js"],
      "excludedFiles": "a.js",
      "rules": {
        "no-alert": "warn"
      }
    }
  ]
}
```

### 忽略文件 ignorePatterns

`ignorePatterns` 数组包含了一组 `glob` 模式，当文件路径匹配其中任意一个时被忽略，作用类似 `.gitignore`。

一般都不希望对打包产物进行 lint 检查：

```json
{
  "ignorePatterns": ["**/dist/**", "**/output/**"]
}
```

### 配置层级与规则合并

#### 配置文件的层级

尽管一个目录下只有一个配置文件会生效，但 ESLint 支持在不同目录层级下放置多个配置文件。执行文件 lint 时，会从当前文件的目录开始，逐级往上查找配置文件，直到根目录或 遇到 `{"root": true}` 的配置，并合并不同层级的配置。
注：应该在项目根目录下设置 `{"root": true}` 避免不必要的查找和影响。

#### 配置的优先级

由于 ESLint 支持多处配置，配置之间可能会冲突，优先级如下：

- 配置类型上： 注释 > 命令行参数 > 配置文件
- 文件层级上：（相对目标文件）近 > 远
- 同一目录内：（只会采用一个配置文件）js > cjs > yaml > yml > json > package.json
- 同一配置内：overrides > rule > extends
- 同一选项内：后者 > 前者

#### 规则的覆盖

当多个地方的 rules 配置出现相同规则时，

- 如果该规则没有配置选项（只支持错误等级），则简单应用最高优先级。

- 如果该规则支持额外配置选项，且高优先级的规则配置没提供选项，则继承低优先级的选项；否则，只应用高优先级的配置和选项。如：

  - `"eqeqeq": ["error", "allow-null"]` + `"eqeqeq": "warn"`（高优先级） = `"eqeqeq": ["warn", "allow-null"]`
  - `"quotes": ["error", "single", "avoid-escape"]` + `"quotes": ["error", "single"]`（高优先级） = `"quotes": ["error", "single"]`

## 总结

对于 Eslint 的不同配置的总结如下：

- `env` 用于指定 Eslint 检查时的执行环境
- `globals` 用于指定哪些全局变量是可用的，哪些是不可用的（通常是因为外引得包新增了全局变量或者某个执行环境中没有这个全局变量）
- `parserOptions` 用于指定 Eslint 检查时支持使用的 ES 语言版本特性或其他特性，比如支持 es6（因为 Eslint 默认支持 es5 的语言特性）
- `parser` 用于指定其他的解析器而不使用 Eslint 自带的解析器
- `rules` 用于指定 Eslint 检查时的规则
- `plugins` 用于增强 Eslint 本身的功能，如新增处理器、配置、解析器、自定义 Eslint 规则，但是不是说这些功能就用上了，还需要在当前的配置文件中指定使用
- `extends` 用于扩展当前的 rc 配置文件的配置，让当前的规则文件继承 extends 的配置，这样我们就可以使用别人的 Eslint 配置
- `overrides` 用于对某些特定的文件执行额外的特定检查，是一个对象数组，对象的想和 Eslint rc 的配置项是一致的，除了多了 `files` 和 `excludedFiles`
- `ignorePatterns` 类似 `.eslintignore`，对某些文件不执行 Eslint 检查

# Prettier

`Prettier` 是一个代码格式化工具，它不负责代码检查，只负责按它自己的一套规则进行格式化。

它支持下面这些语言的格式化：

- JavaScript (including experimental features)
- JSX
- Angular
- Vue
- Flow
- TypeScript
- CSS, Less, and SCSS
- HTML
- Ember/Handlebars
- JSON
- GraphQL
- Markdown, including GFM and MDX
- YAML

## 开始

### 1. 安装 prettier 包

```sh
npm install -D prettier
```

### 2. 新增 prettier 格式化配置

格式化规则还可以写在如下文件中(按优先级由高至低排列)：

1. 项目的 package.json 文件中
2. .prettierrc.json 或 .prettierrc.yml 文件中
3. .prettierrc.js 或 prettier.config.cjs 文件中

- `.prettierrc.json` 用来配置 Prettier 的格式化方式，做到定制化。
- `.prettierignore` 类似于 .gitignore 用来忽略一些目录或者文件，在格式化是会忽略他们。

常用的 `.prettierrc` [配置](https://prettier.io/docs/en/options.html)如下：

```json
{
  "trailingComma": "none", // 多行时是否打印尾随逗号
  "printWidth": 130, // 单行长度，超过换行
  "bracketSpacing": true, // 是否在对象前后添加空格-eg: { foo: bar }
  "arrowParens": "always", // 单参数箭头函数参数周围是否使用圆括号-eg: (x) => x
  "tabWidth": 2, // 缩进长度
  "semi": true, // 句末是否使用分号
  "singleQuote": true, // 是否使用单引号
  "jsxBracketSameLine": true // 多属性html标签的‘>’折行放置
}
```

### 3. 执行代码格式化

方法有两种。

#### 命令行

```sh
npx prettier --write .
```

#### VSCode Prettier 插件

**setting.json**

```json
  "editor.formatOnSave": true, // 保存时格式化
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[html]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[scss]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[less]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[vue]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
```

## 配置项详解

### printWidth

列宽，缺省值为 `80`

### tabWidth

缩进宽度，缺省值为 `2`

### useTabs

是否使用 tab 缩进，缺省值为 `false`

### semi

是否使用分号，缺省值为 `true`

### singleQuote

是否使用单引号包裹字符串，缺省值为 `false`

### quoteProps

是否使用引号包裹对象的键名，缺省值为 `as-needed`

- `as-needed` 当且仅当对象中特定键名需要被引号包裹时，使用引号包裹特定键名
- `consistent` 如果对象中至少存在一个键名必须被引号包裹时，使用引号包裹所有键名
- `preserve` 不做任何特殊处理

### trailingComma

多行时使用尾后逗号，缺省值为 `es5`

- `none` 不使用
- `es5` 仅使用多行数组尾后逗号和多行对象尾后逗号
- `all` 尽可能多地使用尾后逗号，在 `es5` 的基础上，还在函数的参数列表中使用尾后逗号

### bracketSpacing

是否在对象的字面量形式的两个花括号的内侧使用空格作为间隔，缺省值为 `true`

- `true` 使用
- `false` 不使用

### arrowParens

是否使用括号包裹箭头函数的参数，缺省值为 `always`

- `avoid` 尽可能省略
- `always` 总是使用

### rangeStart

设定格式化范围的起点，缺省值为 `0`

### rangeEnd

设定格式化范围的终点，缺省值为无穷大。

注意：.inf 即 YAML 中的无穷大。

### requirePragma

是否只格式化那些文件顶部有 Pragma 指令（一种特殊注释）的文件，缺省值为 `false`

### insertPragma

格式化完成后，是否在文件顶部插入 Pragma 指令（一种特殊注释），缺省值为 `false`

### proseWrap

markdown 文件是否折行

- `always` 总是折行
- `never` 不折行
- `preserve` 不处理（缺省值）

### htmlWhitespaceSensitivity

是否使用空白字符格式化 HTML 文件

- `css` 按照 CSS 的 display 属性，块元素格式化，内联元素不格式化（缺省值）
- `strict` 都不格式化
- `ignore` 都格式化

### endOfLine

行尾符

- `auto` 不处理
- `lf` 换行符 Linux 或 macOS（缺省值）
- `crlf` 回车符+换行符 Windows
- `cr` 回车符

## 与 Eslint 集成

ESlint 与 Prettier 可能会冲突，故需做如下设置：

1. 安装 `eslint-config-prettier` 插件

```sh
npm i -D eslint-config-prettier
```

2. 在 eslint 的配置文件中写入以下内容

```json
{
  "extends": ["plugin:prettier/recommended"] // 避免与 prettier 冲突
}
```

