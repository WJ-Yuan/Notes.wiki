## 一、在src目录下新增public-path.js文件

**public-path.js**

```javascript
/* eslint-disable */
if (window.__POWERED_BY_QIANKUN__) {
  __webpack_public_path__ = window.__INJECTED_PUBLIC_PATH_BY_QIANKUN__
}
```

## 二、改造router

> 因qiankun是根据路由进行匹配微应用的，因此最好给微应用的路由配置加上`base: /微应用名称/`，而在`vue-router@4`中的写法则为`createWebHistory('/微应用名称/')`


```javascript
const APP_NAME = require('../../package.json').name

const router = createRouter({
  history: createWebHistory(window.__POWERED_BY_QIANKUN__ ? `/${APP_NAME}` + process.env.BASE_URL : process.env.BASE_URL),
  routes
})
```

## 三、修改src目录下的入口文件（一般是main.js或者index.js），导出 `bootstrap`、`mount`、`unmount` 三个生命周期钩子，以供主应用在适当的时机调用

**main.js**

```javascript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import store from './store'
// 微应用配置
import './public-path'

let app

const render = (props) => {
  // app 放置在 render 里避免再次进入不渲染问题
  app = createApp(App)
  const { container } = props

  app.use(store).use(router).mount(container ? container.querySelector('#app') : '#app')
}

// 子应用独立运行时
if (!window.__POWERED_BY_QIANKUN__) {
  render({})
}

/**
 * bootstrap ： 在微应用初始化的时候调用一次，之后的生命周期里不再调用
 */
export async function bootstrap () {
  console.log('bootstrap')
}

/**
 * mount ： 在应用每次进入时调用
 */
export async function mount (props) {
  console.log('mount', props)
  render(props)
}

/**
 * unmount ：应用每次 切出/卸载 均会调用
 */
export async function unmount () {
  console.log('unmount')
  app.unmount()
}
```

## 四、修改打包配置`vue.config.js`

```javascript
const { defineConfig } = require('@vue/cli-service')
const APP_NAME = require('./package.json').name

module.exports = defineConfig({
  devServer: {
    // 监听端口
    port: 8080,
    // 关闭主机检查，使微应用可以被 fetch
    disableHostCheck: true,
    // 配置跨域请求头，解决开发环境的跨域问题
    headers: {
      'Access-Control-Allow-Origin': '*'
    },
    proxy: {
    }
  },
  configureWebpack: {
    output: {
      // 微应用的包名，这里与主应用中注册的微应用名称一致
      library: APP_NAME,
      // 将你的 library 暴露为所有的模块定义下都可运行的方式
      libraryTarget: 'umd',
      // 注意，webpack5移除了jsonpFunction，不需要再配置
      // 按需加载相关，设置为 webpackJsonp_微应用名称 即可
      jsonpFunction: `webpackJsonp_${APP_NAME}`
    }
  }
})
```

## 五、在主应用添加配置

```javascript
{
    name: '唯一标志',
    entry: '子应用地址',
    container: '#appContainer',
    activeRule: '/activeRule'// 主应用根据该路由匹配子应用
 }
```

**其他**

子应用部署环境需要添加nginx允许跨域配置：

```nginx
 add_header 'Access-Control-Allow-Origin' '*' always;
```

##### 踩坑

`index.html`中不要有无法加载的js文件，否则会报错
