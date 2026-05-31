# 2. Web 应用清单

`manifest` 文件是向 Web 浏览器，尤其是移动设备，告知如何展示你的应用的一种方式。它本质上是一个 JSON 文件，你可以在其中指定许多属性及其对应的值。

## 创建我们的清单

在第 1 章中，我们使用生成器创建了 `manifest` 文件。在本章中，我们将从头开始创建它，以深入了解其属性。

首先，我们在根目录下，与主入口文件（通常是 `index.html`）同级的位置创建一个名为 `manifest.json` 的文件，并添加

```
{}
```

现在我们的文件已经准备好了，但我们需要添加一些属性，以便 Web 浏览器和移动浏览器在安装我们的应用时知道使用哪些属性。

### `name`

`name` 为用户提供了显示时的站点名称。

```
"name": "VueNoteApp",
```

### `short_name`

`short_name` 为应用提供了一个简短的名称。此属性与 `name` 类似，但在空间不足以显示 PWA 全名时使用。

```
"short_name": "VueNoteApp",
```

### `theme_color`

`theme_color` 定义了应用的默认主题颜色。

```
"theme_color": "#36495d",
```

### `background_color`

`background_color` 定义了网站的预期背景颜色。

```
"background_color": "#36495d",
```

### `description`

`description` 提供了对固定网站功能的通用描述。

```
"description": "使用 VueJS 构建的第一个渐进式 Web 应用",
```

### `display`

`display` 定义了开发者偏好的网站显示模式。

```
"display": "standalone",
```

你还可以使用 `fullscreen`、`minimal-ui` 和 `browser`。更多信息，请访问[`https://developer.mozilla.org/en-US/docs/Web/Manifest#display`](https://developer.mozilla.org/en-US/docs/Web/Manifest%2523display)。使用 `standalone`，我们可以像展示带有图标的常规原生应用一样展示我们的应用。

### `orientation`

`orientation` 定义了网站顶级浏览上下文的默认方向。

```
"orientation": "portrait",
```

你可以在[`https://developer.mozilla.org/en-US/docs/Web/Manifest/orientation`](https://developer.mozilla.org/en-US/docs/Web/Manifest/orientation)找到更多方向值。使用 `portrait`，我们可以像在移动设备上通常看到的应用那样展示我们的应用。

### `scope`

`scope` 限制了可以查看的网页范围。如果在你的应用中，你导航到了作用域之外的应用，则会打开一个常规浏览器窗口。例如，如果我的应用在根目录下包含 `/app` 和 `/assets`，我设置了 `"scope": "/app"`，然后尝试调用 `/assets/logo.png`，这将在 Web 浏览器中打开一个新标签页，因为它超出了我应用的上下文范围。

```
"scope": "/app",
```

### `start_url`

`start_url` 指定了添加到主屏幕时的主入口点（通常是 `index.html`）。

```
"start_url": "/",
```

### `icons`

`icons` 指定了一个图像文件数组，这些文件可以根据上下文用作应用图标。

```
"icons": [
{
"src": "./icons/icon-72x72.png",
"sizes": "72x72",
"type": "image/png"
},
{
"src": "./icons/icon-96x96.png",
"sizes": "96x96",
"type": "image/png"
},
{
"src": "./icons/icon-128x128.png",
"sizes": "128x128",
"type": "image/png"
},
{
"src": "./icons/icon-144x144.png",
"sizes": "144x144",
"type": "image/png"
},
{
"src": "./icons/icon-152x152.png",
"sizes": "152x152",
"type": "image/png"
},
{
"src": "./icons/icon-192x192.png",
"sizes": "192x192",
"type": "image/png"
},
{
"src": "./icons/icon-384x384.png",
"sizes": "384x384",
"type": "image/png"
},
{
"src": "./icons/icon-512x512.png",
"sizes": "512x512",
"type": "image/png"
}
],
```

## 最终的清单文件

将所有部分组合在一起，我们得到了一个包含 VueNoteApp 属性和值的 `manifest.json` 文件。

```
{
"name": "VueNoteApp",
"short_name": "VueNoteApp",
"theme_color": "#36495d",
"background_color": "#36495d",
"display": "standalone",
"orientation": "portrait",
"scope": "/",
"start_url": "/",
"icons": [
{
"src": "./icons/icon-72x72.png",
"sizes": "72x72",
"type": "image/png"
},
{
"src": "./icons/icon-96x96.png",
"sizes": "96x96",
"type": "image/png"
},
{
"src": "./icons/icon-128x128.png",
"sizes": "128x128",
"type": "image/png"
},
{
"src": "./icons/icon-144x144.png",
"sizes": "144x144",
"type": "image/png"
},
{
"src": "./icons/icon-152x152.png",
"sizes": "152x152",
"type": "image/png"
},
{
"src": "./icons/icon-192x192.png",
"sizes": "192x192",
"type": "image/png"
},
{
"src": "./icons/icon-384x384.png",
"sizes": "384x384",
"type": "image/png"
},
{
"src": "./icons/icon-512x512.png",
"sizes": "512x512",
"type": "image/png"
}
]
}
```

## 在应用中链接清单文件

将清单添加到我们的应用很简单。我们只需在主入口文件（通常是 `index.html`）中链接它：

```
<link rel="manifest" href="/manifest.json">
```

你可以通过以下命令从[代码仓库](https://github.com/carlosrojaso/appress-book-pwa)访问相关代码

```
$git checkout v1.0.5
```

## 调试我们的 Web 应用清单

为了查看一切是否正常，我们需要打开 Chrome DevTools 并定位到 **Application**（应用）选项卡（图 2-1）。

![../images/483082_1_En_2_Chapter/483082_1_En_2_Fig1_HTML.jpg](img/483082_1_En_2_Fig1_HTML.jpg)

**图 2-1** Google Chrome DevTools 的 Application 选项卡

在其中，我们选择 **Manifest**（清单）（图 2-2）。

![../images/483082_1_En_2_Chapter/483082_1_En_2_Fig2_HTML.jpg](img/483082_1_En_2_Fig2_HTML.jpg)

**图 2-2** Google Chrome DevTools 清单属性视图。在此选项卡中，你可以看到 Web 浏览器是如何理解 Web 应用清单中的属性的

## 总结

Web 应用清单是一个 JSON 文件，它告诉 Web 浏览器，尤其是移动设备，如何展示你的应用。它规定了名称、图标、背景颜色等属性。

