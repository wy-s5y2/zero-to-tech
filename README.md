# 全栈开发学习

## 1 

校验语法

```cmd
sudo nginx -t
```

让配置生效

```cmd
sudo systemctl reload nginx
```



## 2 前端构建

### 2.1 安装node和npm

检查是否安装完成

```cmd
node -v
npm -v
```

npm类似pip3、apt等安装工具



### 2.2 npm初始化

在项目文件夹下初始化

```cmd
npm init -y
```

生成package.json文件

![image-20261229180141658](README.assets/image-20261229180141658.png)

### 2.3 安装vite

```cmd
npm install -D vite
```

![image-20261229180250320](README.assets/image-20261229180250320.png)

### 2.4 使用vite对项目进行构建

使用vite查看模块化的项目

```cmd
.\node_modules\.bin\vite
```

使用vite对项目进行构建，需要在主文件夹下输入

```cmd
.\node_modules\.bin\vite build
```

![image-20261230141308093](README.assets/image-20261230141308093.png)

可以对构建后的项目进行预览

```cmd
.\node_modules\.bin\vite preview
```

### 2.5 使用npm给vite登记别名

在package.json里添加scripts

```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "preview": "vite preview"
}
```

![image-20261230142253049](README.assets/image-20261230142253049.png)

下面的命令就等价了，同时还可以给其他的命令登记别名

```cmd
npm run dev       # = ./node_modules/.bin/vite
npm run build     # = ./node_modules/.bin/vite build
npm run preview   # = ./node_modules/.bin/vite preview
```

### 2.6 添加git忽略项

可以重新生成的文件要添加到gitignore里，比如node_modules和dist

修改.gitignore内容

```
local_file.txt
dist
node_modules
```

### 2.7 安装animejs

```cmd
npm install animejs
```

查看package.json中添加了一项

![image-20261230144238275](README.assets/image-20261230144238275.png)

其中

```json
{
  "devDependencies": {    // ← 工具：只在"开发 / 构建时"帮忙的
    "vite": "^7.0.0"
  }
  "dependencies": {       // ← 库：网站"运行时"真正要用的
    "animejs": "^4.4.1"
  },
}
```

把js里从CDN网址里的格式改为animejs库

```js
import { animate, stagger } from "animejs";
```

## 3 React框架

### 3.1 概念

功能

![image-20261230145803780](README.assets/image-20261230145803780.png)

本质就是几个npm包

### 3.2 安装

安装react和react-dom

```
npm install react react-dom
```

![image-20261230150241874](README.assets/image-20261230150241874.png)

安装翻译插件

![image-20261230150330668](README.assets/image-20261230150330668.png)

```
npm install -D @vitejs/plugin-react
```

![image-20261230150427264](README.assets/image-20261230150427264.png)

把插件在项目中安上

创建vite.config.js文件，内容如下

```js
import { defineConfig } from "vite";

import react from "@vitejs/plugin-react";

export default defineConfig({

 plugins: [react()],

});
```

### 3.3 新建React项目 

```
npm create vite
```

## 4 数据驱动界面
