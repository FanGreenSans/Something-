<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>План Full-Stack Engineer</title>
<style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #f5f5f5; }
    header { background: #2c3e50; color: white; padding: 15px; text-align: center; }
    table { width: 100%; border-collapse: collapse; margin: 10px 0; }
    th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
    th { background-color: #34495e; color: white; }
    tr:nth-child(even) { background-color: #ecf0f1; }
    tr:hover { background-color: #dcdde1; }
    .status-select { width: 100%; }
    .container { padding: 10px; }
</style>
</head>
<body>
<header>
<h1>План Full-Stack Engineer</h1>
<p>Отслеживай прогресс прямо с телефона</p>
</header>
<div class="container">
<table id="planTable">
<thead>
<tr>
<th>Неделя</th>
<th>Этап</th>
<th>Темы</th>
<th>Действия</th>
<th>Мини-упражнения</th>
<th>Статус</th>
<th>Ссылка на ресурс</th>
</tr>
</thead>
<tbody>
<!-- Данные будут добавлены через JS -->
</tbody>
</table>
</div>
<script>
const planData = [
[0, 'Подготовка', 'Настройка инструментов', 'Установить VSCode, Node.js, Git; создать GitHub аккаунт', 'Создать папку проекта, инициализировать git-репозиторий, сделать первый коммит'],
[1, 'Базовое программирование', 'Переменные, типы данных, условия, циклы', 'Изучить JS базовые типы, if/else, for/while', 'Сумма чисел 1–10, проверить четность числа, таблица умножения'],
[2, 'Базовое программирование', 'Массивы, функции', 'Изучить массивы, методы, функции', 'Сумма элементов массива, функция квадрат числа, фильтрация четных чисел'],
[3, 'Frontend', 'HTML базово', 'Теги, структура, формы', 'Создать страницу с заголовком, параграфом, картинкой; простая форма регистрации'],
[4, 'Frontend', 'CSS базово', 'Селекторы, цвета, Flexbox, Grid', 'Стилизовать страницу, создать адаптивное меню'],
[5, 'Frontend', 'JS для веба', 'DOM, события', 'Кнопка меняет текст, форма с выводом текста, счетчик + и -'],
[6, 'Frontend', 'Мини-проект', 'ToDo List', 'Добавление, удаление, отметка выполненной задачи; разместить на GitHub Pages'],
[7, 'React', 'Основы', 'Установка create-react-app/Vite, JSX, компоненты, props', 'Создать компонент “Приветствие”, список через map'],
[8, 'React', 'State и события', 'useState, обработка событий', 'Счетчик через state, форма ввода с выводом результата'],
[9, 'React', 'React Router, SPA', 'Навигация между страницами', 'SPA “Блог” с двумя страницами'],
[10, 'React', 'TypeScript', 'Типизация props и state', 'Типизировать массив задач и компонент ToDo List'],
[11, 'Backend', 'Node.js основы', 'Скрипты, модули, консоль', 'Скрипт суммирования чисел из аргументов, проверка четности числа'],
[12, 'Backend', 'Express.js', 'Сервер, маршруты, middleware', 'Сервер Hello World, маршруты /home и /about, POST JSON'],
[13, 'Backend', 'Базы данных', 'PostgreSQL/MongoDB, CRUD', 'Таблица tasks, маршруты для задач, сохранить документы в MongoDB'],
[14, 'Backend', 'REST API', 'GET, POST, PUT, DELETE', 'API для ToDo List с CRUD'],
[15, 'Backend', 'Аутентификация', 'bcrypt, JWT', 'Регистрация, логин, маршрут /profile для авторизованных'],
[16, 'Backend', 'Мини-проект', 'Task Manager/Blog', 'Node.js + Express + DB + JWT, тестирование через Postman, деплой на Railway'],
[17, 'Full-Stack', 'Проект', 'React + Node.js + DB', 'CRUD для товаров/постов, авторизация, стилизация'],
[18, 'Full-Stack', 'Продвинутый Frontend', 'Фильтры, поиск, сортировка', 'SPA с динамической загрузкой данных, корзина в магазине'],
[19, 'Full-Stack', 'Деплой', 'Vercel, Railway, Docker, CI/CD', 'Запуск приложения в Docker, настроить CI/CD'],
[20, 'Full-Stack', 'Портфолио', 'README, скриншоты, инструкции', 'Проверка проектов на ошибки, подготовка GitHub'],
[21, 'Алгоритмы', 'Массивы, строки, списки, стеки, очереди', 'Решать базовые задачи', 'Найти максимум, палиндром, стек через массив'],
[22, 'Алгоритмы', 'Hash tables, рекурсия, сортировка', 'Решать задачи', 'Bubble sort, quick sort, подсчет слов в словаре'],
[23, 'System Design', 'Архитектура и интервью', 'REST, CRUD, масштабируемость', 'Нарисовать архитектуру блога/магазина, продумать взаимодействие Frontend + Backend + DB'],
[24, 'Поиск работы', 'LinkedIn, резюме, собеседования', 'Размещение резюме, прохождение собеседований', 'Live coding, вопросы по React, Node.js, SQL']
];const tbody = document.querySelector('#planTable tbody'); planData.forEach(item => { const tr = document.createElement('tr'); item.forEach(val => { const td = document.createElement('td'); td.textContent = val; tr.appendChild(td); }); // Статус const statusTd = document.createElement('td'); const select = document.createElement('select'); select.className = 'status-select'; ['Не начато','В процессе','Сделано'].forEach(s => { const option = document.createElement('option'); option.value = s; option.text = s; select.appendChild(option); }); statusTd.appendChild(select); tr.appendChild(statusTd); // Ссылка const linkTd = document.createElement('td'); const linkInput = document.createElement('input'); linkInput.type = 'url'; linkInput.placeholder = 'Вставьте ссылку'; linkTd.appendChild(linkInput); tr.appendChild(linkTd);

tbody.appendChild(tr);

}); </script>

</body>
</html>