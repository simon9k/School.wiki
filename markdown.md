markdown的简要编写风格，可以生成考试试卷，并可以进行软件自动改卷。

1. 03-14, 
    1. 马克飞象采用的是stackedit, 研究利用stackedit，以此为基础开展；
    1. CatQuiz与一般MD文档编写有不同需求：不是长篇大作；可拼接；Mobile化；
1. 03-15,
    1. 浏览一下国内几个的开发经验文章；



## 特征 ##
1. 类似马克飞象
1. 可插入答案
1. 可进入“答题”模式
1. 可自动批改

## Diversity ##
* 多种Markdown演化出来
* 有多种语言实现markdown
* 有多种架构（客户端版/服务器版）

## todo ##
1. 选择适合的基础版本
    1. 语言是否掌握
    1. 是否易于扩展（插入“答案”/支持数学公式）
    1. 版权

1. 尝试开发/设计


## 起步：如何编写markdown编辑器？ ##

下面一些初级实现，可以引导入门

1. [国内示例一](http://1ke.co/course/717)
上述示例采取的是[markdown-js](https://github.com/evilstreak/markdown-js),该项目中有示例。
- [ ] 试用编写（asp.net mvc，.js加载有问题）
- [x] 如何进行再开发，markdown-js中有相关设计实现，如下文字：

> Being easily extensible to add new dialects without having to rewrite the entire parsing mechanics

1. [一个 Markdown 编辑器的实现](http://egrcc.github.io/2015/04/12/mango-tutorial/)
1. [ROCK! MARKDOWN 编辑器开发简记](http://leonshi.com/2013/08/23/rock-markdown-editor-develop-notes/)
1. 

## 参考 ##
1. [Mango](https://github.com/egrcc/Mango)
1. [映像笔记的---马克飞象](https://maxiang.io/)
1. 有道云笔记
1. 为知笔记
1. evernote国际网站：
- [ ] 这些大网站是否将相关功能共享出来，或者可以“借用”，即提供相关功能给第三方使用？
1. [showdownjs](https://github.com/showdownjs/showdown)
1. [stackedit](https://stackedit.io/)

[Build an Amazing Markdown Editor Using Visual Studio Code and Pandoc](http://thisdavej.com/build-an-amazing-markdown-editor-using-visual-studio-code-and-pandoc/)

## stack overflow 上有相关资源及讨论 ##
[Stack Overflow Has Open Sourced Markdown/C#](https://www.infoq.com/news/2009/12/Markdown-Sharp)

[How would you go about parsing Markdown? ](http://stackoverflow.com/questions/605434/how-would-you-go-about-parsing-markdown?rq=1
)

## 一个markdown各种实现的对比网站##
[BabelMark](https://babelmark.github.io)

[markdig Markdig is a fast, powerful, CommonMark compliant, extensible Markdown processor for .NET.](https://github.com/lunet-io/markdig)


## Top 20 NuGet packages for Markdown](http://nugetmusthaves.com/Tag/Markdown) ##

[Alternatives to Marxico for all platforms with any license
PLAT](http://alternativeto.net/software/marxico/)

## Online Markdown editor ##
[Dillinger](http://dillinger.io/)


## Credits
**Marxico** was first built upon [Dillinger][5], and the newest version is almost based on the awesome [StackEdit][6]. Acknowledgments to them and other incredible open source projects!

## stackedit
  [^stackedit]: [StackEdit](https://stackedit.io/) is a full-featured, open-source Markdown editor based on PageDown, the Markdown library used by Stack Overflow and the other Stack Exchange sites.

##Dillinger
What’s the deal with Dillinger?
Dillinger is an online cloud-enabled, HTML5, buzzword-filled Markdown editor.

Dillinger was first designed and developed by @joemccann because he needed a decent Markdown editor. 2014, it got redesigned and coded by @mrtnbroder.

Dillinger is a 100% open source project so fork the code and contribute!
