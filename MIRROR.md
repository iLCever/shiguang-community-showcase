> **备用图文版**　[封面与图示](./assets/) · [截图与动图](./screens/) · [下载含原图的公开仓库 ZIP](https://github.com/iLCever/shiguang-community-showcase/archive/refs/heads/main.zip)

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/assets/moonlight.png" width="100%" alt="食光社区 · Shiguang Community，月光下的社区、窗台上的晚餐和白猫">
</p>

<p align="center">
  <strong>面向社区居民的健康饮食管理系统</strong><br>
  记下今天吃了什么，看看这一周的变化，也为下一餐找点灵感。
</p>

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/assets/stack.svg" width="560" alt="Java 21 · Spring Boot 4 · React 19 · MySQL · ECharts">
</p>

<p align="center">
  <a href="#一餐怎么记">记一餐</a>　·　<a href="#一周怎么看">看周报</a>　·　<a href="#为什么推荐这道菜">推荐逻辑</a>　·　<a href="#社区活动">社区活动</a>　·　<a href="#系统架构">系统架构</a>　·　<a href="./README.md">返回主页</a>
</p>

## 一餐怎么记

晚餐从首页的推荐卡或饮食日记都能开始。选好菜品和份量，先看本餐的营养估算，再保存到日记。经常一起吃的几样食物，可以整餐存为常用餐。

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/dinner.png" width="100%" alt="晚餐记录动图，确认份量后保存到晚餐，页面提示已添加，日记顶部随即更新当天合计">
  <br><sub>晚餐记录演示　·　选择份量 → 保存到晚餐 → 查看全天合计</sub>
</p>

<details>
<summary>查看居民首页和完整饮食日记</summary>

<br>

| [居民首页](https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/home.png) | [饮食日记](https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/diary.png) |
| :---: | :---: |
| [![首页的热量圆环、营养进度和今日餐次](https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/home.png)](https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/home.png) | [![按早午晚餐和加餐查看份量与小计](https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/diary.png)](https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/diary.png) |

运动消耗会单独显示，方便回顾活动量。记录运动后，当天的饮食热量目标保持不变。

</details>

## 一周怎么看

**七天里漏记一天，日均摄入该除以几？** 下图只用有记录的六天计算。12 月 14 日没有记录，图中留空。12 月 17 日记录值为 0，图中保留这个零值。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/week-dark.png">
    <img src="https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/week-light.png" width="100%" alt="七日营养报告，12 月 14 日标为未记录，17 日显示 0。下方对比实际与推荐的三大营养素供能比例">
  </picture>
  <br><sub>营养趋势与供能比例　·　<a href="https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/week-light.png">浅色原图</a>　/　<a href="https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/week-dark.png">深色原图</a></sub>
</p>

食物成分也有同样的区别。如果一项营养素没有提供，页面会显示「—」或提示数据不完整，避免读者把已知部分的合计当作全部摄入。

## 为什么推荐这道菜

同一道菜，放在不同餐次、不同饮食目标下，排序可能不同。居民可以查看匹配分和推荐理由，展开查看份量依据与规则版本。

| 步骤 | 系统如何判断 |
| :--- | :--- |
| **筛选** | 先检查档案、菜品复核状态、适用条件和餐次。命中忌口，或无法确认忌口关系的菜品会被排除。 |
| **估算** | 按每种食材的克数和每百克营养值逐项换算，再汇总到每份菜品。 |
| **排序** | 综合营养需求、当餐热量预算、饮食目标和个人偏好。加入这道菜后若会超出当日限值，相应扣分。 |
| **回看** | 保存当时的输入、食材版本、计算结果和推荐依据。以后修订食物资料，旧日记和历史推荐仍保留原值。 |

<details>
<summary>为什么热量匹配的菜也可能排在后面？</summary>

假设两道菜都符合这顿饭的热量预算，其中一道更接近本餐需要的蛋白质、脂肪和碳水比例。其他条件相同时，这道菜会排在前面。如果它命中了居民的忌口，就不会进入评分。

**当前限制**　类别忌口按已复核的标签筛选。具体到单一食材时，系统还无法确认所有食材之间的关系。设置这类忌口后，系统会暂停给出菜品推荐并说明原因，饮食日记仍可正常使用。

</details>

## 社区活动

居民可以阅读资讯、收藏食谱，也可以报名本社区的活动。社区管理员在授权范围内发布内容，查看阅读、收藏和有效报名的汇总。

**最后一个名额留给谁？** 报名时，服务端在同一事务中锁定活动并复查剩余名额。两名居民同时报名的集成测试中，一人成功，另一人得到名额已满的提示。同一居民重复提交也只占一个名额。

<details>
<summary>查看社区管理端的统计预览</summary>

<br>

![按授权社区汇总资讯、食谱、活动与互动数量](https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/screens/community.png)

统计页展示社区级汇总，不包含个人饮食记录。图中是隔离测试环境中的功能预览。

</details>

## 系统架构

![浏览器中的三类角色通过 HTTP 访问 Spring Boot 服务，后端校验权限并通过 MyBatis-Plus 读写 MySQL，Flyway 管理迁移](https://cdn.jsdelivr.net/gh/iLCever/shiguang-community-showcase@5aa4d20bbc9641a0b9425332e2d4b860d3a602a9/assets/architecture.svg)

一个账号可以拥有多个角色。后端从登录凭证识别居民，分别检查资源归属和社区授权。系统管理员负责维护目录、规则与账号权限，管理权限不包含读取居民个人日记的权限。

---

<p align="center">
  <strong>食光社区</strong>　·　<a href="https://github.com/iLCever">@iLCever</a>　·　<a href="./assets/lucide-license.txt">界面图标许可</a><br>
  <sub>本地运行的毕业设计作品。此仓库仅展示界面与设计思路，源码和原始营养资料未公开。<br>图中均为测试样例，仅用于说明产品功能。</sub>
</p>
