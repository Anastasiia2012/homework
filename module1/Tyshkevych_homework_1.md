# Homework 1

## Завдання 1. Базові команди

### 1. Показати вміст домашнього каталогу
```bash
ls ~
```
Tyshkevych GoIT			packages.txt
VirtualBox VMs			projects


### 2. Перейти у каталог Downloads і показати його вміст
```bash
cd ~/Downloads
ls
```
sample (1).csv
sample (1).xml
sample.csv
sample.xml

### 3. Створити порожній файл (без touch)
```bash
> empty.txt
```

### 4. Переглянути вміст файлу
```bash
cat empty.txt
```

### 5. Перейти у домашній каталог абсолютним шляхом
```bash
cd /home/$USER
```

### 6. Перейти у домашній каталог відносним шляхом
```bash
cd ~
```

---

## Завдання 2. Робота з документацією

### Виконані команди
```bash
man ls
Unknown locale, assuming C

LS(1)                                                                                                        General Commands Manual                                                                                                        LS(1)

NAME
     ls – list directory contents


help cd
zsh: command not found: help


man cat

Unknown locale, assuming C

CAT(1)                                                                                                       General Commands Manual                                                                                                       CAT(1)

NAME
     cat – concatenate and print files

man man

Unknown locale, assuming C

MAN(1)                                                                                                       General Commands Manual                                                                                                       MAN(1)

NAME
     man, apropos, whatis – display online manual documentation pages

cp --help
cp: illegal option -- -
usage: cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file target_file
       cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file ... target_directory

mv --help

usage: mv [-f | -i | -n] [-hv] source target
       mv [-f | -i | -n] [-v] source ... directory
```

### Відповіді на питання

**1. Який ключ ls показує приховані файли?**  
Ключ:  
```bash
ls -a
```

**2. Який ключ у cat нумерує рядки?**  
Ключ:  
```bash
cat -n
```

**3. Чим відрізняються man і --help?**  

- `man` відкриває повну документацію команди (детальний опис, всі опції, приклади).
- `--help` показує коротку довідку прямо в терміналі (основні ключі та синтаксис).

---

## Завдання 3. Міні-сценарій

```bash
# 1. Перейти в каталог Documents
cd ~/Documents

# 2. Створити файл
echo "Hello Linux" > test.txt

# 3. Переглянути список файлів
ls

# 4. Перейти в інше місце
cd ~

# 5. Повернутись назад
cd -

# 6. Переглянути документацію
man ls
```
