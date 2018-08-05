这是一个为Heroku是使用PostgreSQL作为数据库而调整的WordPress。

1. 为啥要用PostgreSQL？
 - 在Heroku上虽然有免费的MySQL数据库，但是要使用他们仍然需要验证信用卡。[Account Verification](https://devcenter.heroku.com/articles/account-verification) . 我并没有可以用来验证的信用卡(update:国内银联信用卡也可以，显示的是Discover卡)。而不需要验证信用卡就可以使用的是 Heroku Postgres and Heroku Connect。于是就尝试使用wordpress-ja-pg4wp2-heroku这个日文版的WordPress修改版。短时间还没有发现什么问题。事实上支持PostgreSQL的插件很早就有不过似乎已经很久没有更新了。最近更新的就发现了这个 [postgresql-for-wordpress](https://github.com/kevinoid/postgresql-for-wordpress)
2. 改了啥？
 - 添加中文语言包
 - 去掉了WP Multibyte Patch 和 admin lang change 插件。
 - 增加 阿里云 OSS 和 腾讯云 COS 插件。(暂未测试，应该可以用)
 - 添加了一个主题（自用）  