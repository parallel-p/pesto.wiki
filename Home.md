
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN" "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Pesto</title>
<meta http-equiv="content-type" content="text/html; charset=utf-8" />
<style>
body { font:80% Verdana,Tahoma,Arial,sans-serif; }
h1, h2, h3, h4 {  font-family: "Trebuchet MS",Georgia,"Times New Roman",serif; }
ul.toc { padding: 4px; margin-left: 0; }
ul.toc li { list-style-type:none; }
ul.toc li.heading2 { margin-left: 1em; }
ul.toc li.heading3 { margin-left: 2em; }
a.wiki-anchor { display: none; margin-left: 6px; text-decoration: none; }
a.wiki-anchor:hover { color: #aaa !important; text-decoration: none; }
h1:hover a.wiki-anchor, h2:hover a.wiki-anchor, h3:hover a.wiki-anchor { display: inline; color: #ddd; }
</style>
</head>
<body>

<strong>Index by title</strong>
<ul>
    <li><a href="#Visitor">Visitor</a></li>
    <li><a href="#Wiki">Wiki</a></li>
    <li><a href="#Модель_данных">Модель данных</a></li>
    <li><a href="#Подклассы_ShardingVisitor">Подклассы ShardingVisitor</a></li>
    <li><a href="#Статистики">Статистики</a></li>
    <li><a href="#Структура_внутренней_БД">Структура внутренней БД</a></li>
</ul>

<hr />
<a name="Visitor" />
<a name="Visitor_Visitor"></a>
<h1 >Visitor<a href="#Visitor_Visitor" class="wiki-anchor">&para;</a></h1>


	<p><strong>Visitor</strong> &mdash; класс, получающий на вход сабмиты по-одному и выполняющий с ними некоторые действия, такие как фильтрация, подсчет статистики, передача другим визиторам и т. д.</p>


	<p><code>Visitor.visit(submit)</code> получает сабмит и обрабатывает его требуемым образом.<br /><code>Visitor.get_stat_data()</code> возвращает резутьтаты работы (например, подсчитанную статистику) во внутреннем представлении, таком как словарь или список.<br /><code>Visitor.pretty_print()</code> возвращает результаты работы в читаемом виде.</p>


	<p>Метод <code>visit</code> вызывается из функции, читающей сабмиты из внешней базы данных. В текущей реализации это ejudge_parse.</p>


	<p><strong>CompositorVisitor</strong> умеет объединять несколько визиторов и при получении сабмита передавать его каждому из них. Для создания необходимо передать визиторы ему в конструктор.</p>


	<p><strong>ShardingVisitor</strong> распределяет сабмиты между несколькими визиторами на основе некоторого ключа, например, для подсчета статистики отдельно по разным задачам. При этом для обработки сабмитов по каждой задаче используется отдельный экземпляр визитора, считающего нужную статистику. ShardingVisitor динамически создает новые визиторы, если ему передается сабмит с ключом, не встреченным ранее. В конструктор экземпляру класса ShardingVisitor передается подкласс VisitorFactory, который отвечает за создание новых визиторов.<br /><a class="wiki-page" href="#Подклассы_ShardingVisitor">Подклассы ShardingVisitor</a></p>


	<p><code>ShardingVisitor.build_key(submit)</code> возвращает ключ, на основе которого сабмит будет передан визитору, созданному для этого ключа. Этот метод должен переопределяться в подклассах.</p>


	<p><strong>VisitorFactory</strong> имеет один статический метод <code>create</code>, принимающий ключ из ShardingVisitor и возвращающий некоторый Visitor.</p>
<hr />
<a name="Wiki" />
<a name="Wiki_Документация"></a>
<h1 >Документация<a href="#Wiki_Документация" class="wiki-anchor">&para;</a></h1>


	<p><a class="wiki-page" href="#Модель_данных">Модель данных</a><br /><a class="wiki-page" href="#Visitor">Visitor</a><br /><a class="wiki-page" href="#Статистики">Статистики</a><br /><a class="wiki-page" href="#Структура_внутренней_БД">Структура внутренней БД</a></p>


	<a name="Wiki_Список-используемых-внешних-библиотек"></a>
<h1 >Список используемых внешних библиотек<a href="#Wiki_Список-используемых-внешних-библиотек" class="wiki-anchor">&para;</a></h1>


	<p>coverage (только для development) - покрытие тестами</p>


	<a name="Wiki_Ответственные-за-различные-направления"></a>
<h1 >Ответственные за различные направления<a href="#Wiki_Ответственные-за-различные-направления" class="wiki-anchor">&para;</a></h1>


	<p>Универсальный Walker - Андрей Ткачев<br />Подсказки при неправильном решении - Денис Калиночкин<br />Поиск одинаковых тестов - Иван Крючков<br />Класс Problem - Артем Козинцев<br />Конфиг tool.py - Дмитрий Строков<br />Вывод EqMatrix - Федор Чухарев<br />Генеалогическое дерево задач ЛКШ - Путилин Михаил</p>


	<a name="Wiki_Ссылки"></a>
<h1 >Ссылки<a href="#Wiki_Ссылки" class="wiki-anchor">&para;</a></h1>


	<p><a href="http://sqlitebrowser.org/" class="external">sqlite GUI клиент</a><br /><a href="https://github.com/gurovic/pesto/" class="external">репозиторий проекта на github</a></p>
<hr />
<a name="Модель_данных" />
<a name="Модель_данных_Модель-данных"></a>
<h1 >Модель данных<a href="#Модель_данных_Модель-данных" class="wiki-anchor">&para;</a></h1>


	<a name="Модель_данных_Submit"></a>
<h2 >Submit<a href="#Модель_данных_Submit" class="wiki-anchor">&para;</a></h2>


	<ul>
	<li>submit_id &mdash; номер сабмита (посылки) в контесте</li>
		<li>problem_id &mdash; идентификатор задачи (tuple из номера контеста и номера задачи в контесте)</li>
		<li>user_id &mdash; идентификатор пользователя, сделавшего сабмит</li>
		<li>lang_id &mdash; идентификатор языка</li>
		<li>runs &mdash; массив результатов запуска сабмита (экземпляров класса Run) на всех тестах </li>
		<li>outcome &mdash; финальный вердикт по сабмиту ("OK", "WA" и т. д.)</li>
		<li>scoring &mdash; система, по которой оценивался сабмит ("ACM", "kirov" и др.)</li>
	</ul>


	<a name="Модель_данных_Run"></a>
<h2 >Run<a href="#Модель_данных_Run" class="wiki-anchor">&para;</a></h2>


	<ul>
	<li>problem_id &mdash; идентификатор задачи (tuple из номера контеста и номера задачи в контесте)</li>
		<li>submit_id &mdash; номер сабмита в контесте</li>
		<li>case_id &mdash; номер теста, на котором был выполнен запуск</li>
		<li>real_time &mdash; фактическое время работы на тесте</li>
		<li>time &mdash; процессорное время работы на тесте</li>
		<li>outcome &mdash; вердикт на данном тесте ("OK", "WA" и т. д.)</li>
	</ul>


	<a name="Модель_данных_Problem"></a>
<h2 >Problem<a href="#Модель_данных_Problem" class="wiki-anchor">&para;</a></h2>


	<ul>
	<li>problem_id &mdash; идентификатор задачи (tuple из номера контеста и номера задачи в контесте)</li>
		<li>name &mdash; внутреннее имя задачи в контесте</li>
		<li>cases &mdash; массив md5-хэшей тестов к задаче</li>
	</ul>
<hr />
<a name="Подклассы_ShardingVisitor" />
<a name="Подклассы_ShardingVisitor_Подклассы-ShardingVisitor"></a>
<h1 >Подклассы ShardingVisitor<a href="#Подклассы_ShardingVisitor_Подклассы-ShardingVisitor" class="wiki-anchor">&para;</a></h1>


	<p><strong>ShardingByProblemVisitor</strong> - Визитор, распределяющий внутренние визиторы по задачам.</p>


	<p><strong>ShardingByContestVisitor</strong> - Визитор, распределяющий внутренние визиторы по контестам.</p>


	<p><strong>ShardingByUserVisitor</strong> - Визитор, распределяющий внутренние визиторы по пользователям.</p>
<hr />
<a name="Статистики" />
<a name="Статистики_Статистики"></a>
<h1 >Статистики<a href="#Статистики_Статистики" class="wiki-anchor">&para;</a></h1>


	<ul>
	<li><strong>count_submits</strong> - Посчёт количества посылок по каждой задаче
	<ul>
	<li><ins>Работает</ins></li>
	</ul>
	</li>
		<li><strong>eq_matrix</strong> - Для каждой пары тестов подсчёт количества посылок, на которых эти тесты получили одинаковый вердикт
	<ul>
	<li><ins>Работает</ins></li>
	</ul>
	</li>
		<li><strong>count_cases</strong> - Подсчёт количества тестов у каждой задачи
	<ul>
	<li><ins>Есть в tool, visitor в работе</ins></li>
	</ul>
	</li>
		<li><strong>same_runs</strong> - Для каждой задачи найти группы эквивалентных тестов
	<ul>
	<li><ins>Не работает, есть в tool</ins></li>
	</ul>
	</li>
		<li><strong>submits_by_signature</strong> - Для каждой задачи, языка и сигнатуры посчитать количество посылок
	<ul>
	<li><ins>Работает</ins></li>
	</ul>
	</li>
		<li><strong>submits_by_tests</strong> - Для каждой задачи и количества тестов, на которых было запущена посылка, посчитать количество посылок
	<ul>
	<li><ins>Работает</ins></li>
	</ul>
	</li>
		<li><strong>gen_pickles</strong> - Сгенерировать бинарное предсталение данных о контесте
	<ul>
	<li><ins>Есть в tool, бинарное представление генерируется некорректно</ins>: для некоторых статистик результаты запуска на xml и на бинарном представлении различаются</li>
	</ul></li>
	</ul>
<hr />
<a name="Структура_внутренней_БД" />
<a name="Структура_внутренней_БД_Структура-внутренней-БД"></a>
<h1 >Структура внутренней БД<a href="#Структура_внутренней_БД_Структура-внутренней-БД" class="wiki-anchor">&para;</a></h1>


	<p>Внутренняя база данных хранится в sqlite. Она содержит 6 таблиц.</p>


	<a name="Структура_внутренней_БД_contests"></a>
<h2 >contests<a href="#Структура_внутренней_БД_contests" class="wiki-anchor">&para;</a></h2>


	<ul>
	<li>id</li>
		<li>contest_id (id контеста в тестирующей системе)</li>
		<li>origin (тестирующая система, из которой взят контест)</li>
		<li>name (название контеста)</li>
		<li>scoring (система оценивания, используемая в контесте)</li>
	</ul>


	<p>Если в контесте использовались различные системы оценивания в разное время, во внутренней базе будет создано несколько контестов.</p>


	<a name="Структура_внутренней_БД_users"></a>
<h2 >users<a href="#Структура_внутренней_БД_users" class="wiki-anchor">&para;</a></h2>


	<ul>
	<li>id</li>
		<li>user_id (id пользователя в тестирующей системе)</li>
		<li>origin</li>
	</ul>


	<a name="Структура_внутренней_БД_problems"></a>
<h2 >problems<a href="#Структура_внутренней_БД_problems" class="wiki-anchor">&para;</a></h2>


	<ul>
	<li>id</li>
		<li>problem_id (id задачи в контесте)</li>
		<li>contest_ref </li>
		<li>name (внутреннее имя задачи)</li>
	</ul>


	<a name="Структура_внутренней_БД_submits"></a>
<h2 >submits<a href="#Структура_внутренней_БД_submits" class="wiki-anchor">&para;</a></h2>


	<ul>
	<li>id</li>
		<li>submit_id (id сабмита в контесте)</li>
		<li>lang_id (id языка в контесте)</li>
		<li>ejudge_id (глобальный id сабмита в ejudge)</li>
		<li>problem_ref</li>
		<li>user_ref</li>
		<li>outcome (вердикт по сабмиту)</li>
		<li>time_stamp (время отправки сабмита)</li>
	</ul>


	<a name="Структура_внутренней_БД_runs"></a>
<h2 >runs<a href="#Структура_внутренней_БД_runs" class="wiki-anchor">&para;</a></h2>


	<ul>
	<li>id</li>
		<li>submit_ref</li>
		<li>case_ref</li>
		<li>realtime (реальное время выполнения на тесте)</li>
		<li>time (процессорное время на тесте)</li>
		<li>outcome (вердикт на тесте)</li>
	</ul>


	<a name="Структура_внутренней_БД_cases"></a>
<h2 >cases<a href="#Структура_внутренней_БД_cases" class="wiki-anchor">&para;</a></h2>


	<ul>
	<li>id</li>
		<li>case_id (номер теста в задаче)</li>
		<li>problem_ref</li>
		<li>io_hash (md5-хэш входных и выходных данных на тесте)</li>
	</ul>

</body>
</html>
