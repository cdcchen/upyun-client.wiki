# 又拍云SDK

## Url 作图接口

```php
$delimiter = '!';
$maker = new UrlImageMaker($url, $delimiter);
$maker->fw(200)->scale(2);
$url = $maker->getUrl();
```

所有url做图接口方法直接使用又拍云官方文档对应的作图参数名称。

具体查看：<http://docs.upyun.com/cloud/image/#_7>