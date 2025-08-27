# DO-1 by nickshar

## Часть 1. Установка ОС
- Ввода команды не было.
![изображение_данных_о системе](screenshot/bubunta_unstalled.png)
- Ввод команды: `cat /etc/issue`.
![изображение_ввода команды cat /etc/issue](screenshot/bubunta_cat_:etc:issue.png)
****

## Часть 2. Создание пользователя
- Ввод команды: `sudo useradd -g adm nickshar_adm`.
![добавление_нового_пользователя](screenshot/create_new_adm_user.png)
#### Проверка, создался ли новый пользователь.</b>
- Ввод команды: `grep nickshar_adm /etc/passwd`.
![проверка_на создание пользователя](screenshot/check_new_adm_user.png)
****

## Часть 3. Настройка сети ОС
#### I - Изменение названия машины под формат: `user-1`.
- Ввод команды `vim /etc/hostname`.
![изменение названия_машины](screenshot/open_for_edit_hostname.png)
- Перезагрузка(ввод команды: `reboot`).
![изменённое_название машины](screenshot/edited_hostname.png)
#### II - Установка временной зоны
- Ввод команд: `sudo timedatectl` и `sudo timedatectl set-timezone Europe/Moscow`.
![установка_временной_зоны](screenshot/set_actual_timezone.png)
#### III - Просмотр сетевых-интерфейсов
- Установил net-tools(`sudo apt install net-tools`).
- Ввод команды: `ifconfig -a`.
![проверка сетевых_интерфейсов](screenshot/check_web-interfaces.png)
lo(Local Loopback) - локальная петля. Нужен для сетевого подключения к этому же устройству без дополнительной настройки.
#### IV - Просмотр ip-адреса из DHCP
- Ввод команды: `hostname -i`.
![просмотр_ip-адреса](screenshot/check_ip_from_dhcp.png)
#### V - Просмотр внешеного и внутренного шлюза ip-адреса
- Ввод команды: `curl ifconfig.me`.
![внешний_шлюз](screenshot/external_ip.png)
Внешний шлюз ip-адреса.
- Ввод команды: `ip route`.
![внутренний_шлюз](screenshot/internal_ip.png)
Внутренний шлюз ip-адреса.
#### VI - Установка статических шлюзов
- Ввод команды: `sudo vim /etc/neplan/00-installer-config.yaml`
![проверка_параметров конфигурации](screenshot/check_yaml_config.png)
i - Изменение параметра dhcp3 в состояние `no`; \
ii - Добавление статического адреса(`addresses`); \
iii - Добавление IPv4 адрес(`getaway4`); \
iv - Добавление DNS-сервера, выбран был `1.1.1.1`; \
v - Сохранение с помощью `:wq`.
- Итог изменений в файле.
![изменения_в_файле_конфигурации](screenshot/change_static_configurate.png)
- Ввод команды: `sudo netplan apply`.
![подтверждение_изменений](screenshot/apply_configurate.png)
Нужно для применение изменений конфигурационного файла.
- Пингование по `8.8.8.8`, `1.1.1.1` и `ya.ru`.
![пингование](screenshot/pinging.png)
****

## Часть 4. Обновление ОС
- Ввод команды: `sudo apt update`;
![обновление_ос](screenshot/update_os.png)
****

## Часть 5. Использование кманды `Sudo`
#### Добавление в `sudo`- группу
- Добавление в `sudo`- группу.
![добавление_в_судо](screenshot/add_to_sudo_group.png)
После перезагрузки авторизовался под пользователем из Части 2. \
Командой `sudo vim /etc/hostname` и изменил название машины.
- Результат работы.
![измененённое_название_машины](screenshot/rename_machine.png)
****

## Часть 6. Установка и настройка службы времени
![найтройка_даты_и_времени](screenshot/time_date_set.png)
****

## Часть 7. Установка и использование текстовх редакторов
#### Установка VIM
- Ввод команды `sudo apt install vim`
- Работа в Vim
![vim](screenshot/vim.png)
Для закрытие и сохранения выйти из режима insert и ввести команду `:wq`
#### Устновка Nano
- Ввод команды `sudo apt install nano`
- Работа в Nano
![nano](screenshot/nano.png)
Для закрытия и сохранение ввести коммбинацию `ctr + x`
#### Установка Neovim
- Ввод команды `sudo apt install neovim`
- Работа в Neovim
![neovim](screenshot/neovim.png)
Для закрытие и сохранения выйти из режима insert и ввести команду `:wq`
****

