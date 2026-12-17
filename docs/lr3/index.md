# Завуч школы

Вариант 3. Завуч ведёт списки классов, назначает учителей, составляет расписание и выставляет четвертные оценки.

## Запуск

Проверено с Python 3.14 и PostgreSQL 18. У пользователя PostgreSQL должны быть права на создание учебной базы. Параметры подключения задаются переменными PGHOST, PGPORT, PGUSER и PGPASSWORD.

~~~bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
createdb school
python manage.py migrate
python manage.py createsuperuser
python manage.py shell -c 'from demo import seed; seed()'
python manage.py runserver 127.0.0.1:8300
~~~

[Войти в локальный API](http://127.0.0.1:8300/login/login/?next=/). Для проверки запустить python manage.py test. Для документации запустить mkdocs serve на свободном порту.

## Модель

[ER-диаграмма (PDF)](diagram.pdf)

Term задаёт класс, год начала учебного года и четверть. Enrollment связывает ученика с Term. Assignment указывает предмет и учителя для этого же периода. Lesson добавляет кабинет, день недели и номер урока. При удалении учителя остаются оценки и назначения с пустым полем учителя. При удалении ученика удаляются его зачисления и оценки.

В GradeSerializer проверяются зачисление и назначение. Grade.save заполняет term и subject без участия клиента. В миграции 0002_grade_keys PostgreSQL проверяет пары (enrollment, term) и тройки (assignment, term, subject). Уникальность (enrollment, subject) не даёт выставить две оценки, даже если учителей несколько.

В ответе GET /terms/1/ вложены назначения (один ко многим) и ученики (многие ко многим через Enrollment). Для загрузки связанных записей используется prefetch_related.

[Методы API](api.md) и [практические работы](practices.md)
