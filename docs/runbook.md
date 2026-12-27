# Runbook: сервіси shop на VM devops

<!-- Скопіюйте цей файл у docs/runbook.md і заповніть усі розділи реальними даними з вашої VM. -->

## Сервіси

| Сервіс | Юніт | Користувач / група | Де логи | Примітки |
|---|---|---|---|---|
| `nginx` | `/usr/lib/systemd/system/nginx.service` | master: `root:root`; workers: `www-data:www-data` | `/var/log/nginx/access.log`, `/var/log/nginx/error.log`, `journalctl -u nginx.service` | конфіг сайту: `/etc/nginx/sites-available/shop` |
| `shop-status` | `/etc/systemd/system/shop-status.service` | `shop:shopdev` | `journalctl -u shop-status.service` | скрипт `/usr/local/bin/shop-status`; інтервал 30 секунд |

## Алгоритм діагностики, коли сервіс не працює

1. Перевірити стан сервісу та отримати основну інформацію про помилку:
   `systemctl status <service> --no-pager`

2. Переглянути останні записи журналу сервісу:
   `journalctl -u <service> -n 50 --no-pager`

3. Перевірити фактичну конфігурацію systemd-юніта:
   `systemctl cat <service>`

4. Перевірити конфігурацію юніта на помилки:
   `systemd-analyze verify <unit-file>`

5. Перевірити наявність виконуваного файлу та права доступу до потрібних каталогів:
   `ls -l <path>`
   `namei -l <path>`

6. Усунути знайдену причину. Якщо змінювався файл юніта, виконати `systemctl daemon-reload`, потім перезапустити сервіс і повторно перевірити його стан та журнал:
   `sudo systemctl restart <service>`
   `systemctl status <service> --no-pager`
   `journalctl -u <service> -n 20 --no-pager`

## Інциденти

### Інцидент 1: процес убито (SIGKILL)

- **Симптом:** процес `shop-status` примусово завершився. Systemd автоматично перезапустив сервіс, тому під час подальшої перевірки він уже міг мати стан `active (running)`.

- **Діагностика (реальний вивід `journalctl`):**

```text
shop-status.service: Main process exited, code=killed, status=9/KILL
shop-status.service: Failed with result 'signal'.
Scheduled restart job, restart counter is at 1.
```

Після автоматичного перезапуску сервіс працював із новим PID `4749`.

- **Причина:** процес із PID `4573` було примусово завершено командою `sudo kill -9 4573`. Systemd виявив аварійне завершення та запустив процес повторно відповідно до параметра `Restart=on-failure`.

- **Виправлення:** systemd автоматично відновив роботу сервісу. Для перевірки стану використовували `systemctl status shop-status.service --no-pager`, а для перегляду причини завершення — `journalctl -u shop-status.service -n 20 --no-pager`.

### Інцидент 2: опечатка в ExecStart (203/EXEC)

- **Симптом:** сервіс `shop-status` не запускається. У `systemctl status` відображається помилка `203/EXEC`, а сервіс переходить у стан `failed`.

- **Діагностика (реальний вивід `systemctl status` / `journalctl`):**

```text
Process: 4892 ExecStart=/usr/local/bin/shop-statu (code=exited, status=203/EXEC)
shop-status.service: Main process exited, code=exited, status=203/EXEC
shop-status.service: Failed with result 'exit-code'.
shop-status.service: Unable to locate executable '/usr/local/bin/shop-statu': No such file or directory
shop-status.service: Failed at step EXEC spawning /usr/local/bin/shop-statu: No such file or directory
```

- **Причина:** у параметрі `ExecStart` була помилка в назві виконуваного файлу: замість `/usr/local/bin/shop-status` було вказано `/usr/local/bin/shop-statu`. Systemd не зміг знайти файл для запуску.

- **Виправлення:** виправлено шлях у `ExecStart` на `/usr/local/bin/shop-status`, після чого оновлено конфігурацію systemd командою `sudo systemctl daemon-reload` і повторно запущено сервіс командою `sudo systemctl start shop-status.service`. Після виправлення сервіс перейшов у стан `active (running)`.

### Інцидент 3: втрата права запису в /srv/shop/www

- **Симптом:** сервіс `shop-status` не може оновити `status.json` і переходить у стан `failed`. Сайт продовжує повертати HTTP `200 OK`, але віддає застарілий файл `status.json`.

- **Діагностика (реальний вивід `journalctl`, `namei -l`, `sudo -u shop test -w`):**

```text
# stat -c '%A %a %U:%G %n' /srv/shop/www
dr-xr-sr-x 2555 shop:shopdev /srv/shop/www

# namei -l /srv/shop/www
f: /srv/shop/www
drwxr-xr-x root root /
drwxr-xr-x root root srv
drwxr-xr-x root root shop
dr-xr-sr-x shop shopdev www

# sudo -u shop test -w /srv/shop/www; echo $?
1

# journalctl -u shop-status.service
shop-status: немає права запису в /srv/shop/www для користувача shop
shop-status.service: Main process exited, code=exited, status=1/FAILURE
shop-status.service: Failed with result 'exit-code'.
```

- **Причина:** права доступу до каталогу було змінено командою `sudo chmod 555 /srv/shop/www`. Через встановлений SGID-біт фактичний режим став `2555`. Користувач `shop` втратив право запису до каталогу. Nginx продовжував віддавати старий `status.json`, тому HTTP `200 OK` не означав, що дані актуальні.

- **Виправлення та як не допустити знову:** права каталогу відновлено командою `sudo chmod 2775 /srv/shop/www`, після чого сервіс перезапущено командою `sudo systemctl restart shop-status.service`. Перевірено стан сервісу та оновлення `status.json`. Надалі перед зміною прав необхідно перевіряти власника, групу та режим доступу каталогу за допомогою `stat` і `namei -l`.

<!-- Завдання з зірочкою (опційно): додайте нижче розділ ## Hardening shop-status
     із порівнянням systemd-analyze security shop-status до і після додаткових обмежень. -->
