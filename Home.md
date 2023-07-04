&emsp;&emsp;欢迎来到网站帮助文档。  
&emsp;&emsp;在正式开始管理网站之前，默认网站运维人员已最低程度地掌握以下内容：  
* 常用的Linux shell指令(这会比在windows下轻松和易于排障)  
* [Git使用方法](https://git-scm.com/book/zh/)  
* [MarkDown书写规范](https://www.markdownguide.org/basic-syntax)  

&emsp;&emsp;这篇Wiki的内容是为初次接触建站的非专业在校生准备。经验者建议直接参考网站使用的各开源项目的一手文档。  

## 关于本站
&emsp;&emsp;网站采用静态博客框架[hexo](https://hexo.io/zh-cn/)搭建，代码存放在公共仓库并以gitpage的形式向访问者呈现。该方案运维成本低廉适合学生组织。  
&emsp;&emsp;网站的代码仓库有两条分支(branch)，分别是主分支(以下称为gh-page)和开发者分支(dev)，主分支的内容即是访问者所看到的具体网页，代码和使用浏览器开发者工具看到的内容是相同的。而开发者分支用于存放网站的完整框架和资源文件，也是运维人员与编辑们的工作对象。 

## 内容发布  
&emsp;&emsp;hexo特性使然允许部署的开发环境是**唯一**的。这意味着无法进行异地、跨设备的编辑。为解决源文件保存在单一设备上的安全性和可靠性低的问题网站被设计成在开发环境上传内容到云端后统一发布。该系统由[持续集成](https://en.wikipedia.org/wiki/Continuous_integration)的action实现：当开发环境有新改动被push到dev分支时自动执行CI脚本，生成最新的静态网页发布到master分支上。这一过程只要求运维人员在最新的开发环境上编辑网站后将改动上传而无需手动发布网页。这样就保证了在转移工作时，从任何新设备拉取的开发环境都是最新的。  

## 维护  
&emsp;&emsp;网站的项目代码是公开并且可以任意取用的，但并不代表任何人都可以修改网站。它只依赖少量[组织成员](https://github.com/orgs/Vector-Digi/people)进行内容更新和代码维护。  
&emsp;&emsp;您可以在后续章节了解如何参与此项工作。  