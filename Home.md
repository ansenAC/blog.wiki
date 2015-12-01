# webgl学习笔记1--(threejs)如何绘制一个基本图形
### ## 1.创建webgl上下文绘图环境
`var canvas =  document.getElementById('canvas');`

 两个上下文均要判断(webgl和experimental-webgl)

`var gl = canvas.getContext('webgl') || canvas.getContext('experimental-webgl');`

### ## 2.创建着色器（顶点着色器和片元着色器），用到OPGL ES着色语言

1）顶点着色器如下
`var VSHADER_TEXT = ''`

`+   'attribute vec3 aVertexPosition;\n'`

`+   'void main() {\n'`

`+   'gl_Position = vec4(aVertexPosition, 1.0);\n'`

`+   'gl_PointSize = 100.0;\n'`

`+   '}';`