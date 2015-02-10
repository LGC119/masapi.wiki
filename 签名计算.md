Wechat基类提供了计算签名的方法：

```php
  $wechat->signature($params);
```

example:

```php
$params = array(
           'token' => 'mock_token',
           'time'  => time(),
           'nonce' => 'hello',
          );

$signature = $wechat->signature($params); 
// 313f67a0d1af958128c6761230fa1f1282ed027e
```
