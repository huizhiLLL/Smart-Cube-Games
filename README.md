<div align="center">
  <img src=".github/assets/logo.png" alt="Smart Cube Games logo" width="128" height="128" />

  <h1>Smart Cube Games</h1>

  <p>
    一个基于 Web Bluetooth 的 GAN 智能魔方网页交互项目
  </p>

  <p>
    <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
    <img alt="Web Bluetooth" src="https://img.shields.io/badge/Web%20Bluetooth-GAN%20Cube-0082FC?style=for-the-badge&logo=bluetooth&logoColor=white" />
  </p>
</div>

## 功能

- 自动扫描选择连接 GAN 智能魔方
- 魔方转动控制网页游戏
- 支持 2048、俄罗斯方块

## 使用

1. 确保你的浏览器支持并启用 Web Bluetooth API（推荐使用 Chrome/Edge 浏览器）
2. 连接 GAN 智能魔方
3. 转动魔方即可开始

> **注意**：
> 1. 浏览器中启用 Web Bluetooth API 的方法：
>   - Chrome: `chrome://flags/#enable-experimental-web-platform-features`
>   - Edge: `edge://flags/#enable-experimental-web-platform-features`
> 2. 移动端可能需要预先获取智能魔方的MAC地址进行连接
> 
> 方法如下：
> - Chrome: `chrome://bluetooth-internals/#devices`
> - Edge: `edge://bluetooth-internals/#devices`

## 已知问题
- 当**从俄罗斯方块切回2048**时，会出现**交互无反应**的情况，需要**刷新网页重新连接魔方**

## 致谢

- [gan-web-bluetooth](https://github.com/afedotov/gan-web-bluetooth)：GAN 智能魔方蓝牙通信库
- [gan-cube-sample](https://github.com/afedotov/gan-cube-sample)：GAN 智能魔方蓝牙通信示例
- [2048](https://github.com/gabrielecirulli/2048)：2048 
- [vue-tetris](https://github.com/Binaryify/vue-tetris)：俄罗斯方块

