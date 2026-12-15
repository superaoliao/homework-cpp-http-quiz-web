# 答题网站改造实战复盘

- **项目仓库地址**：https://github.com/superaoliao/homework-cpp-http-quiz-web
- **完成分支**：answer-sheet
- **作者姓名 / 学号**：肖奥林/20264089

### 1. 我做了什么？
- **改动目标**：
  1. 给答题页加了答题卡，能直接跳题、已答的题号变绿
  2. 键盘快捷键：`←` / `→` 切题，`1`~`4` 直接选 A~D
  3. 把 5 个答案和当前题号存进 `localStorage`，重进页面还原
  4. 结果页增加一键复制成绩按钮

- **修改前后效果对比**：

#### 	前：![](https://gitee.com/superaoliao/frist/raw/master/image/cpp-http-quiz-questionb.png)

![](https://gitee.com/superaoliao/frist/raw/master/image/cpp-http-quiz-endb.png)

#### 	后：

![](https://gitee.com/superaoliao/frist/raw/master/image/cpp-http-quiz-questiona.png)

![](https://gitee.com/superaoliao/frist/raw/master/image/cpp-http-quiz-enda.png)

### 2. AI 做了什么？我做了什么？

- **我给 AI 的关键提示词**：
  1. “计划分步执行，在每一步执行之前将删除，更换，添加的内容先告诉我，并且分别告诉我为什么要这样，和他们有什么作用”

- **AI 改了哪些文件**：public\quiz.html；public\js\quiz.js；public\css\style.css
- **我踩的坑 / 驳回的建议**：AI要加“放弃当前进度，重新抽一组”的按钮，被我驳回

### 3. 我怎么验证它是对的？
- **用到的命令**：build.bat /run.bat 
- **测试步骤**：

  - 正常答题流程；
  - 乱点题号与首尾按钮；
  - 多次使用快捷键；
  - 交卷后重来一组；
  - 随便输入一些后刷新网页看之前输入的记录是否还在；
  - 提交后查看是否可以复制结果；

- **我能讲清的关键代码**：public\quiz.html的89-92行建立了一个空的容器

  | 内容                                                         | 为什么要这样                                                 | 作用                                                       |
  | ------------------------------------------------------------ | ------------------------------------------------------------ | ---------------------------------------------------------- |
  | `<nav class="answer-sheet" ...>`                             | 这排按钮承担“跳到某道题”的功能，用 `nav` 这种标签可以表示它是一个导航区域 | 方便以后统一控制样式，也方便屏幕阅读器识别这是一组题目导航 |
  | `id="answerSheet"`                                           | 后面可能要用它控制整个答题卡，例如在新一轮开始时清空         | 给这一整块区域起一个唯一名字                               |
  | `aria-label="答题卡"`                                        | 读屏软件看不到“蓝底白字”等视觉效果，需要文字说明这个导航区的用途 | 屏幕阅读器会读出“答题卡，导航”之类的内容                   |
  | `<span class="answer-sheet-label">答题卡</span>`             | 用户第一次看到一排数字时，需要知道它是答题卡                 | 直接在页面上显示“答题卡”三个字                             |
  | 其中的 `aria-hidden="true"`                                  | `nav` 上已经标了“答题卡”，如果这里再读一遍，读屏软件会重复读 | 避免重复播报                                               |
  | `<div class="answer-sheet-buttons" id="answerSheetButtons">` | 按钮会由下一步的 JavaScript 动态生成；如果按钮直接放进 `nav`，JS 清空按钮时可能把“答题卡”文字也一起删掉 | 给 JS 留一个专门用来替换按钮的位置                         |
  | `id="answerSheetButtons"`                                    | 下一步 JS 要找到这个位置，把 5 个题号按钮放进去              | 作为 JS 生成按钮时的放置位置                               |

### 4. 收获
- **这次最难的一个点**：JS和CSS还没学只能勉强理解思路是否与我的相符，但大部分代码的作用得要一个一个问（并且了解也不完全）
- **重做一次我会怎么改**：我看到做题量是动态的，可以尝试增加题库和调整做题量
- 还有这次用的是VSC的快捷提交git和推送github，感觉对团队协作编码和git的使用有深刻的认识；

