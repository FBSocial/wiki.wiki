AppLink 允许在 App 内或者 App 外使用同一种格式拉起 Fanbook 的功能。

> 当前阶段没有实现在 App 外使用文档中的 AppLink 拉起对应功能。

## 打开私信对话窗口

如果希望点击一个按钮可以切换到与发送该卡片的机器人的聊天窗口，可以通过将链接指定为：

```shell
https://fanbook.mobi/dm?recipient=<USER_ID>
```

| 参数名      | 必填 | 描述              |
| ----------- | ---- | ----------------- |
| `recipient` | 是   | 私信对象的用户 ID |

## 打开频道

1. 用于跳转私信或者服务器频道，有以下几种情况：
2. 如果未加入对应服务器，或者私信不存在，或者 ID 填错，将没有任何响应。
3. 如果无权查看对应频道，将提示「你没有权限访问此频道，请联系管理员」
4. 如果以游客身份跳转到不可见的频道
   1. 如果在同服务器内跳转，开始入门仪式
   2. 如果不同服务器间跳转，将会弹窗提醒失败

```
https://fanbook.mobi/channel/open
```

### 参数

| 参数名       | 必填 | 描述                                          |
| ------------ | ---- | --------------------------------------------- |
| `guild_id`   | 否   | 服务器 id，如果想要打开私信，不需要填写此参数 |
| `channel_id` | 是   | 频道 id，可以是服务器的频道或者私信频道       |

### 示例

打开服务器频道：

```
https://fanbook.mobi/channel/open?guild_id=123456&channel_id=567890
```

打开私信：

```
https://fanbook.mobi/channel/open?channel_id=567890
```

## 打开小程序

将链接指定为：

```
https://fanbook.mobi/mp/<id>
```

将 `id` 改为小程序 id 即可打开小程序。由于现在 Fanbook 还没有小程序管理平台，所以这个 id 是通过网页地址的 base64 编码生成。注意生成的编码中不应包含 URI 格式中的特殊字符，可以使用下面的 JS 代码生成：

```javascript
encodeURIComponent(btoa(url));
```

### 示例

例如想要使用小程序打开网站 https://open.fanbook.mobi。可以将链接写成：

```
https://fanbook.mobi/mp/aHR0cHM6Ly9vcGVuLmZhbmJvb2subW9iaQ==
```

## 打开圈子

将链接指定为：

```
https://fanbook.mobi/circle/<post_id>
```

将 `post_id` 替换为圈子动态的 id 即可在 Fanbook 内打开圈子页面，这个链接可以通过分享圈子动态获得。如果用户还未加入此服务器，则会以应用内浏览器打开圈子动态 Web 页面。

## 邀请加入服务器

将链接指定为：

```
https://fanbook.mobi/<code>
```

将 `code` 替换为服务器邀请码即可弹出邀请弹窗，这个链接可以通过分享服务器或者分享频道获取。

如果用户已加入此服务器会跳转到服务器，如果邀请码中带有频道信息，则会在加入服务器后自动跳转到对应的频道。

## 加入直播间

将链接指定为：

```
https://fanbook.mobi/live?roomid=<room_id>&guildId=<guild_id>&channelId=<channel_id>
```

将 `room_id` 、`guild_id` 和 `channel_id` 分别替换为直播间 id、服务器 id 和频道 id，即可直接观看直播，这个链接可以通过分享直播间获得。

如果用户已加入此服务器会直接观看直播，否则会在应用内浏览器打开网页版直播页面。

## 打开应用内浏览器

除了上面的特殊链接，直接将链接指定成任意网站地址，即可在应用内打开网页。
