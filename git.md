([@JaiminPan](http://weibo.com/JaiminPan)版权所有，转载请保留出处)

## Overview
  Git点点滴滴 

## Tools
貌似SmartGit最美观最好用，但License始终是个问题，只有非商业软件才能免费用。
SourceTree最大问题是不能按目录来查看文件和Log。

## solve big repo with pool network
```
// clone shallow repo
git clone git@github.com/sample --depth=1

// complete the full repo
git pull --unshallow
```

## Delete files forever
我一直在找如何在Git中永久删除某些文件（包括它们的历史记录）的办法，这个问题也是花费我时间最多的一个Git问题，所幸最后终于在GitHub的帮助页面“[Removing sensitive data](https://help.github.com/articles/remove-sensitive-data)中找到了答案。尽管我并不完全明白工作原理，但好歹这个办法管用了

## 其他
* [关于git-rebase](http://blog.yorkxin.org/posts/2011/07/29/git-rebase/)
* [git项目合作提交流程](http://iissnan.com/progit/html/zh/ch5_0.html)
* [分支策略 英文](http://nvie.com/posts/a-successful-git-branching-model/)  [中文](http://www.oschina.net/translate/a-successful-git-branching-model) [参考1](http://www.ruanyifeng.com/blog/2012/07/git.html)