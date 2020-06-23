## Welcome to the REDM wiki!
此仓库是导入于原始作者hgy413维护的dui界面库：https://gitee.com/hgy413/REDM  
  
### 将REDM导入Github仓库的目的：
* REDM是一个非常优秀的界面库，个人粗略地看了下代码，可能和soui非常早期的版本同根同源
* REDM设计器完善
* REDM事件派发灵活
* 希望能够招揽更多人来参与维护好东西
* Appveyor ci集成
* 对第三方库做更好的兼容和易于集成到现有系统
* 做持续性的维护
* 增加release tag发布迭代版本，便于在保持稳定的前提下做更多的维护

## roadmap
### v1.x
- [ ] appveyor ci集成
* 模态对话框父窗口隐藏问题

### v2.x
* 抽离pugixml库，保持可独立更新，采用builtin和external选项模式来依赖
* 统一布局xml元素命名风格，目前看来有些大写，有些小写，早期dm对pugixml库做了特殊修改忽略大小写
* 更换布局元素Static为label
* DPI实现
* D2D渲染