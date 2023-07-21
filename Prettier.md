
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
