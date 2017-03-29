## 默认支持Less而非Sass
之前使用Sass进行合图，以及样式的编写，但由于在windows下安装`node-sass`实际太麻烦，因此使用了更轻量的Less进行替换。
若想使用Sass，可自行添加[sass-loader](https://github.com/jtangelder/sass-loader)和[node-sass](https://github.com/sass/node-sass)及进行相关配置。

由于在`less-loader`处设置了`root=path.resolve("src")`的`query`，因此若想引入在组件中引用src/css/中的样式文件，可以使用:
```css
@import "/css/common/common.less";
```

若想引入node_modules中的样式文件，可以使用：
```css
@import "~steamer-responsive/index.less";
```


## 支持多幅合图
目前构建已经支持多个合图。只需要在src/img/sprites/下面新建文件夹，然后放在需要合的图，就会自动在src/css/文件夹下生成sprites/文件夹，里面包含了对应的合图和less文件。

现在，你不用再统一将合图样式放在`src/page/xxx/container/xxx.less`中，你可以在需要的时候，在组件对应的less样式文件中引入便可，可参考`src/page/index`里面的做法。如下：
```css
@import "/src/css/sprites/sprite-list.less";
```