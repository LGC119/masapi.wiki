多客服的消息转发绝对是超级的简单：

 ```php

  use Overtrue\Wechat\Services\Message;
  
  // 转发收到的消息给客服
  $wechat->on('message', function($message) {  
      return Message::make('transfer'); 
  });

  $result = $wechat->serve(); 

  echo $result;
  ```

当然，你也可以指定转发给某一个客服：

```php
return Message::make('transfer')->account($account); 
// 或者
return Message::make('transfer')->to($account);  
```