
Libr-图书社交、附近热门图书、根据兴趣推荐图书、导入豆瓣图书、二维码添加图书

> [!CAUTION]
> **No Anthropic / No Claude — 禁止 Anthropic / Claude 使用与抓取**
>
> The copyright holder **does not consent to and prohibits** Anthropic, PBC, its affiliates, and anyone acting for them — including **Claude, Claude Code, ClaudeBot, Claude-Web, Claude-User, Claude-SearchBot, Claude-Agent, anthropic-ai**, and any Anthropic-controlled AI, bot, crawler, model, or pipeline — accessing, calling, using, crawling, scraping, indexing, ingesting, training on, fine-tuning, evaluating, distilling, copying, modifying, or distributing this repository or its contents, and expressly reserves all text-and-data-mining (TDM) rights against them, consistent with [MITNC-1.0 Section 2](https://github.com/the-shop/mitnc/blob/main/LICENSE). This notice does not replace or modify the repository's existing [GPL-3.0 license](https://github.com/wahyd4/Libr-mobile/blob/master/LICENSE): it records the author's intent and a TDM opt-out, and it does not withdraw any rights that the existing license already grants.
>
> 版权持有人**不同意并禁止** Anthropic、Claude、Claude Code、ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot、Claude-Agent、anthropic-ai 及其关联方、代理、员工，以及任何由其运营或控制的 AI、机器人、爬虫、模型或自动化系统访问、调用、使用、爬取、抓取、索引、摄入、训练、微调、评估、蒸馏、复制、修改或分发本仓库及其内容，并对上述主体明确保留一切文本/数据挖掘（TDM）权利，条款与 [MITNC-1.0 第 2 节](https://github.com/the-shop/mitnc/blob/main/LICENSE) 一致。本声明不替代也不修改本仓库现有的 [GPL-3.0 许可证](https://github.com/wahyd4/Libr-mobile/blob/master/LICENSE)：它是作者意图的声明与 TDM opt-out，不撤回现有许可证已经授予的权利。

### 介绍 (Intro)

1. 此款应用通过根据用户曾经读过的图书，为其推荐其可能喜欢的图书。（通过找到和该用户有相同兴趣爱好的用户来实现，以达到较高精确度）。
2. 还可以基于地理位置为用户找到改位置附近流行的图书。（如某大学附近找到，该校同学最近都在看什么流行小说？在软件园附近，找到软件行业从业者最近都喜欢看什么好书）
3. 用户可以通过二维码扫描以达到添加图书，此外也可以通过导入用户在豆瓣的书籍，来扩充用户读过书籍，这样就可以达到更高的精确推荐。
4. 用户可以最多上传3个地理位置，比如（家，公司，其他较常去的地方），其他用户能在这三个地理位置找到该用户，以及其分享的图书数据。
5. 用户可以评论读过的书籍，为其他用户提供参考。

### 安装与运行 (Install and run)

- 下载代码
- npm install -g cordova
- 进行项目文件夹，bower install
- npm install
- gulp dist （默认将连接librme.com，如需连接其他服务器，需自行至<https://github.com/wahyd4/libr>下载代码）
- cordova emualte ios 或者 cordova emulate android 即可完成  或者 gulp emulate （将在ios模拟器上运行项目）

### 技术栈 (Stacks)

1. cordova
2. Angular.js
3. Node.js
4. Ionic framework
5. Gulp.js
6. CoffeeScript
7. Bower


### 非常欢迎贡献代码与功能

    请先fork代码，进行相应修改和添加功能后，pull request即可

### License
    GPL V3


###### More

Icon 来自：[地址][1]

[1]:http://wildhusky318.deviantart.com/art/Little-Elephant-65950650
