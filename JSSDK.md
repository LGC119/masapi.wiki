本 SDK 同样由 `MasApi\Wechat\Js` 提供了 JSSDK 相关的功能。

### 获取实例

```php
<?php

use MasApi\Wechat\Js;

$appId  = 'APPID';//微信账号appid
$clientId = 'CLIENTID';//当前app客户端id
$uuid = 'UUID';//公司下用户的唯一标识,在用户脱机状态下,如果 app 有必须要 完成的业务,可用此方式获取 code,再获取 access_token 完成。

$js = new Js($appId, $clientId, $uuid);
```
### API

- `$js->config(array $APIs, $debug = false, $json = true);` 获取JSSDK的配置数组，默认返回 JSON 字符串，当 `$json` 为 `false` 时返回数组，你可以直接使用到网页中。
- `$js->setUrl($url)` 设置当前URL，如果不想用默认读取的URL，可以使用此方法手动设置，通常不需要。

example:

我们可以生成js配置文件：

```js
<script src="http://res.wx.qq.com/open/js/jweixin-1.0.0.js" type="text/javascript" charset="utf-8"></script>
<script type="text/javascript" charset="utf-8">
    wx.config(<?php echo $js->config(array('onMenuShareQQ', 'onMenuShareWeibo'), true, true) ?>);
</script>
```
结果如下：

```js
<script src="http://res.wx.qq.com/open/js/jweixin-1.0.0.js" type="text/javascript" charset="utf-8"></script>
<script type="text/javascript" charset="utf-8">
wx.config({
    debug: true,
    appId: 'wxdb814bdb80e938ba',
    timestamp: 1430009304,
    nonceStr: 'qey94m021ik',
    signature: '4F76593A4245644FAE4E1BC940F6422A0C3EC03E',
    jsApiList: ['onMenuShareQQ', 'onMenuShareWeibo']
});
</script>
```