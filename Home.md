# webgl学习笔记1--(threejs)如何绘制一个基本图形
## 1.创建webgl上下文绘图环境
`var canvas =  document.getElementById('canvas');`

 两个上下文均要判断(webgl和experimental-webgl)

`var gl = canvas.getContext('webgl') || canvas.getContext('experimental-webgl');`