# Composer常用指令
0. 查看当前所有依赖 `$ composer show`
1. 安装`composer.json`中指定所有依赖包 `$ php composer.phar install`
2. 安装(添加)一个指定的依赖包 `$ composer require topthink/framework ` 指定版本指令为`$ composer require topthink/framework 5.1.15`
3. 升级某个指定依赖包`$ composer update topthink/framework` (指定版本则，空格+版本号)