## Часть 8. Установка и базовая настройка сервиса SSHD
#### Установка SSH
- Ввод команды `sudo apt install ssh`
![ssh](screenshot/ssh_install.png)
#### Устновка OpenSSH
- Ввод команды `sudo apt install openssh-server`
![openssh](screenshot/openssh_server_install.png)
#### Установка SSH в запуск вместе с системой
- Ввод команды `sudo systemctl enable ssh`
![автозапуск_ssh](screenshot/set_auto_run_ssh.png)
#### Проверка статуса SSH
- Ввод команды `systemctl status ssh`
![проверка_статуса_shh](screenshot/check_ssh_status.png)
#### Переназначение SSHD на `2.2.2.2`
- Ввод команды `sudo vim /etc/ssh/`
- Изменение конфигурации
![изменение_конфигурации](screenshot/change_sshd_conf.png)
#### Работа с командой `ps`
- -A, -e, (a) - выбрать все процессы;
- a - выбрать все процессы, кроме фоновых;
- -d - выбрать все процессы, даже фоновые, кроме процессов сессий;
- -N - выбрать все процессы кроме указанных;
- -С - выбирать процессы по имени команды;
- -G - выбрать процессы по ID группы;
- -p - выбрать процессы PID;
- --ppid - выбрать процессы по PID родительского процесса;
- -s - выбрать процессы по ID сессии;
- -t - выбрать процессы по tty;
- -u - выбрать процессы пользователя.
#### Проверка работы процесса SSHD
- Ввод команды `ps -e | grep sshd`
![проверка_sshd](screenshot/check_process.png)
- `reboot`
#### Работа с командой `netstat`
- Ввод команды `netstat -tan`
![проверка_сетевой_статисктики](screenshot/netstat_check.png)
- Proto - наименование протокола
- Recv-Q - пренаправление очереди 
- Send-Q - отрпаленые очереди
- Local Adress - локальный адрес машины и использование номер использованого порта
- Foreign Address - адрес и номер порта удалённого доступа, к которому подключён сокет 
- State - состояние сокета
- `-t` - выбрать попротоколу tcp
- `-a` - выбрать всё
- `-n` - разрешение на имена
- 0.0.0.0 - локальные ip-адрес машины
****

## Часть 9. Использование утилит top, htop
#### Работа с командой `top`
- uptime - 36 min
- количество авторизованных пользователей - 1
- общая загрузка системы - 0.00, 0.00, 0.00
- общее количество процессов - 97
- загрузка cpu - 0.2
- использованная память - 141mb/1.93gb
- pid процесса занимающего больше всего памяти(`top -o %MEM`) - 659
- pid процесса, занимающего больше всего процессорного времени(`top -o %CPU`) - 550
#### Работа с командой `htop`
- Сортировка по PID
![pid_фильтр](screenshot/htop_pid_filter.png)
- Сортировка по PERCENT_CPU
![percent_cpu_фильтр](screenshot/htop_percent_cpu_filter.png)
- Сортировка по PERCENT_MEM
![percent_mem_фильтр](screenshot/htop_percent_mem_filter.png)
- Сортировка по TIME
![time_фильтр](screenshot/htop_time_filter.png)
- Сортировка по sshd
![sshd_фильтр](screenshot/htop_ssh_filter.png)
- Поиск syslog
![поиск_syslog](screenshot/htop_search_syslog.png)
- Добавление отображения clock, hostname, uptime
![добавление_clock_hostname](screenshot/htop_add_clock+hostname.png)
****

## Часть 10. Использование утилиты fdisk
#### Запуск утилиты
- Ввод команды `sudo fdisk -l`
![запуск_утилиты_fdisk](screenshot/run_fdisk.png)
#### О диске
- Имя - **VBOX HARDISK**
- Размер - **25 Gb**
- Кол-во секторов - **52428800**
- Размер swap - **2 Gb**
****

## Часть 11. Использование утилиты df
#### Простой `df`
- Ввод команды `df`
![df](screenshot/df_check.png)
- Размер раздела - **11758760k**
- Размер занятого пространства - **4910688k**
- Размер свободного пространства - **6228964k**
- Процент использования - **45%**
#### `df` с `-Th`
- Ввод команды `df -Th`
![df -Th](screenshot/df-Th_check.png)
- Размер раздела - **12.7Gb**
- Размер занятого пространства - **4.7Gb**
- Размер свободного пространства - **6Gb**
- Процент использования - **45%**
****

## Часть 12. Использование утилиты du
- Ввод команды `du`
![du_check](screenshot/du_check.png)
- Ввод команды `sudo du -sh /home /var/log /var`
![du_check home var/log var](screenshot/du_:home_:var:log_:var_check.png)
- Ввод команды `sudo du -sh /var/log/*`
![du_check var/log/*](screenshot/du_:var:log*_check.png)
****

## Часть 13. Установка и использование утилиты ncdu
#### Установка ncdu
- Ввод команды `sudo apt install ncdu`
![ncdu install](screenshot/ncdu_install.png)
#### Вывод размеров папок /home /var /var/log
- Ввод команды `sudo ncdu /home`
![ncdu home](screenshot/ncdu_home.png)
- Ввод команды `sudo ncdu /var`
![ncdu var](screenshot/ncdu_var.png)
- Ввод команды `sudo ncdu /var/log`
![ncadu var/log](screenshot/ncdu_var::log.png)
****

## Часть 14. Работа с системными журналами
- Ввод команд `sudo vim /var/log/dmesg`, `sudo vim /var/log/syslog`, `sudo vim /var/log/auth.log`
- Время авторизации - 00:09:36
- Имя пользователя - nickshar
- Метод входа в систему - sudo
- Перезапуск системы SSHD `sudo systemctl restart sshd.service`
![check ssh restart](screenshot/check_shh_restart.png)
****

## Часть 15. Использование планировщика заданий CRON
- Добвить задачу `sudo crontab -e`
![add new line](screenshot/add_to_cron_uptime.png)
- Проверка в логах на изменения `sudo vim /var/log/syslog`
![check cron logs](screenshot/check_cron_logs.png)
- Удаление всех задач `sudo crontab -r`
- Проверка на наличие задач `sudo crontab -e`
![check final cron ver](screenshot/last_check_cron.png)
****