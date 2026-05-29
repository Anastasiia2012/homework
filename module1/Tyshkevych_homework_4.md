Завдання 1. Менеджери пакетів (2 бали)
Онови список пакетів у вашій системі. sudo apt update
Встанови утиліту tree (або htop, якщо її немає). 
**sudo apt install -y tree**
Перевір, чи встановлено пакет, і виведіть його версію. 
**tree --version**
Видали встановлений пакет. 
**sudo apt remove -y tree**

Завдання 2. Керування сервісами через systemctl (2 бали)
Перевір статус сервісу ssh (або cron, або nginx, якщо є). 
**systemctl status cron**
Зупини сервіс та переконайтеся, що він не активний. 
sudo systemctl stop cron
**systemctl status cron**
Запусти сервіс знову. 
**systemctl status cron**
Додай сервіс в автозавантаження (щоб він запускався разом із системою). 
**sudo systemctl enable cron**

Завдання 3. Робота з логами (2 бали)
Перейди в директорію /var/log і виведіть останні 10 рядків файлу syslog (або messages). 
**cd /var/log**
**sudo tail -n 10 syslog**
Використовуй journalctl, щоб переглянути тільки помилки (рівень priority "err") у вашій системі. 
**journalctl -p err -xb**
Знайди у журналах запис про запуск або зупинку сервісу, з яким ви працювали у Завданні 2. 
**journalctl -u cron**

Завдання 4. Створення власного сервісу (4 бали)
Створи простий bash-скрипт у своєму домашньому каталозі, який щосекунди записує поточну дату в текстовий файл. 
**nano ~/date_logger.sh**
#!/bin/bash
while true
do
date >> /home/test/date_output.txt
sleep 1
done

**chmod +x ~/date_logger.sh**
Створи файл конфігурації сервісу /etc/systemd/system/myscript.service. 
 
**sudo nano /etc/systemd/system/myscript.service** 
 
[Unit]
Description=Date Logger Service
After=network.target

[Service]
ExecStart=/home/test/date_logger.sh
Restart=always
User=oai

[Install]
WantedBy=multi-user.target

Налаштуй його так, щоб він запускав ваш скрипт. 
**sudo systemctl daemon-reload
sudo systemctl start myscript.service
sudo systemctl enable myscript.service**

Запусти сервіс, перевірте його статус та переконайтеся, що дані записуються у файл. 
**systemctl status myscript.service 
tail -n 5 /home/test/date_output.txt**



