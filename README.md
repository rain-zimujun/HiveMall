# HiveMall 蜂巢商城

HiveMall 是一套带文字和语音客服的网上商城。顾客可以在电脑或手机上选购商品，下单后直接问「发货了吗」。通话中说「等我一下」，客服会暂停播报，等顾客回来接着聊。

[快速启动](#快速启动) · [智能客服](#智能客服) · [语音通话](#语音客服) · [架构](#系统架构) · [仓库](#子项目)

## 商城预览

![HiveMall 桌面首页，展示商品搜索、分类入口、推荐商品和右下角的智能客服](https://raw.githubusercontent.com/rain-zimujun/hivemall-web/f64619f072217563636b54ad3f394bf2e9d5b179/docs/screenshots/storefront.jpg)

手机端可以只结算部分商品。下图中，顾客把相机加入购物车，结算时只勾选相机，把台灯留到下次购买。模拟支付后，订单详情显示「已支付」。

<p align="center">
  <a href="https://github.com/rain-zimujun/hivemall-web/blob/f64619f072217563636b54ad3f394bf2e9d5b179/docs/screenshots/product.jpg"><img src="https://raw.githubusercontent.com/rain-zimujun/hivemall-web/f64619f072217563636b54ad3f394bf2e9d5b179/docs/screenshots/product.jpg" width="32%" alt="相机详情页，可选择数量、加入购物车或立即购买"></a>
  <a href="https://github.com/rain-zimujun/hivemall-web/blob/f64619f072217563636b54ad3f394bf2e9d5b179/docs/screenshots/cart.jpg"><img src="https://raw.githubusercontent.com/rain-zimujun/hivemall-web/f64619f072217563636b54ad3f394bf2e9d5b179/docs/screenshots/cart.jpg" width="32%" alt="购物车只勾选相机，台灯未计入结算金额"></a>
  <a href="https://github.com/rain-zimujun/hivemall-web/blob/f64619f072217563636b54ad3f394bf2e9d5b179/docs/screenshots/order.jpg"><img src="https://raw.githubusercontent.com/rain-zimujun/hivemall-web/f64619f072217563636b54ad3f394bf2e9d5b179/docs/screenshots/order.jpg" width="32%" alt="模拟支付后的相机订单，状态为已支付，下方有问这笔订单入口"></a>
</p>

## 智能客服

从「我的订单」选中耳机，点「问这笔订单」，直接问「发货了吗」，无需复制订单号。客服查到这笔订单已出库，同时说明暂时看不到快递位置。

![顾客在订单列表选中耳机并问发货了吗，客服回答已出库，提供查看订单的入口](https://raw.githubusercontent.com/rain-zimujun/hivemall-web/f64619f072217563636b54ad3f394bf2e9d5b179/docs/screenshots/order-support.jpg)

文字和语音客服共用一套路由。能确定意图的常见问题直接用已发布的话术回答。遇到改口、否定或多件事，先判断顾客最后想查什么。可以试试这些[多轮对话](https://github.com/rain-zimujun/support-router#从一句话到下一步)。

| 顾客怎么问 | 客服如何理解 |
| --- | --- |
| 「退款」→「查进度」 | 沿用退款话题，说明去哪里核对退款记录，避免把订单关闭误当成退款到账。 |
| 「我想改地址，顺便查下发货没」→「第一个」 | 先分清改地址和查发货两个问题，再按顾客的选择解释修改地址簿对已有订单的影响。 |
| 「帮我查订单，不要念购物车」 | 只查询选中的订单，不读取购物车。 |
| 「转员工」→「是，先别转」 | 先问是否要找人工，随后撤回转接。 |
| 「退款」→「第三个」→「第二个」 | 重新列出刚才的两个选项，顾客重选后继续解释退款进度。 |
| 「怎么退款」→「可以吗」 | 问清顾客想了解退款条件还是申请步骤。 |
| 「我的包裹收了」 | 核实是已经收到，还是物流显示签收但实际没拿到。 |
| 「帮我搜一下耳机」→「第一款多少钱」 | 全双工通话接入购物智能体后，按刚才介绍的顺序查询商品详情。 |

## 语音客服

点客服面板顶部的电话按钮，就能通过浏览器和客服通话，无需电话号码。下图中，顾客先问「退款」，说「等我一下」后离开片刻。回来时只说「查进度」，客服就能接着回答退款问题。

<p align="center">
  <a href="https://github.com/rain-zimujun/support-router/blob/48e759516b1fd91b1ac802351abb5560eb7ec9a4/docs/screenshots/call-question.jpg"><img src="https://raw.githubusercontent.com/rain-zimujun/support-router/48e759516b1fd91b1ac802351abb5560eb7ec9a4/docs/screenshots/call-question.jpg" width="32%" alt="通话中询问退款，客服追问要了解办理流程还是查询进度"></a>
  <a href="https://github.com/rain-zimujun/support-router/blob/48e759516b1fd91b1ac802351abb5560eb7ec9a4/docs/screenshots/call-hold.jpg"><img src="https://raw.githubusercontent.com/rain-zimujun/support-router/48e759516b1fd91b1ac802351abb5560eb7ec9a4/docs/screenshots/call-hold.jpg" width="32%" alt="客服暂停播报，通话界面显示正在等你，可静音或继续"></a>
  <a href="https://github.com/rain-zimujun/support-router/blob/48e759516b1fd91b1ac802351abb5560eb7ec9a4/docs/screenshots/call-resume.jpg"><img src="https://raw.githubusercontent.com/rain-zimujun/support-router/48e759516b1fd91b1ac802351abb5560eb7ec9a4/docs/screenshots/call-resume.jpg" width="32%" alt="恢复通话后只说查进度，客服沿用退款话题作答"></a>
</p>

通话支持插话。等待时客服不会因静默主动挂断，麦克风仍会收音，需要时可点「静音」。以上画面来自本地 LiveKit 测试，音源为合成信号，模型响应由模拟器生成。

### 在后台切换通话方案

管理员可以分别保存两套方案的模型、音色和密钥。切换只影响新通话。点击下图可放大查看左侧的实时全双工设置和右侧的分段语音设置。

<p align="center">
  <a href="https://github.com/rain-zimujun/hivemall-web/blob/f64619f072217563636b54ad3f394bf2e9d5b179/docs/screenshots/voice-admin.png"><img src="https://raw.githubusercontent.com/rain-zimujun/hivemall-web/f64619f072217563636b54ad3f394bf2e9d5b179/docs/screenshots/voice-admin.png" width="49%" align="top" alt="实时全双工设置，包含实时语音模型、只读任务委派和音色"></a>
  <a href="https://github.com/rain-zimujun/support-router/blob/48e759516b1fd91b1ac802351abb5560eb7ec9a4/docs/screenshots/voice-settings.png"><img src="https://raw.githubusercontent.com/rain-zimujun/support-router/48e759516b1fd91b1ac802351abb5560eb7ec9a4/docs/screenshots/voice-settings.png" width="49%" align="top" alt="分段语音设置，包含语音识别、兜底模型、语音合成和音色"></a>
</p>

- **实时全双工**由 OpenAI 实时语音模型负责听和说。可把商城问题直接交给现有购物智能体。查单、购物车摘要和简单商品搜索走程序查询，复杂选购和政策问题才由智能体调用商品工具或知识库。
- **分段语音**先由硅基流动的语音识别模型转写。意图路由命中后直接合成语音，遇到未识别或多个意图时，可让语言模型从已发布的话术中选答。

## 系统架构

网页端通过 HTTP 请求商城和客服接口。通话双方加入同一个 LiveKit 房间，通过 WebRTC 双向传输音频。全双工通话按需委派单个问题，等待查询结果时，顾客仍可插话。

```mermaid
flowchart TD
    Web("商城网页")
    Web -->|商品与订单| API("商城 API")
    Web -->|文字咨询| Gateway("客服网关")
    Web -->|通话凭证| Voice("语音服务")
    Web <-->|WebRTC| Room("LiveKit 房间")
    Room <-->|音频| Voice
    API --> DB("MySQL · Redis<br/>RabbitMQ")
    Gateway --> Router("意图路由")
    Voice -->|分段语音或基础路由| Router
    Voice -->|全双工只读委派| Agent("购物智能体")
    Agent --> Router
    Agent -->|按需检索| RAG[("商城知识库")]
    Router --> KB[("意图规则与标准话术")]
    Voice <--> Models("语音模型")
    classDef web fill:#e4f5eb,stroke:#91bea3,color:#203e2c
    classDef service fill:#f6f7f9,stroke:#b7bec9,color:#283443
    classDef data fill:#e7f1ff,stroke:#97b5d9,color:#223c58
    classDef model fill:#f3edff,stroke:#b9a5db,color:#3d3157
    class Web web
    class API,Gateway,Voice,Room,Router service
    class DB,KB,RAG data
    class Models,Agent model
```

**通话只开放查询。** 网页用当前登录态读取商城数据，按需返回商品资料、购物车摘要或拨号前选中的订单状态。购物智能体拿不到顾客的登录凭证，不能读取全部订单。加购、支付、取消和售后办理仍由顾客回到商城页面完成。

本地开发时，商城 API 默认监听 `28019`，购物智能体、意图路由、客服网关和语音服务分别监听 `8001`、`8002`、`8003` 和 `8004`。

## 子项目

三个子项目独立发布，主仓库用 Git Submodule 固定一组可一起检出的版本。

| 仓库 | 功能与技术栈 |
| --- | --- |
| [hivemall-web](https://github.com/rain-zimujun/hivemall-web) | 商城页面、客服面板与[语音管理后台](https://github.com/rain-zimujun/hivemall-web#语音管理)<br>Vue 3、TypeScript、Vite |
| [hivemall-api](https://github.com/rain-zimujun/hivemall-api) | 用户和管理员认证、商品、库存、[下单与出库](https://github.com/rain-zimujun/hivemall-api#从下单到出库)<br>Java 17、Spring Boot 3、MyBatis、MySQL、Redis、RabbitMQ |
| [support-router](https://github.com/rain-zimujun/support-router) | 意图识别、知识库、文字网关、网页通话与可选购物助手<br>Python、FastAPI、LiveKit Agents、LangGraph |

要把客服[接入其他项目](https://github.com/rain-zimujun/support-router#接入自己的项目)，可以独立部署路由服务，为每个项目配置知识库和密钥，由各自的业务系统处理查单等需要授权的操作。

## 快速启动

安装 Git 和 Node.js 22.12 或更高版本。默认模式使用 18 件示例商品，无需数据库和模型密钥。

```sh
git clone --recurse-submodules https://github.com/rain-zimujun/HiveMall.git
cd HiveMall/hivemall-web
npm ci
npm run dev
```

打开终端显示的地址，通常为 [http://127.0.0.1:5173](http://127.0.0.1:5173)。可以选购、下单、模拟支付，再从订单详情打开客服。演示订单不会产生真实交易。

如果已克隆主仓库但子目录为空，在主仓库根目录执行 `git submodule update --init --recursive`。

| 前端命令 | 商品和订单 | 客服功能 |
| --- | --- | --- |
| `npm run dev` | 本地示例数据 | 快捷自助、演示坐席 |
| `npm run dev:support` | 本地示例数据 | 独立客服、多轮追问 |
| `npm run dev:api` | Java 商城 API | 默认连接独立客服，可单独关闭 |

以下命令从主仓库根目录执行。前端依赖只需安装一次，切换模式前先停止原来的开发进程。

### 联调文字客服

安装 Docker Compose，在 `support-router/.env` 中将 `SUPPORT_ROUTER_KEY` 设为独立的随机密钥，保存在服务端。也可按[本机 Python 启动说明](https://github.com/rain-zimujun/support-router/tree/main/integrations/hivemall#先运行网页客服)运行路由和网关。

```sh
docker compose -f support-router/compose.yaml up -d --build router gateway
cd hivemall-web
npm run dev:support
```

打开「智能客服」，依次发送「退款」和「查进度」，验证第二句话是否沿用了退款话题。

### 接入商城后端

保留文字客服服务，在独立开发环境启动商城 API、MySQL、Redis 和 RabbitMQ。首次启动会向空的 MySQL 数据卷导入[示例数据](https://github.com/rain-zimujun/hivemall-api#快速启动)。该模式会读写连接的数据库。

```sh
docker compose -f hivemall-api/docker-compose.yml up -d --build
cd hivemall-web
npm run dev:api
```

服务就绪后可打开 [Swagger UI](http://localhost:28019/swagger-ui/index.html)。只需联调商城时，在 `hivemall-web/.env.local` 设置 `VITE_SUPPORT_ROUTER=false`。代理地址与部署方式见[前端接入说明](https://github.com/rain-zimujun/hivemall-web/blob/main/docs/support/integration.md)。

### 开通网页语音

1. 启动商城 API 和意图路由，按[语音服务指南](https://github.com/rain-zimujun/support-router/blob/main/docs/voice.md)配置 LiveKit 和语音服务。已有文字路由时可复用同一实例，确保语音服务的路由地址和密钥与它匹配。
2. 按[网页通话指南](https://github.com/rain-zimujun/hivemall-web/blob/main/docs/support/voice.md)配置同源代理，设置 `VITE_VOICE_ENABLED=true` 后重启前端。模型凭证和加密密钥由服务端保管。
3. 从商城页脚进入「管理后台」或打开 `/#/admin/voice`，使用商城管理员账号登录。选好方案、模型与音色，填写有相应权限的 API 密钥，打开开关并保存。
4. 顾客打开「智能客服」，点电话按钮并选择「开始通话」，允许浏览器使用麦克风。要查单，先在订单详情点击「问这笔订单」。

如需[接入现有购物智能体](https://github.com/rain-zimujun/support-router/blob/main/docs/voice.md#接入现有购物智能体)，同时启动购物智能体，在语音服务中配置 `VOICE_AGENT_URL`，并让两端使用同一个独立的 `VOICE_AGENT_KEY`。本机地址为 `ws://127.0.0.1:8001/agent/voice`。后台「任务委派」会显示当前配置。未接入时仍可使用基础路由和只读查询。

## 更新与协作

先保存子模块内的本地修改，再在主仓库根目录拉取指定版本。

```sh
git pull --ff-only
git submodule update --init --recursive
git submodule status
```

<details>
<summary>维护者如何更新子模块版本</summary>

先在对应子仓库的分支上提交并推送代码。以网页端为例，在主仓库根目录拉取网页端最新默认分支，检查差异并完成联调，再提交新版本指针。

```sh
git submodule update --remote -- hivemall-web
git diff --submodule=log
git add hivemall-web
git commit -m "Update HiveMall web"
git push origin main
```

本页截图直接引用子仓库中的具体提交。界面有变化时，一并更新对应的图片链接和说明。

</details>

## 项目来源

商城后端基于 [newbee-mall-api](https://github.com/newbee-ltd/newbee-mall-api) 二次开发。各子项目的授权条件与署名要求请查看对应仓库中的许可证和源码声明。
