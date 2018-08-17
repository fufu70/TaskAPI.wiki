The TaskApi uses PHPUnit for unit and integration testing.

To ensure that your current TaskApi is working follow these steps:

```shell
$ vagrant ssh
$ cd /var/www/task_api
$ sudo phpunit -c build/phpunit.xml
```