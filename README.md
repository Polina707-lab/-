# Лабораторная работа №3  
## Работа с базой данных SQLite на языке C

### Автор
Шамрук Полина Александровна  
Группа: 11

---

# Описание проекта

В рамках лабораторной работы изучены примеры работы с базой данных **SQLite** с использованием языка **C**.

Были реализованы примеры из следующих источников:

- http://www.tutorialspoint.com/sqlite/sqlite_c_cpp.htm
- http://zetcode.com/db/sqlitec/

Примеры демонстрируют:

- подключение к базе данных SQLite
- создание таблиц
- выполнение SQL-запросов (INSERT, SELECT, UPDATE, DELETE)
- параметризованные запросы
- работу с BLOB (вставка и чтение изображений)
- получение метаданных базы данных
- режим autocommit
- транзакции

Все программы компилируются и запускаются из консоли.

---

## Структура репозитория

```text
.
├── examples
│   ├── example1_gr11_ShamrukPolina.c
│   ├── example2_gr11_ShamrukPolina.c
│   ├── example3_gr11_ShamrukPolina.c
│   ├── example4_gr11_ShamrukPolina.c
│   ├── example5_gr11_ShamrukPolina.c
│   ├── example6_gr11_ShamrukPolina.c
│   ├── example7_gr11_ShamrukPolina.c
│   ├── example8_gr11_ShamrukPolina.c
│   ├── example9_gr11_ShamrukPolina.c
│   ├── example10_gr11_ShamrukPolina.c
│   ├── example11_gr11_ShamrukPolina.c
│   ├── example12_gr11_ShamrukPolina.c
│   ├── example13_gr11_ShamrukPolina.c
│   ├── example14_gr11_ShamrukPolina.c
│   ├── example15_gr11_ShamrukPolina.c
│   └── EXAMPLES.md
└── README.md
```

---

# Ветки репозитория

## main
Основная ветка репозитория.

Содержит:

- итоговую структуру проекта
- папку `examples`
- файл `README.md`
- файл `EXAMPLES.md`

---

## examples
Ветка содержит реализацию всех примеров работы с SQLite на языке C.

В этой ветке находятся:

- программы с примерами SQL-запросов
- примеры параметризованных запросов
- примеры работы с изображениями (BLOB)
- примеры получения метаданных
- примеры работы с режимом autocommit
- примеры использования транзакций

---

# Компиляция программ

Для компиляции используется библиотека **SQLite3**.

Пример компиляции:

```bash
clang example1_gr11_ShamrukPolina.c -lsqlite3
