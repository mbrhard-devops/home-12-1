# Домашнее задание к занятию 12.1 "`Базы данных`" - `Маховский Виктор`

### Инструкция по выполнению домашнего задания

1. Сделайте fork [репозитория c шаблоном решения](https://github.com/netology-code/sys-pattern-homework) к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/gitlab-hw или https://github.com/имя-вашего-репозитория/8-03-hw).
2. Выполните клонирование этого репозитория к себе на ПК с помощью команды `git clone`.
3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
   - впишите вверху название занятия и ваши фамилию и имя;
   - в каждом задании добавьте решение в требуемом виде: текст/код/скриншоты/ссылка;
   - для корректного добавления скриншотов воспользуйтесь инструкцией [«Как вставить скриншот в шаблон с решением»](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md);
   - при оформлении используйте возможности языка разметки md. Коротко об этом можно посмотреть в [инструкции по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md).
4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`).
5. Для проверки домашнего задания преподавателем в личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
6. Любые вопросы задавайте в чате учебной группы и/или в разделе «Вопросы по заданию» в личном кабинете.

---

### Легенда
Заказчик передал вам файл в формате Excel, в котором сформирован отчёт.

На основе этого отчёта нужно выполнить следующие задания.

### Задание 1.
Опишите не менее семи таблиц, из которых состоит база данных. Определите:

какие данные хранятся в этих таблицах,
какой тип данных у столбцов в этих таблицах, если данные хранятся в PostgreSQL.
Начертите схему полученной модели данных. Можете использовать онлайн-редактор: https://app.diagrams.net/

### Этапы реализации:

1. Внимательно изучите предоставленный вам файл с данными и подумайте, как можно сгруппировать данные по смыслу.
2. Разбейте исходный файл на несколько таблиц и определите список столбцов в каждой из них.
3. Для каждого столбца подберите подходящий тип данных из PostgreSQL.
4. Для каждой таблицы определите первичный ключ (PRIMARY KEY).
5. Определите типы связей между таблицами.
6. Начертите схему модели данных. На схеме должны быть чётко отображены:
все таблицы с их названиями,
все столбцы с указанием типов данных,
первичные ключи (они должны быть явно выделены),
линии, показывающие связи между таблицами.
7. Результатом выполнения задания должен стать скриншот получившейся схемы базы данных.

#### ОТВЕТ:

Таблицы:

1. Employees (Сотрудники)
id (PK) — уникальный идентификатор
last_name — Фамилия (50)
first_name — Имя (50)
patronymic — Отчество (50)
position_id (FK) → Positions(id)
department_id (FK) → Departments(id)
hire_date — дата принятия на работу
salary — оклад (DECIMAL)

`Код:`
```
CREATE TABLE Employees (
    id SERIAL PRIMARY KEY,
    last_name VARCHAR(50) NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    patronymic VARCHAR(05),
    position_id INTEGER REFERENCES Positions(id),
    department_id INTEGER REFERENCES Departments(id),
    hire_date DATE NOT NULL,
    salary DECIMAL(10,2) NOT NULL CHECK (salary > 0)
);
```

2. Positions (Должности)
id (PK)
title — название должности

`Код:`
```
CREATE TABLE Positions (
    id SERIAL PRIMARY KEY,
    title VARCHAR(150) NOT NULL UNIQUE
);
```

3. Departments (Подразделения)
id (PK)
name — название подразделения
type_id (FK) → DepartmentTypes(id)
branch_id (FK) → Branches(id)

`Код:`
```
CREATE TABLE Departments (
    id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    type_id INTEGER REFERENCES DepartmentTypes(id),
    branch_id INTEGER REFERENCES Branches(id)
);
```

4. DepartmentTypes (Типы подразделений)
id (PK)
name — название типа

`Код:`
```
CREATE TABLE DepartmentTypes (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);
```


5. Branches (Филиалы)
id (PK)
address — адрес филиала

`Код:`
```
CREATE TABLE Branches (
    id SERIAL PRIMARY KEY,
    address TEXT NOT NULL
);
```

6. Projects (Проекты)
id (PK)
name — название проекта

`Код:`
```
CREATE TABLE Projects (
    id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL UNIQUE
);
```

7. ProjectAssignments (Назначения на проекты)
employee_id (FK) → Employees(id)
project_id (FK) → Projects(id)
assignment_date — дата назначения

`Код:`
```
CREATE TABLE ProjectAssignments (
    employee_id INTEGER REFERENCES Employees(id),
    project_id INTEGER REFERENCES Projects(id),
    assignment_date DATE DEFAULT CURRENT_DATE,
    PRIMARY KEY (employee_id, project_id)
);
```

![Elasticsearch](img/HW-11-3-01.png)

---

