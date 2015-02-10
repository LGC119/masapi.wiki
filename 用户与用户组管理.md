## 用户

  ```php
  $userService = $wechat->user;
  ```

+ `$userService->get($openId);` 获取用户信息
+ `$userService->all($nextOpenId = null);` 获取用户列表, $nextOpenId 可选
+ `$userService->remark($openId, $remark);` 修改用户备注, 返回boolean

example:

```php
$user = $userService->get($openId);

echo $user->nickname;
```

## 用户组 

  ```php
  $group = $wechat->group;
  ```

+ `$group->all();` 获取所有分组
+ `$group->update($groupId, $name);` 修改分组信息
+ `$group->moveUser($openId, $groupId);` 移动单个用户到指定分组
+ `$group->moveUsers(array $openIds, $groupId);` 批量移动用户到指定分组