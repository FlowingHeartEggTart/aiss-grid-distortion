# AISS Grid Distortion

一个基于 `Three.js` 和 `Shader` 实现的交互式图片扭曲效果示例。页面会根据鼠标移动速度，实时对图片进行网格形变，形成顺滑的流体感视觉反馈。

## 项目预览

- 鼠标移动时，图片会产生动态扭曲效果
- 扭曲强度会随鼠标速度变化
- 鼠标移开后，画面会逐渐恢复
- 适合作为官网 Banner、作品集头图、活动页视觉组件

## 技术栈

- HTML5
- CSS3
- JavaScript ES Module
- [Three.js](https://threejs.org/)
- GLSL Shader

## 项目结构

```text
.
├── index.html
├── footer.png
├── footer1.png
└── README.md
```

## 运行方式

这是一个纯前端静态项目，不需要打包，但不能直接通过 `file://` 方式双击打开。

### 为什么不能直接打开

项目里使用了图片纹理加载和 ES Module / CDN 资源。多数浏览器在 `file://` 协议下会触发安全限制，常见表现包括：

- 图片纹理加载被浏览器按 CORS 拦截
- `file://` 页面被视为独立安全源，模块和资源访问受限
- 控制台出现 `Access to image ... has been blocked by CORS policy` 等报错

所以需要通过本地静态服务启动。

### 使用本地静态服务

推荐任选一种方式：

#### 方式 1：`npx serve`

```bash
npx serve .
```

#### 方式 2：Python

```bash
python -m http.server 5500
```

#### 方式 3：VS Code

使用 `Live Server` 插件直接启动当前目录。

启动后在浏览器访问类似地址：

```bash
http://127.0.0.1:5500
```

## 核心实现

项目通过 `Three.js` 创建场景、正交相机和 WebGL 渲染器，并使用 `DataTexture` 维护一张网格位移纹理。

在每一帧中：

1. 根据 `relaxation` 衰减历史位移
2. 根据鼠标当前位置和移动速度，更新附近网格点的偏移量
3. 在片元着色器中使用位移纹理扰动原始图片 UV
4. 输出实时扭曲后的图像

## 可调参数

在 `index.html` 中可以直接调整以下参数：

```js
const GRID = 15;
const MOUSE_RADIUS = 0.25;
const STRENGTH = 0.15;
const RELAXATION = 0.9;
const IMAGE_SRC = 'footer.png';
```

- `GRID`：网格密度，越大越细腻
- `MOUSE_RADIUS`：鼠标影响范围
- `STRENGTH`：扭曲强度
- `RELAXATION`：回弹速度，越接近 `1` 恢复越慢
- `IMAGE_SRC`：展示图片资源

## 适用场景

- 创意视觉展示页
- 品牌官网首屏动效
- 数字艺术 / 交互实验
- 作品集项目展示

## 说明

项目中的 `Three.js` 通过 CDN 引入：

```html
https://unpkg.com/three@0.176.0/build/three.module.js
```

如果后续要部署到 GitHub Pages，可以直接作为静态页面发布。
