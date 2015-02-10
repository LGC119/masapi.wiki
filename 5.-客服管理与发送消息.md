微信的客服才能发送消息或者群发消息，而且还有时效限制，真恶心的说。。。

  ```php
  $staff = $wechat->staff;
  ```

+ `$staff->all();` 获取所有客服账号
+ `$staff->allOnline();` 获取所有在线的客服账号
+ `$staff->create($mail, $nickname, $password);` 添加客服帐号
+ `$staff->update($mail, $nickname, $password);` 修改客服帐号
+ `$staff->delete($mail, $nickname, $password);` 删除客服帐号
+ `$staff->avatar($mail, $avatarPath);` 设置客服帐号的头像
+ `$staff->send($message)->to($openId);` 主动发送消息给用户
+ 群发消息

  ```php
  // 所有人
  $staff->send($message)->toAll(); 
  // 指定组
  $staff->send($message)->toGroup($groupId); 
  // 多个人
  $staff->send($message)->toThem(array($openId, $openId, ...)); 
  ```
