# wm-dt-robot (dingtalk-robot)

钉钉群机器人简单 SDK（TypeScript 编写，发布为 npm 包 `wm-dt-robot`）。封装加签签名与消息发送，支持 text / markdown / link / actionCard / feedCard 五种消息类型。

## 安装

```sh
npm install wm-dt-robot
```

依赖：`axios`。源码在 `ts/`，编译产物在 `src/`（入口 `src/index.js`），本地开发：

```sh
npm install
npm run build   # tsc 编译 ts/ → src/
```

## 使用

```typescript
import Robot from 'wm-dt-robot';

// accessToken / 加签 secret 来自钉钉群机器人设置，请从配置或环境变量读取，勿硬编码入库
const robot = new Robot(token, secret);

const textMessage = robot.createTextMessage();
textMessage.setText('hello');
textMessage.appendMobiles('1888888888');  // @ 指定手机号，支持字符串或数组
await textMessage.send();
```

其他消息类型：

```typescript
const md = robot.createMarkdownMessage();
md.setTitle('标题');
md.setText('## markdown 内容');
await md.send();

const link = robot.createLinkMessage();
link.setTitle('标题'); link.setText('描述');
link.setPicUrl('https://...'); link.setMessageUrl('https://...');
await link.send();

const card = robot.createActionCardMessage();   // setSingleURL / setBtns(MessageButton[])
const feed = robot.createFeedCardMessage();     // setLinks(MessageLink[])
```

通用方法（所有消息类型）：`setTitle` / `setText` / `setAtAll()`（@所有人）/ `setMobiles` / `appendMobiles` / `send()`。

`new Robot(token, secret, options?)` 的 `options.host` 可覆盖发送地址（默认 `https://oapi.dingtalk.com/robot/send`）。发送失败（HTTP 非 200 或 `errcode !== 0`）会抛出异常。

## 注意

- 机器人需开启「加签」安全设置，secret 即加签密钥；
- 凭据不要提交到仓库，建议放在未跟踪的本地配置或环境变量中。

## 链接

- 仓库：https://github.com/mapleincode/dt-robot
- Issues：https://github.com/mapleincode/dt-robot/issues