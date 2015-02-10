  ```php
  $wechat->auth;
  ```

+ 生成授权链接

  ```php
  // 生成并返回
  $wechat->auth->url($to, $state, $scope);
  // 直接跳转
  $wechat->auth->redirect($to, $state, $scope);   直接跳转
  ```

+ 判断是否已经授权

  ```php
  $wechat->auth->authorized();
  ```

+ 获取授权用户

  ```php
  $wechat->auth->user();
  ```