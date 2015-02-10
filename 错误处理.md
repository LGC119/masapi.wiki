所有的错误均使用异常抛出

```php
  $wechat->error(function($error){
      error_log("code:" . $error->getCode . ' error: ' . $error->getMessage());
  });
```

这里的回调函数的第一个参数为继承自Exception的异常类，所以你可以使用Exception的所有方法。

- `$error->getCode()` 错误码，ex: `40001`
- `$error->getMessage()` 错误消息
- `$error->getLine()` 错误行（当然这个没啥意义）

当请求微信服务器失败或者返回错误时同样会触发此逻辑，错误代码请参考：http://mp.weixin.qq.com/wiki/17/fa4e1434e57290788bde25603fa2fcbd.html