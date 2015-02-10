微信的access_token是不能太频繁的调用的，所以需要缓存，本SDK默认使用文件缓存，文件会创建在代码运行环境的临时目录里，使用[sys_get_temp_dir()](http://php.net/manual/zh/function.sys-get-temp-dir.php) 函数获取的临时目录下。

如果你需要自定义缓存方式，那么Wechat提供了以下两个方法：

```php
// 写入
$wechat->cache->setter(function($key, $value, $lifetime){
    return your_custom_set_cache($key, $value, $lifetime);
});

// 读取
$wechat->cache->getter(function($key){
    return your_custom_get_cache($key);
});
```

当你的`getter` 没有返回缓存的值时，会重新请求access_token。