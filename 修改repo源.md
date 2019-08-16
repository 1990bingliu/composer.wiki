### 查看当前的包源
```
$composer config -g -l repo.packagist
[repositories.packagist.org.type] composer
[repositories.packagist.org.url] https?://packagist.org
[repositories.packagist.org.allow_ssl_downgrade] true
....
```

packagist.org是国外源，修改为

### 全局修改为国内源
```
composer config -g repo.packagist composer https://packagist.phpcomposer.com

```


### 特定项目修改包源
```
$ cd ~/project
$ composer config repo.packagist composer https://packagist.phpcomposer.com

$ cat composer.json
...
"repositories": {
    "packagist": {
        "type": "composer",
        "url": "https://packagist.phpcomposer.com"
    }
...
```

