Завдання 1. Ієрархія каталогів Linux (1 бал)
Перейди в кореневий каталог / і покажи вміст;
**cd /
ls -la**
Перейди в /etc і покажи вміст;
**cd /etc
ls -la**
Перейди у каталог /home і покажи список користувачів;
**cd /home
ls**


Завдання 2. Файли, каталоги та посилання (2 бали)
Створи новий каталог у домашньому каталозі 
**mkdir -p ~/lab2**
Створи всередині файл 
**echo 'test content' > ~/lab2/file.txt**
Скопіюй файл у нове ім’я 
**cp ~/lab2/file.txt ~/lab2/file_copy.txt**
Перейменуй копію 
**mv ~/lab2/file_copy.txt ~/lab2/file_renamed.txt**
Створи жорстке посилання 
**ln ~/lab2/file.txt ~/lab2/file_hardlink.txt**
Створи символічне посилання 
**ln -s ~/lab2/file.txt ~/lab2/file_symlink.txt**
Знайди файл по імені
**find ~/lab2 -name 'file.txt'**

Завдання 3. Права доступу (1 бал)
Переглянь права файлу, який ти створив 
**ls -l ~/lab2/file.txt**
Результат:
**-rw-r--r-- 2 root root 13 May 26 13:13 /home/test/lab2/file.txt**
Надай файлу права тільки на читання 
**chmod 444 ~/lab2/file.txt**
Надай власнику право на запис 
**chmod u+w ~/lab2/file.txt**
Переглянь значення umask 
**022**
Встанови нове значення, наприклад 022 
**umask 022** 


Завдання 4. Користувачі (1 бал)
Створи нового користувача 
**useradd -m student2**
Додай його до sudo-групи 
**usermod -aG sudo student2**
Перевір, що користувач існує 
**id student2** 
Result: 

**33(_appstore),100(_lpoperator),204(_developer),250(_analyticsusers),395(com.apple.access_ftp),398(com.apple.access_screensharing),399(com.apple.access_ssh),400(com.apple.access_remote_ae)**


