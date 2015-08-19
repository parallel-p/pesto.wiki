# Структура внешней БД pesto

База данных хранится в mysql.

## sis_most_popular_next_problems_recommendations

* id
* contest_id (id контеста в тестирующей системе)
* problem_id (id задачи в контесте)
* recommended_contest_id(id контеста рекомендованной задачи)
* recommended_problem_id(id в контесте рекомендованной задачи)

## sis_hint

* id
* contest_id (id контеста в тестирующей системе)
* problem_id (id задачи в контесте)
* lang_id (id языка, пока не используется)
* test_signature (сигнатура тестов, например, "OKOKWAOKOK")
* comment (текст подсказки)