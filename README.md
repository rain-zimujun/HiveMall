# HiveMall 蜂巢商城

HiveMall 是一个前后端分离的电商项目，覆盖商品浏览、购物车、下单、订单查询与售后咨询。商城通过 HTTP 接入独立客服服务，常见问题由意图路由直接匹配知识库，追问可以沿用上一轮的话题。

这个仓库是项目的统一入口。三个子项目独立开发和发布，主仓库通过 Git Submodule 记录一组可以一起检出的版本。

## 项目组成

| 子模块 | 主要职责 | 技术栈 |
| --- | --- | --- |
| [hivemall-web](https://github.com/rain-zimujun/hivemall-web) | 桌面和手机商城、商品详情、购物车、订单、客服面板与语音管理后台 | Vue 3、TypeScript、Vite |
| [hivemall-api](https://github.com/rain-zimujun/hivemall-api) | 用户与管理员认证、商品、库存、订单与业务权限 | Java 17、Spring Boot 3、MyBatis、MySQL、Redis、RabbitMQ |
| [support-router](https://github.com/rain-zimujun/support-router) | 多轮意图识别、知识库、客服网关、双模式语音服务与可选购物助手 | Python、FastAPI、LiveKit Agents、LangGraph |

## 快速体验

安装 Git 和 Node.js 22.12 或更高版本。递归克隆会一次拉取主仓库和三个子模块。

```sh
git clone --recurse-submodules https://github.com/rain-zimujun/HiveMall.git
cd HiveMall/hivemall-web
npm ci
npm run dev
```

打开终端显示的地址，通常为 [http://127.0.0.1:5173](http://127.0.0.1:5173)。默认模式使用示例数据，无需数据库或模型密钥。可以挑选商品、加入购物车、模拟支付，再从订单详情点击「问这笔订单」体验客服。

如果已经普通克隆了主仓库，在根目录执行 `git submodule update --init --recursive` 即可补齐源码。

## 接入独立客服和商城后端

```mermaid
flowchart TD
    Web["HiveMall 网页端"]
    Web -->|"商品、购物车、订单"| API["商城 API · 28019"]
    Web -->|"POST /support/route"| Gateway["客服网关 · 8003"]
    Web -->|"管理设置与通话票据"| Voice["语音服务 · 8004"]
    Web <-->|"WebRTC 音频"| RTC["LiveKit 房间"]
    RTC <-->|"双向音频"| Voice
    Voice -->|"校验管理员"| API
    Voice -->|"咨询与追问"| Router
    API --> DB[("MySQL")]
    API --> Cache[("Redis")]
    API --> MQ["RabbitMQ"]
    Gateway --> Router["意图路由 · 8002"]
    Router --> KB["HiveMall 知识库"]
```

网页端负责展示回复和操作入口。查单使用当前用户的商城登录态，订单变更由商城后端校验权限。客服网关只把问题和可选的上下文标记交给意图路由。

以下命令分别在主仓库根目录的新终端中执行。前端依赖只需安装一次，切换模式前先停止当前 Vite 进程。

### 1. 使用示例商品联调客服

安装 Docker Compose，在 `support-router/.env` 中为 `SUPPORT_ROUTER_KEY` 设置一个随机生成的独立密钥。只在服务端保存该文件。随后运行以下命令。

```sh
docker compose -f support-router/compose.yaml up -d --build router gateway
cd hivemall-web
npm run dev:support
```

打开「智能客服」，先输入「退款」，再输入「查进度」，观察客服如何根据上下文理解第二句话。基础问答无需大模型。若希望用 Python 直接运行，参阅[商城客服接入指南](https://github.com/rain-zimujun/support-router/tree/main/integrations/hivemall)。

### 2. 接入真实商城 API

保留上一步的客服服务，在独立开发环境中启动商城后端及其依赖。首次启动前请查阅[数据库初始化说明](https://github.com/rain-zimujun/hivemall-api#快速启动)，避免在已有业务库执行初始化脚本。

```sh
docker compose -f hivemall-api/docker-compose.yml up -d --build
cd hivemall-web
npm run dev:api
```

服务就绪后可打开 [API 文档](http://localhost:28019/swagger-ui/index.html)。如需调整代理地址或只连接商城后端，参阅[网页端配置](https://github.com/rain-zimujun/hivemall-web/blob/main/docs/support/integration.md)。

### 3. 开启网页语音客服

语音通话通过 LiveKit 房间收发音频，无需电话号码。按[语音服务配置](https://github.com/rain-zimujun/support-router/blob/main/docs/voice.md)部署 LiveKit 和语音服务，并按[前端接入指南](https://github.com/rain-zimujun/hivemall-web/blob/main/docs/support/voice.md)启用同源代理。模型凭证和加密密钥由服务端保管。

打开网页端的「管理后台」或 `/#/admin/voice`，使用商城管理员账号登录。选择方案，配置模型、音色和对应的 API 密钥，打开开关并保存。两套配置单独保留，切换只影响新通话。

| 通话方案 | 处理方式 |
| --- | --- |
| 实时全双工 | OpenAI 的实时语音模型负责听和说，需要查询商城时委派后台模型调用只读工具。 |
| 分段语音 | 硅基流动的语音识别模型先将问题转成文字，意图路由命中后直接合成语音，未命中再由语言模型从已发布话术里选择答案。 |

顾客打开「智能客服」，点电话按钮发起通话。可以插话、说「等我一下」暂停播报，再说「我回来了」继续。需要查单时先在订单详情点击「问这笔订单」。语音服务只核对当前选中订单的状态，不代办支付、取消或退款。

## 更新与协作

**拉取主仓库指定的版本**。先保存各子模块内的本地修改，再在主仓库根目录运行以下命令。

```sh
git pull --ff-only
git submodule update --init --recursive
git submodule status
```

**发布新的子模块组合**。先在对应子仓库的分支上提交并推送代码。以更新网页端为例，在主仓库根目录拉取网页端最新默认分支，检查变更并完成联调，再提交新的版本指针。

```sh
git submodule update --remote -- hivemall-web
git diff --submodule=log
git add hivemall-web
git commit -m "Update HiveMall web"
git push origin main
```

主仓库记录具体提交。子仓库发布新版本后，已检出的组合会保持原样，直到主仓库更新对应指针。

## 项目来源

商城后端基于 [newbee-mall-api](https://github.com/newbee-ltd/newbee-mall-api) 二次开发。各子项目的授权条件与署名要求请查看对应仓库中的许可证和源码声明。
