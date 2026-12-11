## todo-2026

- [33 Concepts Every JavaScript Developer Should Know](https://github.com/leonardomso/33-js-concepts)
  
## 在vscode上直接运行typescript

1. 全局上安装ts-node包 `npm install ts-node -g`, 或`npm install -D tslib @types/node`
	- [ts-node官网](https://www.npmjs.com/package/ts-node#installation) 
3. 在vscode上安装Code Runner插件
4. 点击右上角的运行按钮即可在输出面板看到运行结果

### useful resources

- https://github.com/DefinitelyTyped/DefinitelyTyped

```
├── 📂Javascript+JQuery+Typescript
│     ├── 📂Javascript                         --javascript学习过程中的小tip
│     │     ├──📂Advanced-JavaScript-Study
│     │     │     ├── 📂JavaScript Simplified - Advanced/
│     │     │     │     ├── 📄Minesweeper Project/
│     │     │     │     ├── 📄MathSolver Project/
│     │     │     │     └── 📄JavaScript Simplified.md
│     │     │     ├──📂sample/
│     │     │     │      ├── 📄01构造函数和实例对象的关系.html
│     │     │     │      ├── 📄02面向过程和面向对象编程思想不同.html
│     │     │     │      ├── 📄03原型.html	Update 03原型.html
│     │     │     │      ├── 📄04随机小方块.html
│     │     │     │      ├── 📄05贪吃蛇.html
│     │     │     │      ├── 📄05贪吃蛇.md
│     │     │     │      └── 📄common.js
│     │     │     ├── 📄01-JavaScript基础复习.md
│     │     │     └── 📄02-JavaScript面向对象编程.md
│     │     ├── 📂FileSaveJS
│     │     │      └── 📄fileSaveJs- Saving generated files on the client-side.md
│     │     ├── 📂GoogleMapAPI
│     │     │     ├── 📄谷歌地图地理编码.md
│     │     │     └──
│     │     ├── 📂JavaScript专题        --常见的技巧                
│     │     │     ├── 📄JavaScript专题之Call,apply,bind详解.md
│     │     │     ├── 📄JavaScript专题之Clone Objects in JavaScript.md
│     │     │     ├── 📄JavaScript专题之Lazy Loading Images and Video.md
│     │     │     ├── 📄JavaScript专题之lazy-loading.md
│     │     │     ├── 📄JavaScript专题之scroll操作.md
│     │     │     ├── 📄JavaScript专题之判断浏览器种类及版本+http协议.md
│     │     │     ├── 📄JavaScript专题之前端复制功能总结-sample.html
│     │     │     ├── 📄JavaScript专题之前端复制功能总结.md
│     │     │     ├── 📄JavaScript专题之如何判断两个对象相等.md
│     │     │     ├── 📄JavaScript专题之字符串的操作.md
│     │     │     ├── 📄JavaScript专题之排序1-sort解析.md
│     │     │     ├── 📄JavaScript专题之排序2-排序算法详解.md
│     │     │     ├── 📄JavaScript专题之数据类型判断.md
│     │     │     ├── 📄JavaScript专题之数据类型转换.md
│     │     │     ├── 📄JavaScript专题之文件上传下载.md
│     │     │     └── 📄JavaScript专题之遍历操作.md
│     │     ├── 📂JavaScript数组专题
│     │     │     ├── 📄JavaScript专题之es6数组处理.md
│     │     │     ├── 📄JavaScript专题之数组中删除某一项或几项.md
│     │     │     ├── 📄JavaScript专题之判断数组中是否包含指定元素.md
│     │     │     ├── 📄JavaScript专题之去掉数组中的重复项.md
│     │     │     ├── 📄JavaScript专题之复制数组.md
│     │     │     ├── 📄JavaScript专题之数组中插入元素的几个方法-性能比较.md
│     │     │     └── 📄JavaScript专题之数组合并方法和对象合并方法.md
│     │     ├── 📂javascript+css
│     │     │     └── 📄javascript关于页面坐标api.md
│     │     ├── 📂javascriptDesignPattern
│     │     │     └── 📄jsDesignPattern1.md
│     │     ├── 📂TableToExcel                  #将table tag转换为excel输出
│     │     │     ├── 📄Javascript操作excel.md
│     │     │     ├── 📄TableToCsv-jquery.html    #jquery
│     │     │     └── 📄tableToExcel.html         #javascript
│     │     ├── 📂javascript+PDF                 #javascript的PDF相关
│     │     │     ├──📄Javascript将html转成pdf并下载分页.md
│     │     │     └──
│     │     ├── 📂sort                  --算法图示
│     │     │     ├── 📄冒泡排序.giF
│     │     │     ├── 📄基数排序.gif
│     │     │     ├── 📄堆排序.gif
│     │     │     ├── 📄希尔排序.jpg
│     │     │     ├── 📄归并排序.gif
│     │     │     ├── 📄快速排序.gi
│     │     │     ├── 📄插入排序.gif
│     │     │     ├── 📄桶排序.gif
│     │     │     ├── 📄计数排序.gif
│     │     │     └── 📄选择排序.gif 
│     │     ├── 📄JavaScript中对象的深拷贝.md
│     │     ├── 📄Javascript中bind()方法的使用与实现.md
│     │     ├── 📄Javascript中forEach, reduce详解.md
│     │     ├── 📄Javascript中的setTimeout和setInterval的一些注意事项.md
│     │     ├── 📄XHR2-XMLHttpRequest Level 2.md               #新XHR2学习
│     │     ├── 📄avoid-loop-by-using-userdefined.md      #自定义的reduce, filter, find功能，可以避免写很多的loop
│     │     ├── 📄copy+cut+paste_event.md 
│     │     ├── 📄javascript实现英文首字母大写
│     │     ├── 📄javascript操作JSON常用方法
│     │     ├── 📄经典代码.md
│     │     ├── 📄深入理解javascript原型和闭包.md
│     │     ├── 📄js标准对象之Date.md
│     │     └──
│     │
│     ├──📂JQuery
│     │   ├── 📄Jquery判断checked 是否选中.md
│     │   ├── 📄jquery利用attr、prop方法判断input是否checked的区别+jQuery设置和获取select、checkbox、radio的选中值.md
│     │   ├── 📄jQuery中的text()、html()和val()以及innerText、innerHTML和value.md
│     │   ├── 📄jquery判断一个元素下面是否有内容或者有某个标签.md
│     │   └── 📄jquery选择器总结.md
│     │
│     ├── 📂tips                  --常见的技巧
│     │     ├── 📄19 个JavaScript常用的简写技术.md
│     │     ├── 📄Check if a string contains another string as a substring in JavaScript.md
│     │     ├── 📄functional-programing-with-js-cheatsheet---progress-whitepaper.pdf
│     │     ├── 📄javascript常用技巧.md
│     │     ├──  📄javascript知识点积累汇总.md
│     │     ├── 📄js和jq中常用追加元素方法+append()和appendChild区别.md
│     │     ├── 📄textarea输入框限制字数.md
│     │     ├── 📄tips-typescript.md
│     │     ├── 📄使用Spread运算符的八种方法总结.md
│     │     └── 📄利用ES6新特性对数组实现的一些hack方法.md
│     │
│     └── 📂typescript/
│          ├── 📂samples-ts实战/
│          │      ├── 📄chatGPT数据的流式获取.md
│          │      └── 📄optional.md
│          ├── 📄ES6基础语法之1--Map和Set对象.md
│          ├── 📄TypeScript学习笔记---1数据类型和函数.md
│          ├── 📄TypeScript学习笔记---2泛型Generics.md
│          ├── 📄TypeScript学习笔记---3.1日常开发中使用频率较高的泛型工具.md
│          ├── 📄TypeScript学习笔记---3内置高阶泛型工具类型Utility Type.md
│          ├── 📄TypeScript学习笔记---tsconfig.json配置文件.md
│          ├── 📄TypeScript学习笔记---4联合类型和交叉类型.md
│          ├── 📄六个typescript高级技巧.md
│          └── 
```

> BLOG

- [冴羽的博客](https://github.com/mqyqingfeng/Blog)
