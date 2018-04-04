## 简述我们使用的gitflow 模式
1. 接到新的需求 多人开发的时候 先从master分支上 分出一个以时间为命名的develop分支
2. 每个人fork一份develop分支到自己仓库 进行开发
3. 有线上bug时 fork 一份develop分支 刚好后 没问题 merge到 develop分支 发布
4. 每个人开发完成后 push到develop分支
5. 发布 develop分支
6. 有问题 回滚 发 master分支 
7. 没问题 merge到master分支