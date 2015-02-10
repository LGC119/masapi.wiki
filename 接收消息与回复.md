消息的监听再简单不过了，你不需要像其它SDK一样麻烦，这将会是前所未有的简单，你可以选择监听所有类型或者指定某种类型，以及作出相应的响应，比如回复一条应答消息。

```php
$wechat->on('message', callable $callback); // 全部类型
// or 
$wechat->on('message', string $messageType, callable $callback); // 只监听指定类型
```
  
参数说明 

- `$messageType` string, 指定要处理的消息类型，ex：`image`
- `$callback` callable, 回调函数，closure匿名函数，或者一切可调用的方法或者函数

example:

```php

use Overtrue\Wechat\Services\Message;

// 监听所有类型
$wechat->on('message', function($message) {
    return Message::make('text')->content('您好！');
});

// 监听指定类型
$wechat->on('message', 'image', function($message) {
    return Message::make('text')->content('我们已经收到您发送的图片！');
});

$result = $wechat->serve(); 

echo $result;
```

关于更多消息内容请参考：