---
marp: true
theme: default
paginate: true
size: 16:9
lang: ru
title: "Подходы к созданию и запуску веб-приложений. Стандартный PHP как инструмент веб-разработки"
author: "Андрей Владимирович Попов"
description: "Frontend и backend, рендеринг веб-страницы, статический и динамический контент, MIME-типы, CGI, mod_php, PHP-FPM, Page Controller и Front Controller, встроенный веб-сервер PHP"
---

<style>
section {
  font-family: "PT Sans", "DejaVu Sans", Arial, sans-serif;
  font-size: 22px;
  line-height: 1.32;
  color: #1f2430;
  background: #ffffff;
  padding: 32px 48px;
}
h1 { font-size: 40px; color: #2d3a5a; }
h2 { font-size: 32px; color: #2d3a5a; border-bottom: 2px solid #d9deef; padding-bottom: 6px; }
h3 { font-size: 25px; color: #3c4a70; }
ul { margin-top: 5px; }
li { margin-bottom: 4px; }
pre { font-size: 15px; line-height: 1.28; background: #f4f6fb; border-radius: 8px; padding: 10px 12px; }
code { font-family: "DejaVu Sans Mono", "JetBrains Mono", Consolas, monospace; }
blockquote { color: #4a5568; border-left: 4px solid #8892b0; padding-left: 14px; font-style: italic; }
img { max-height: 380px; }
.center { text-align: center; }
.cols { display: flex; gap: 24px; align-items: flex-start; }
.cols > div { flex: 1; }
.small { font-size: 18px; color: #4a5568; }
</style>

<!-- _paginate: false -->

# 7. Подходы к созданию и запуску веб-приложений. Стандартный PHP как инструмент веб-разработки

---

## Веб-приложение

<div class="center">

![Веб-приложение](assets-07/image1.png)

</div>

---

<!-- _paginate: false -->

# Frontend

---

## Frontend

<div class="center">

![Frontend](assets-07/image2.png)

</div>

---

## Документ в браузере

<div class="center">

![Документ в браузере](assets-07/image3.png)

</div>

---

## Рендеринг веб-страницы

<div class="center">

![Рендеринг веб-страницы](assets-07/image4.png)

</div>

---

## DOM и стили

<div class="center">

![DOM и стили](assets-07/image5.png)

</div>

---

## JavaScript в браузере

<div class="center">

![JavaScript в браузере](assets-07/image6.png)

</div>

---

<!-- _paginate: false -->

# Backend

---

<!-- _paginate: false -->

# Статический и динамический контент

---

## Статический и динамический контент

Клиент → Веб-сервер → Скрипт

**HTTP-запрос** → **HTTP-ответ**

<div class="center">

![Статический и динамический контент](assets-07/image8.png)

</div>

---

## MIME-типы ресурсов

**MIME-типы (Multipurpose Internet Mail Extensions)** — это стандарт, определяющий, как браузеры и серверы должны обрабатывать различные типы файлов. Они указывают, какой вид данных содержится в файле или передаётся по сети (например, текст, изображение, аудио, видео).

![MIME-типы](assets-07/image9.png)

---

## MIME-типы ресурсов

<div class="center">

![MIME-типы ресурсов](assets-07/image10.png)

</div>

---

## Статический и динамический контент

- **Веб-сервер:** приём HTTP-запроса от клиента, выбор действий на основании своих настроек и типа запрашиваемого ресурса.
- **Веб-сервер:** отдача статики клиенту по HTTP или запуск скрипта и передача ему параметров и тела HTTP-запроса.
- **Скрипт:** получение параметров и тела запроса от сервера, формирование HTTP-ответа, передача его серверу.
- **Веб-сервер:** приём результата от скрипта, передача его по HTTP клиенту с указанием MIME-типа.

---

## Статический и динамический контент

- Сервер настроен на выполнение PHP-скриптов.
- Пришёл GET-запрос к существующему файлу `/1.html`.
- Пришёл GET-запрос к существующему файлу `/2.php`.

**Какие MIME-типы укажет сервер в HTTP-ответах на эти запросы?**

---

<!-- _paginate: false -->

# Механизмы запуска веб-сервером скриптов

---

<!-- _paginate: false -->

# Common Gateway Interface (CGI)

---

## Протокол CGI — запуск внешнего процесса

- Независимость от языка скрипта
- При каждом HTTP-запросе веб-сервер запускает новый процесс — работает медленно

**Исполняемый файл**

<div class="center">

![Протокол CGI](assets-07/image11.png)

</div>

---

## Протокол CGI

Для каждого HTTP-запроса веб-сервер (Apache):

- Устанавливает переменные окружения, связанные с параметрами и заголовками этого запроса (`QUERY_STRING`, `REQUEST_METHOD`, `CONTENT_TYPE`, `CONTENT_LENGTH` и т. д.)
- Помещает тело запроса в поток `stdin`
- Силами операционной системы запускает под своей учётной записью нужный исполняемый файл (может быть бинарным или интерпретируемым).
- Извлекает из `stdout` выполнившегося скрипта строки, формирующие HTTP-ответ.
- Передаёт HTTP-ответ клиенту.

---

## Протокол CGI

**Задачи скрипта:**

- Прочитать переменные окружения, связанные с параметрами и заголовками обрабатываемого HTTP-запроса (`QUERY_STRING`, `REQUEST_METHOD`, `CONTENT_TYPE`, `CONTENT_LENGTH` и т. д.).
- Прочитать тело полученного запроса из потока `stdin`.
- Распарсить Query String и тело запроса.
- Сформировать HTTP-ответ (статус, заголовки, тело ответа в формате HTML) и поместить его в `stdout`.

---

## Протокол CGI

**Задачи скрипта:**

- Прочитать переменные окружения, связанные с параметрами и заголовками обрабатываемого HTTP-запроса (`QUERY_STRING`, `REQUEST_METHOD`, `CONTENT_TYPE`, `CONTENT_LENGTH` и т. д.).
- Прочитать тело полученного запроса из потока `stdin`.
- Распарсить Query String и тело запроса.
- Сформировать HTTP-ответ (статус, заголовки, тело ответа в формате HTML) и поместить его в `stdout`.

**PHP делает черновую работу за нас!**

---

<!-- _paginate: false -->

# Поддержка HTTP в PHP (CGI)

---

## Поддержка HTTP в PHP

![Поддержка HTTP в PHP](assets-07/image13.png)

---

## Поддержка HTTP в PHP — суперглобальные массивы

![Суперглобальные массивы](assets-07/image14.png)

---

## Поддержка HTTP в PHP — суперглобальные массивы

![Суперглобальные массивы](assets-07/image15.png)

---

## Поддержка HTTP в PHP — тело запроса

![Тело запроса](assets-07/image16.png)

---

## Поддержка HTTP в PHP — тело запроса

![Тело запроса](assets-07/image17.png)

---

## Создание тела ответа в PHP

- PHP сам по себе является шаблонизатором — в HTML можно вставлять данные из PHP-кода.
- Явное разделение кода и HTML-блоков.

![Пример PHP-шаблона](assets-07/image18.jpeg)

---

## Альтернативный синтаксис PHP

Фигурные скобки (`{}`) заменяются на ключевые слова вроде `endif;` или `endforeach;`. Это делает код визуально понятнее в шаблонах.

![Альтернативный синтаксис](assets-07/image19.png)

---

## Альтернативный синтаксис PHP

![Альтернативный синтаксис](assets-07/image20.png)

---

<!-- _paginate: false -->

# Запуск PHP как модуля веб-сервера

---

## Интерпретатор PHP — модуль веб-сервера

<div class="cols">
<div>

**Интерпретатор PHP — внешний процесс (CGI):**

Клиент → Веб-сервер → PHP (CLI) → Скрипт `*.php`  
Request → Response

</div>
<div>

**Интерпретатор PHP — модуль веб-сервера (mod_php):**

Клиент → Apache + PHP (mod_php) → Скрипт `*.php`  
Request → Response

</div>
</div>

---

## mod_php vs CGI

![mod_php vs CGI](assets-07/image21.png)

![mod_php vs CGI](assets-07/image22.png)

---

<!-- _paginate: false -->

# Поддержка HTTP в mod_PHP

---

## Поддержка HTTP в mod_php

Суперглобальные массивы `$_SERVER`, `$_GET`, `$_POST`, … в CGI и mod_PHP выглядят одинаково, но формируются по-разному.

![Поддержка HTTP в mod_php](assets-07/image23.png)

---

<!-- _paginate: false -->

# Запуск PHP через PHP-FPM (FastCGI)

---

## Запуск PHP через PHP-FPM (FastCGI)

Клиент → Nginx → PHP-FPM (Process Manager) → пул PHP worker → скрипт `*.php`

**Протокол FastCGI**

Интерпретатор PHP управляется PHP-FPM (FastCGI).

---

## PHP-FPM и FastCGI

![PHP-FPM и FastCGI](assets-07/image24.png)

---

## FastCGI vs CGI vs mod_php

![FastCGI vs CGI vs mod_php](assets-07/image25.png)

![FastCGI vs CGI vs mod_php](assets-07/image26.png)

---

<!-- _paginate: false -->

# Два подхода к архитектуре веб-приложения

---

## Page Controller vs Front Controller

**Page Controller**

- `example.com/home.php`
- `example.com/users.php?action=new`
- `example.com/companies.php?id=2`
- Запросы привязаны к конкретным файлам, каждая страница обрабатывается отдельным скриптом

**Front Controller**

- `example.com/home`
- `example.com/users/new`
- `example.com/companies/2`
- Все запросы обрабатываются единой точкой входа (например, `index.php`)

---

## Page Controller vs Front Controller

<div class="cols">
<div>

**Page Controller**

- Каждый URL соответствует конкретному файлу (например, `/about.php`).
- Общая логика (хедер, футер, подключение к БД) дублируется через `require`/`include`.
- **Простота:** подходит для небольших сайтов с минимумом логики.

</div>
<div>

**Front Controller**

- Все запросы проходят через `index.php`.
- Маршруты определяются в одном месте (например, `routes.php`).
- Легко добавлять общую логику (аутентификация, логирование) в единую точку входа.

</div>
</div>

---

## Настройка маршрутизации в веб-серверах

![Настройка маршрутизации](assets-07/image29.png)

---

## Настройка маршрутизации в веб-серверах

![Настройка маршрутизации](assets-07/image30.png)

---

## Настройка маршрутизации в веб-серверах

![Настройка маршрутизации](assets-07/image31.png)

---

## Настройка маршрутизации в веб-серверах

![Настройка маршрутизации](assets-07/image32.png)

---

<!-- _paginate: false -->

# Локальный сервер, встроенный в PHP

---

## Возможности встроенного веб-сервера

![Возможности встроенного веб-сервера](assets-07/image33.png)

---

## Возможности встроенного веб-сервера

![Возможности встроенного веб-сервера](assets-07/image34.png)

---

## Преимущества встроенного веб-сервера

![Преимущества встроенного веб-сервера](assets-07/image35.png)

**Только для разработки и тестирования!**

---

## Стандартный PHP как инструмент веб-разработки

![Стандартный PHP как инструмент веб-разработки](assets-07/image36.png)

![Стандартный PHP как инструмент веб-разработки](assets-07/image37.png)

---

## Запуск PHP-скриптов из браузера

**С перезагрузкой страницы (с новым или тем же URL):**

- Адресная строка браузера
- Тег `<a>` в HTML-странице
- HTML-формы

**Без перезагрузки страницы (URL остаётся прежним):**

- Асинхронный метод `fetch()` языка JavaScript
