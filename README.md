# Панель игровых серверов ShastCraft

Веб-панель для серверов Minecraft: консоль, файлы, плагины и моды, бэкапы, расписания, базы данных и доступы для команды. Серверы работают в Docker на одной или нескольких нодах.

Здесь лежат только готовые выпуски.

## Что нужно

- Debian 13 или Ubuntu 26.04, amd64 или arm64, права root.
- Домен, который уже указывает на эту машину.
- Открытые снаружи порты 80 и 443.
- Рядом с другими сайтами: 700 МБ свободной памяти и 2 ГБ на диске.

## Установка

Выберите один из трёх способов и подставьте свой домен. Команды выполняют от root.

**В Docker, рядом с работающим nginx.** Панель и её PostgreSQL будут в контейнерах. Docker с Compose и nginx уже должны стоять.

```bash
curl -fsSL https://github.com/ShastCraft-Team/shastcraft-panel-releases/releases/latest/download/get.sh | bash -s -- --docker --domain panel.example.com
```

**Без Docker, рядом с работающим nginx.** Панель станет службой systemd, PostgreSQL 18 поставится из пакетов.

```bash
curl -fsSL https://github.com/ShastCraft-Team/shastcraft-panel-releases/releases/latest/download/get.sh | bash -s -- --behind-nginx --domain panel.example.com
```

**На чистую машину.** Кроме панели поставятся Caddy, PostgreSQL 18 и MariaDB для баз игровых серверов. Установка начнётся сразу, без вопроса.

```bash
curl -fsSL https://github.com/ShastCraft-Team/shastcraft-panel-releases/releases/latest/download/get.sh | bash -s -- --domain panel.example.com
```

Первые два способа сначала проверяют машину и показывают, что на ней изменится. До слова `yes` ничего не меняется, другие сайты и службы остаются как были. Сертификат Let's Encrypt панель получит сама.

В конце появится ссылка первого входа. Она действует час и срабатывает один раз. Если установка прервалась, запустите ту же команду ещё раз.

Сразу после установки скопируйте `/etc/shastcraft-panel/panel.key` в надёжное место, отдельно от копий базы. Без этого ключа не прочитать токены нод и 2FA.

### Параметры

| Параметр | Что делает |
|---|---|
| `--domain` | домен панели |
| `--port` | порт панели на `127.0.0.1`, по умолчанию 8300 |
| `--external-db` | не ставить PostgreSQL, а спросить строку подключения к готовой базе. С `--docker` не работает |
| `--version` | поставить не последний выпуск, а указанный |
| `--yes` | не спрашивать подтверждения, для запуска без терминала |

## Обновление

```bash
curl -fsSL https://github.com/ShastCraft-Team/shastcraft-panel-releases/releases/latest/download/get.sh | bash
```

Панель остановится примерно на минуту, перед этим сохранится копия базы. Если новая версия не ответит, вернутся прежняя версия и база. Игровые серверы продолжат работать. Не обновляйте панель, пока идёт бэкап или восстановление сервера.

## Ноды

Создайте ноду в панели, откройте её вкладку «Конфигурация» и нажмите «Команда установки». Готовую команду выполните от root на машине, где будут игровые серверы.

## Удаление

```bash
bash /opt/shastcraft-panel/current/deploy/remove.sh
```

База, ключ и настройки останутся. Чтобы стереть и их:

```bash
bash /opt/shastcraft-panel/current/deploy/remove.sh --delete-data
```

## Установка вручную

Скачайте со страницы [выпусков](https://github.com/ShastCraft-Team/shastcraft-panel-releases/releases) `install.sh`, архив и файл `.sha256`, положите их в одну папку и запустите:

```bash
bash install.sh --docker --domain panel.example.com --archive shastcraft-panel-ВЕРСИЯ.tar.gz
```

## Лицензии

Демон `shast-node` для нод сделан на основе [Pterodactyl Wings](https://github.com/pterodactyl/wings), лицензия MIT. Её текст лежит в архиве рядом с бинарниками, в `server/dist/public/shast-node`. Лицензии библиотек демона, библиотек и шрифтов интерфейса в папке `licenses`, лицензии библиотек сервера в `node_modules`.
