#webgl学习笔记1--如何绘制一个基本图形（csdn搬家）
##1.创建webgl上下文绘图环境
`var canvas =  document.getElementById('canvas');`
### 两个上下文均要判断(webgl和experimental-webgl)
`var gl = canvas.getContext('webgl') || canvas.getContext('experimental-webgl');`
##2.创建着色器（顶点着色器和片元着色器），用到OPGL ES着色语言
###（1）顶点着色器如下
`var VSHADER_TEXT = ''`

`+   'attribute vec3 aVertexPosition;\n'`

`+   'void main() {\n'`

`+   'gl_Position = vec4(aVertexPosition, 1.0);\n'`

`+   'gl_PointSize = 100.0;\n'`

`+   '}';`

vec3 表示变量aVertexPosition为一个3维的向量，而attribute功能表示变量的数据可以传输的顶点类型
注：着色器变量有三种，uniform, 顶点片元均可使用，渲染过程中保持不变；attribute,传递给顶点变量；varying,传递给片元的变量
（2）片元着色器如下
var FSHADER_TEXT = ''
+   'void main() {\n'
+   'gl_FragColor = vec4(1.0, 0.0, 0.0, 1.0);\n'
+   '}\n';
gl_FragColor 决定顶点见的颜色填充
##3.编译和链接着色器
（1）编译着色器
顶点着色器的类型(type)是gl.VERTEX_SHADER
片元着色器的类型(type)是gl.FRAGMENT_SHADER
根据不同类型的生成不同着色器

`var vartexShader = loadShader(gl.VERTEX_SHADER, VSHADER_TEXT)；`

`var fragmentShader = loadShader(gl.FRAGMENT_SHADER, 
FSHADER_TEXT)；`

`function loadShader(type, shaderText) {`

`	var shader = gl.createShader(type);`

`	gl.shaderSource(shader, shaderSource);`

`	gl.compileShader(shader)；`

`	return shader;`

`}`

###（2）创建程序对象并链接着色器
 `var shaderProgram = gl.createProgram();`
 
// 把编译后的着色器绑定到程序上
`gl.attachShader(shaderProgram, vertexShader);`
`gl.attachShader(shaderProgram, fragmentShader);`

// 链接，成功后，可以调用gl.useProgram(shaderProgram)方法
`gl.linkProgram(shaderProgram);`

 //用getAttribLocation得到attribute变量的索引，随机放到shaderProgram的一个属性上（并非原生属性，赋值即创建）
`shaderProgram.vertexPositionAttribute = gl.getAttribLocation(shaderProgram, 'aVertexPosition');`
##4.建立缓冲
    建立缓冲的目的是保存顶点和片元的数据，由于之前片元的数据已经写出，只有顶点声明了attribute vec3类型，这里只需要保存顶点信息即可
// 建立缓冲
vertexBuffer = gl.createbuffer();
// 绑定到当前gl对象的数组缓冲对象
gl.bindBuffer(gl.ARRAY_BUFFER, vertexBuffer);
// 三角形顶点数组, 也可以是多边形，后面drawArrays绘制时会决定从第几个点开始

`var triangle = [`

`0.5, 0.5, 0.0,`

`-0.5, 0.5, 0.0,`

`-0.5, -0.5, 0.0`

`]`

// 将顶点数据绑定到gl.ARRAY_BUFFER上
   `gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(triangle), gl.STATIC_DRAW);`
##5.绘制图形
`function draw() {`
`gl.viewport(0, 0, canvas.width, canvas.height);`

// 将颜色清空为事先用clearColor定义的颜色
`gl.clear(gl.COLOR_BUFFER_BIT);`
`gl.enableVertexAttribArray(shaderProgram.vertexPositionAttribute);`

// 下面步骤是将gl.ARRAY_BUFFER中的数据赋值给顶点属性
`vertexPositionAttribute`（即attribute变量的索引）
`gl.vertexAttribPointer(shaderProgram.vertexPositionAttribute, 3, gl.FLOAT, false, 0, 0);`

// 绘制独立的三角形，从第0个顶点到第三个顶点 TRIANGLE_STRIP是三角形带（共用重复的顶点），STRIANGLE_FAN是三角扇

`gl.drawArrays(gl.TRIANGLES, 0, 3);
}`
