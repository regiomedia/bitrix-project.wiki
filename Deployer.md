В простейших случаях для релиза достаточно на боевом окружении выполнить команду  `git pull`.

Но при использовании `composer`, `миграций` и при сборке фронтенда с помощью `nodejs`-утилит (а без всего этого нынче никак, либо очень грустно и непродуктивно), сайт в процесса обновления может потерять свою работоспособность. А выполнение вручную таких операций как `composer install`, `npm run build` и тд повышает вероятность каких либо ошибок в процессе релиза, к тому же все это не самые быстрые операции.

Два очевидных выхода из ситуации:

- самописный скрипт для обновления данных на сайте [например такой](https://gist.github.com/BFTrick/3767319)
- готовый инструмент для деплоя: [Capistrano](http://capistranorb.com/), [Vlad](http://docs.seattlerb.org/vlad/), SaltStack, [http://rocketeer.autopergamene.eu/](Rocketeer), [https://deployer.org/](Deployer) (тысячи их)

В нашем случае используется [https://deployer.org/](Deployer).

Успешно применяется на части наших относительно крупных проектов, начиная с 3 версии. (Сейчас уже 6)

Работает все предельно просто:

> А при желании и необходимости все можно усложнить, добавив хостам "роли", настроив параллельное выполнение задач, расширив функциональность дополнительными задачами и "рецептами". Подробности в [https://deployer.org/docs](документации утилиты).

В файле hosts.yml (раньше был `servers.yml`) указываются все возможные "хосты", на которые планируется загружать релизы.

```yaml
testhost.com:
    port: 22
    user: testhost_ssh_user
    identityFile: /home/username/.ssh/id_rsa
    deploy_path: /home/testhost/project_releases
    branch: master
    restart_cmd: "service apache2 restart"

prodhost.com:
    port: 22
    user: bitrix
    identityFile: /home/kryukov/.ssh/id_rsa
    deploy_path: /home/bitrix/project_releases
    branch: production
    restart_cmd: "sudo /bin/systemctl restart  httpd.service && sudo /bin/systemctl restart  nginx.service"
```

В файле `deploy.php` описывается сценарий деплоя и всякие настройки.

```php
<?php
namespace Deployer;

require('recipe/common.php');


set('ssh_type', 'native');
set('ssh_multiplexing', true);

set('repository', 'ssh://git@<repository url>');
set('shared_dirs', ['core/bitrix', 'core/upload']);



task('check:uncommited', function() {
    $result = run("cd {{deploy_path}} && if [ -d current ]; then cd current && {{bin/git}} status --porcelain; fi");
    if (strlen($result) > 0) {
        throw new \RuntimeException(
            "Working copy contains uncommited/unstaged changes"
        );
    }

    else {
        writeln('<info>Working copy does not contain any uncommited/unstaged changes</info>');
    }
});

task('check:unpushed', function() {
    $result = run("cd {{deploy_path}} && if [ -d current ]; then cd current && {{bin/git}} log --oneline origin/{{branch}}..{{branch}}; fi");
    if (strlen($result) > 0) {
        throw new \RuntimeException(
            "Working copy contains unpushed changes"
        );
    }

    else {
        writeln('<info>Working copy does not contain any unpushed changes</info>');
    }
});

task(
    'check',
    [
        'check:uncommited',
        'check:unpushed'
    ]
);



task('deploy:migrate', function () {
    cd('{{release_path}}');
    $output = run('{{bin/php}} migrator migrate');
    writeln('<info>' . $output . '</info>');
});

task('deploy:restart', function () {
    run('{{restart_cmd}}');
});

before('deploy:release', 'check:uncommited');
before('deploy:release', 'check:unpushed');


task ('deploy:frontend', function(){
    cd('{{release_path}}');
    run('npm install && npm run build', ['timeout' => null]);
});

task('deploy', [
    'deploy:prepare',
    'deploy:lock',
    'deploy:release',
    'deploy:update_code',
    'deploy:shared',
    'deploy:vendors',
    'deploy:frontend',
    'deploy:migrate',
    'deploy:symlink',
    'deploy:restart',
    'deploy:unlock',
    'cleanup',
    'success'
]);

inventory(__DIR__.'/hosts.yml');

```


Соответственно, чтобы загрузить изменения на "тестовый" `testhost.com`, нужно выполнить команду:

```
dep deploy testhost.com
```

Тогда содержимое ветки мастер (настраивается в hosts.yml) будет загружено в качестве нового релиза на этот хост. 

Если выполнить команду 

```
dep deploy prodhost.com
```

То релиз загрузится на основной сайт, соответсвенно данные возьмуться из ветки `production`



В процессе выполнены различные доп. действия:

- создание файловой структуры
- установка зависимостей
- применение миграций
- перезагрузка веб-сервера 
- смена релиза

Если на каком-то шаге случится ошибка, то данный "релиз" не применится и соответственно это не повлияет на сайт.

### Deployer создает следующую структуру файлов


```
.
├── current -> releases/8
├── releases
│   ├── 4
│   ├── 5
│   ├── 6
│   ├── 7
│   └── 8
└── shared
    └── core
        ├── bitrix
        └── upload
```

По адресу <deployment_path/current> находится ссылка на последний релиз. Релиз можно "откатить" командой

```
$ dep deploy rollback
✔ Executing task rollback
```

В примере выше это будет означать что ссылка `current` станет уаказывать на релиз №7, а неудачный релиз №8 будет удален:

```
.
├── current -> releases/7
├── releases
│   ├── 4
│   ├── 5
│   ├── 6
│   └── 7
└── shared
    └── core
        ├── bitrix
        └── upload
```

### Общие файлы

В директории `shared` должны лежать "общие" для всех релизов файлы и папки. В нашем случае это директории `bitrix` и `upload`. Команда `'deploy:shared'` для каждого релиза содает симлинки на эти директории. 

### Настройка сервера
После успешного первого релиза нужно перенести в shared необходимые директории. И создать симлинк для директории веб-сервера.

На сервере это обычно директория /home/username/public_html/
Поэтому для работы с релизами нужна такая ссылка:

```
/home/testhost/public_html -> /home/testhos/project_releases/current/sites/s1
```

Для серверов на базе Bitrix VM это /home/bitrix/www/
Симлинк:
```
/home/bitrix/www -> /home/bitrix/project_releases/current/sites/s1
```

NOTE: Так как веб сервер не сразу замечает "переключение"  симлинка при новом релизе, то необходима его перезагрузка, за нее отвечает задача `deploy:restart` для каждого хоста нужно указать свою последовательность команд для этого действия в файле hosts.yml

NOTE: Таски `check:uncommited` и `check:unpushed` как следует из их названия проверяют директорию предыдущего релиза на наличие незакомиченных и незапушенных изменений и прерывают деплой, если такие вещи есть в релизе. Как разбираться с такими ситуациями написано в самом начале этой заметки

Проверить хост  на наличие  несохраненных изменений можно командой `check`:

```
$ dep check prodhost.com
```
