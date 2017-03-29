## 样式
### 样式支持
* css
* less
* stylus

之前使用Sass进行合图，以及样式的编写，但由于在windows下安装`node-sass`实际太麻烦，因此使用了更轻量的Less进行替换。
若想使用Sass，可自行添加[sass-loader](https://github.com/jtangelder/sass-loader)和[node-sass](https://github.com/sass/node-sass)及进行相关配置。

### 样式引用
在样式 loader 处 添加了以下配置，因此可以更方便地引入样式文件。
```javascript
options: {
    paths: [
       config.webpack.path.src,
       "node_modules"
    ]
}
```

例如，若想引入在组件中引用src/css/中的样式文件，可以使用:
```css
@import "/css/common/common.less";
```

若想引入node_modules中的样式文件，可以使用：
```css
@import "~steamer-responsive/index.less";
```

## 合图
### 合图放置
目前构建已经支持多个合图。只需要在 `src/img/sprites/` 下面新建文件夹，然后放在需要合的图，就会自动在 `src/css/` 文件夹下生成 `src/css/sprites/`文件夹，里面包含了对应的合图和样式文件。

### 相关配置
在 `project.js` 中，有两个合图相关配置:

* `spriteMode` 表示使用哪种模式，`normal` 表示只生成1倍图，`retinaonly` 表示只生成2倍图，`retina` 表示同时生成1倍和2倍图。在`retina` 模式下，放的图片必须包括1倍图和2倍图，而2倍图需要以 `@2x` 结尾，如 `gmail@2x.png`。

* `spriteStyle` 表示使用哪种样式，可选 `less` 或才 `stylus`

### 使用
使用的时候，在组件对应的less样式文件中引入便可，这是因为使用了 `postcss-import`插件，能避免最终生成的代码重复引用相同的样式。可参考`src/page/index`里面的做法。如下：
```css
@import "css/sprites/btn.less"; 
```

具体语法如下,更详情可以参考生成到 `css/sprites` 里的合图样式：
`less`: 
```css
// 1倍图
.icon1 {
   .sprite(@gmail);
}
// 2倍图
.icon2 {
    .retina-sprite(@gmail-group);
}
```

`stylus`:
```css
// 1倍图
.icon1 {
    sprite($apple)
}
// 2倍图
.icon2 {
    retinaSprite($apple_group)
}
```

