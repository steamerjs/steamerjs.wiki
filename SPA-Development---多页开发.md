## 新建页面和页面相关逻辑
starter-kit已支持多个入口js文件，并借助`getJsFile`方法，根据约定，自动扫描js相关文件。具体调用在`config/project.js`中，目前约定是`src/page/xxx/main.js`此类js文件。你也可以不借助这个能力，自己在`webpack.dev.js`和`webpack.prod.js`中设定。

新建`html`文件，则直接在`src`目录下新建即可，注意html文件名和主逻辑js所在文件夹名相同。如`index.html`和`src/page/index`


## 多页面开发
采用了以下自研的插件
* [html-res-webpack-plugin](https://github.com/lcxfs1991/html-res-webpack-plugin)
* [copy-webpack-plugin-hash](https://www.npmjs.com/package/copy-webpack-plugin-hash)
* [extract-text-webpack-plugin-steamer](https://www.npmjs.com/package/extract-text-webpack-plugin-steamer)

目前借助[steamer-webpack-util](https://github.com/SteamerTeam/steamer-webpack-utils)中的 `getHtmlFile`方法，自动扫描html文件。除此以外，若需要注入js, css等资源，可借助[html-res-webpack-plugin](https://github.com/lcxfs1991/html-res-webpack-plugin)插件的能力，既可以使用以前的替换匹配的方式，也可以进行配置。更多配置可参考插件文档。

如果entry是js/index：

```javascript
entry: {
  "js/index": path.resolve("src/page/js/index")
}
```

那么你可以这样配置js和css文件：

```html
<link rel="stylesheet" href="js/index">
<script src="js/index"></script>
```

如果你使用[copy-webpack-plugin-hash](https://www.npmjs.com/package/copy-webpack-plugin-hash)插件复制js库，那么你可以这样配置：

```html
<script src="libs/zepto"></script>
<script src="libs/jquery"></script>
```


## 自定义选择 entry chunk 和 html 文件
借助[steamer-webpack-util](https://github.com/SteamerTeam/steamer-webpack-utils)中的 `filterHtmlFile` 和 `filterJsFile` 方法，可以对由 `getJsFile` 和 `getHtmlFile` 生成的 js 或 html 文件进行选择。

如，选择 `index` 名称的 `html` 文件

```javascript
// configWebpack.html 是来自 config/project.js 中的配置
utils.filterHtmlFile(configWebpack.html, ['index'])
```

如，选择 `js/index` chunk 名的 `js` 文件 

```javascript
// configWebpack.entry 是来自 config/project.js 中的配置
utils.filterJsFile(configWebpack.entry, ["js/index"])
```