## Done
- [ ] 既存のQAをCIで実行 [#1](https://github.com/beautiful-harmony/slim-sample-project/pull/1), [#2](https://github.com/beautiful-harmony/slim-sample-project/pull/2)
- [ ] `README.md export-ignore` を外す [#3](https://github.com/beautiful-harmony/slim-sample-project/pull/3)
- [ ] 初期導入に必要な `cp api/.env.local api/.env` [#3](https://github.com/beautiful-harmony/slim-sample-project/pull/3)
- [ ] composer-require-checker を導入 [#4](https://github.com/beautiful-harmony/slim-sample-project/pull/4)
- [ ] phpstan, phpstan-doctrine を導入 [#7](https://github.com/beautiful-harmony/slim-sample-project/pull/7)

## Todo & Questions

### misc
```
.gitattributes
.gitignore
LICENSE
Makefile
README.md
```

### api
```
api/.env.local
api/.env.testing
api/.gitignore
```

 - storage/test
   - [ ] Is it easy to separate production purpose, or test purpose ?

```
api/.psysh.php
```

```
api/app/Adapter/Http/Controllers/BaseController.php
```
- [ ] abstractやインターフェイスではない？
- [ ] psr-7を利用してるなら withAttributeで事足りる。。なので、BaseController はいらない

```
api/app/Adapter/Http/Controllers/HomeController.php
api/app/Adapter/Http/Controllers/LoginController.php
api/app/Adapter/Http/Controllers/UserController.php
api/app/Adapter/Http/Handlers/ErrorHandler.php
api/app/Adapter/Http/Middlewares/Authenticate.php
api/app/Adapter/Http/Middlewares/RejectUnauthenticatedRequest.php
api/app/Adapter/Http/Middlewares/StartSession.php
api/app/Domain/User/Auth/AuthenticationService.php
api/app/Domain/User/User.php
api/app/Domain/User/UserDto.php
api/app/Domain/User/UserFactory.php
api/app/Domain/User/UserQuery.php
api/app/Domain/User/UserRepository.php
api/app/Exceptions/BaseException.php
api/app/Exceptions/InvalidArgumentException.php
api/app/Exceptions/LogicException.php
api/app/Exceptions/RuntimeException.php
api/app/Exceptions/UnauthenticatedException.php
api/app/Support/Config/Config.php
api/app/Support/Database/QueryInterface.php
api/app/Support/Database/TransactionInterface.php
api/app/Support/Doctrine/ArraySerializable.php
api/app/Support/Doctrine/ChronosDateTimeType.php
api/app/Support/Doctrine/HasTimestamps.php
api/app/Support/Doctrine/Query.php
api/app/Support/Doctrine/Transaction.php
api/app/Support/Http/JsonResponseFactory.php
api/app/Support/Logger/AppLogger.php
api/app/Support/Redis/RedisManager.php
api/app/UseCases/User/GetUser.php
api/app/UseCases/User/Login.php
api/app/UseCases/User/Register.php
api/app/helpers.php
```

```
api/bin/doctrine
api/bin/migration
api/bootstrap/psysh.php
api/bootstrap/test.php
api/composer.json
api/composer.lock
api/config/database.php
api/config/dependencies.php
api/config/logger.php
api/config/redis.php
api/config/session.php
```

#### api/docker
```
api/docker/Dockerfile
api/docker/php-fpm/php-fpm.conf
api/docker/php-fpm/php-fpm.d/zz-docker.conf
api/docker/php/php.ini
```

 - [ ] Why `expose_php = Off` ?, is this not using nginx ?
 - [ ] mbstring section setting, is really need?

```
> [mbstring]
> mbstring.language = Japanese
> mbstring.encoding_translation = Off
> mbstring.detect_order = UTF-8,SJIS,EUC-JP,JIS,ASCII
```
 - [ ] Why php.ini is located at api/docker/php/php.ini ? docker環境しばり？ではプロダクションのiniの配置は？

```
api/migrations.php
api/migrations/Version20230126154549.php
```

```
api/phpunit.xml.dist
api/psalm.xml
api/public/index.php
api/routes/api.php
```

#### api/tests
```
api/tests/Unit/Domain/User/Auth/AuthenticationServiceTest.php
api/tests/Unit/Domain/User/UserTest.php
```

### docker-compose
```
docker-compose.yml
```

### mysql
```
mysql/Dockerfile
mysql/init/1_initialize.sh
```

### nginx
```
nginx/docker/nginx/nginx.conf
```