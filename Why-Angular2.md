### # 学习 Angular2，做下笔记~~

### # 学习网站，汇智网：http://www.hubwiz.com/class/567a414e660c92d638a68bf3

### Why Angular2
Angular1.x显然非常成功，那么，为什么要剧烈地转向Angular2？

性能的限制
AngularJS当初是提供给设计人员用来快速构建HTML表单的一个内部工具。随着时间的推移，各种特性 被加入进去以适应不同场景下的应用开发。然而由于最初的架构限制（比如绑定和模板机制），性能的 提升已经非常困难了。

快速变化的WEB

在语言方面，ECMAScript6的标准已经完成，这意味着浏览器将很快支持例如模块、类、lambda表达式、 generator等新的特性，而这些特性将显著地改变JavaScript的开发体验。

在开发模式方面，Web组件也将很快实现。然而现有的框架，包括Angular1.x对WEB组件的支持都不够好。

移动化

想想5年前......现在的计算模式已经发生了显著地变化，到处都是手机和平板。Angular1.x没有针对移动 应用特别优化，并且缺少一些关键的特性，比如：缓存预编译的视图、触控支持等。

简单易用

说实话，Angular1.x太复杂了，学习曲线太陡峭了，这让人望而生畏。Angular团队希望在Angular2中将复杂性 封装地更好一些，让暴露出来的概念和开发接口更简单。


<!doctype html>
<html>
<head>
	<meta charset="utf-8">
    <title>why angular2</title>
</head>
<body>
	<h1>Why Angular2?</h1>
</body>
</html>

ES6工具链
要让Angular2应用跑起来不是件轻松的事，因为它用了太多还不被当前主流浏览器支持 的技术。所以，我们需要一个工具链：

toolchain

Angular2是面向未来的科技，要求浏览器支持ES6+，我们现在要尝试的话，需要加一些 垫片来抹平当前浏览器与ES6的差异：

angular2 polyfills - 为ES5浏览器提供ES6特性支持，比如Promise等。
systemjs - 通用模块加载器，支持AMD、CommonJS、ES6等各种格式的JS模块加载
typescript - TypeScript转码器，将TypeScript代码转换为当前浏览器支持的ES5 代码。在本教程中，systemjs被配置为使用TypeScript转码器。
reactive extension - javascript版本的反应式编程/Reactive Programming实 现库，被打包为systemjs的包格式，以便systemjs动态加载。
angular2 - Angular2框架，被打包为systemjs的包格式，以便systemjs动态加载模块。
处于方便代码书写的考虑，我们将这些基本依赖打包到一个压缩文件中：

angular2.beta.stack.min.js
源代码及说明参见： http://github.com/hubwiz/angular2-beta-stack。
