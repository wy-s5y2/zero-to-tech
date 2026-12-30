# 全栈开发学习

## 1 

校验语法

```
sudo nginx -t
```

让配置生效

```
sudo systemctl reload nginx
```



## 2 前端构建

### 2.1 安装node和npm

检查是否安装完成

```
node -v
npm -v
```

npm类似pip3、apt等安装工具



### 2.2 npm初始化

在项目文件夹下初始化

```
npm init -y
```

生成package.json文件

![image-20261229180141658](README.assets/image-20261229180141658.png)

### 2.3 安装vite

```
npm install -D vite
```

![image-20261229180250320](README.assets/image-20261229180250320.png)

### 2.4 使用vite对项目进行构建

使用vite查看模块化的项目

```
.\node_modules\.bin\vite
```

使用vite对项目进行构建，需要在主文件夹下输入

```
.\node_modules\.bin\vite build
```

![image-20261230141308093](README.assets/image-20261230141308093.png)

可以对构建后的项目进行预览

```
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

```
npm run dev       # = ./node_modules/.bin/vite
npm run build     # = ./node_modules/.bin/vite build
npm run preview   # = ./node_modules/.bin/vite preview
```

### 2.6 添加git忽略项

可以重新生成的文件要添加到gitignore里，比如node_modules和dist
