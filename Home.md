# 又拍云SDK

## Url 作图接口
```php
$delimiter = '!';
$maker = new UrlImageMaker($url, $delimiter);
$maker->fw(200)->scale(2);
$url = $maker->getUrl();
```

使用缩略图版本
```php
$maker->setVersion('small');
$url = $maker->getUrl();
```

使用水印
```php
$textMark = new TextWatermark();
$textMark->setText('又拍云')->setAlign(ImageMaker::ALIGN_SOUTHEAST)->setFont(TextWatermark::FONT_SIMKAI);
$imageMark = new ImageWatermark();
$imageMark->setUrl('/water.png');
$maker->setWatermark($textMark)->setWatermark($imageMark);
$url = $maker->getUrl();
```

所有url做图接口方法直接使用又拍云官方文档对应的作图参数名称。

具体查看：<http://docs.upyun.com/cloud/image/#_7>