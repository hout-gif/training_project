## Задание 3. Составить баг-репорт
- Найди дефект на ресурсе https://www.saucedemo.com/ (на странице авторизации или после авторизации).
- Составь баг-репорт на найденный дефек.


# ОТВЕТ

#### Баг-репорт (Bug Report) в тестировании — это документ, который фиксирует данные об ошибке в программном обеспечении. Он содержит описание дефекта, условия его воспроизведения и ожидаемое поведение системы.<br>Цель баг-репорта — передать информацию о проблемах разработчикам и помочь контролировать процесс их исправления. 

## Баг-репорт №1


<table border="2">
  <tr>
   <td><b>Заголовок</b></td><td>Товар не  добавляется в корзину</td>
   </tr>
   <tr>
   <td><b>Описание</b></td><td>При нажатии на кнопку "Add to cart"  товар "Sauce Labs Bolt T-Shirt" не добавляется в корзину.</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
   <tr>
   <td colspan="2"><b>Шаги</b></td>
   </tr>
   <tr>
   <td><b>1.</b></td><td>Зайти на сайт <a href="https://www.saucedemo.com/">https://www.saucedemo.com/</a> под логином: "error_user"</td>
   </tr>
   <tr>
   <td><b>2.</b></td><td>Нажать на кноапку "Add to cart" товара "Sauce Labs Bolt T-Shirt"</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
   <tr>
   <td><b>Ожидаемый результат</b></td><td>Товар должен добавиться в корзину</td>
   </tr>
   <tr>
   <td><b>Фактический результат</b></td><td>Сайт не реагирует на нажатие кнопки. Ни чего не происходит.</td>
   </tr>
   <tr>
   <td><b>Видео</b></td><td><img src="img/bug_1.gif" alt="bug_1"></td>
   </tr>
    <tr>
   <td colspan="2"><b></b></td>
   </tr>
    <tr>
   <td colspan="2"><b>Информация о системе</b></td>
   </tr>
   <tr>
   <td><b>Операционная система</b></td><td>Kubuntu 24.04.0 2024.10.11 LTS</td>
   </tr>
   <tr>
   <td><b>Браузер и его версия</b></td><td>Google Chrome Version 127.0.6533.99 (Official Build) (64-bit)</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
    <tr>
   <td><b>Серьезность</b></td><td>Высокая</td>
   </tr>
   <tr>
   <td><b>Приоритет</b></td><td>Высокий</td>
   </tr>
   <tr>
</table>

 ## Баг-репорт №2


<table border="2">
  <tr>
   <td><b>Заголовок</b></td><td>Фоторгафии не соответствует описанию  товара</td>
   </tr>
   <tr>
   <td><b>Описание</b></td><td>На главной странице пользователя одна фотография для всех карточек товаров</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
   <tr>
   <td colspan="2"><b>Шаги</b></td>
   </tr>
   <td><b>1.</b></td><td>Зайти на сайт <a href="https://www.saucedemo.com/">https://www.saucedemo.com/</a> под логином: "problem_user"</td>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
   <tr>
   <td><b>Ожидаемый результат</b></td><td>Для каждой карточки товара должна быть своя фотография.</td>
   </tr>
   <tr>
   <td><b>Фактический результат</b></td><td>Во всех карточах одна фоторгафия несоответствующая тематике сайта</td>
   </tr>
   <tr>
   <td><b>Скрин</b></td><td><img src="img/bug_2.png" alt="bug_2"></td>
   </tr>
    <tr>
   <td colspan="2"><b></b></td>
   </tr>
    <tr>
   <td colspan="2"><b>Информация о системе</b></td>
   </tr>
   <tr>
   <td><b>Операционная система</b></td><td>Kubuntu 24.04.0 2024.10.11 LTS</td>
   </tr>
   <tr>
   <td><b>Браузер и его версия</b></td><td>Google Chrome Version 127.0.6533.99 (Official Build) (64-bit)</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
    <tr>
   <td><b>Серьезность</b></td><td>Высокая</td>
   </tr>
   <tr>
   <td><b>Приоритет</b></td><td>Высокий</td>
   </tr>
   <tr>
</table>

 ## Баг-репорт №3


<table border="2">
  <tr>
   <td><b>Заголовок</b></td><td>Ссылка на товар ведет на неверную страницу</td>
   </tr>
   <tr>
   <td><b>Описание</b></td><td>На главной странице пользователя ссылка на карточке "Sauce Labs Backpack" ведет на страницу  с "Sauce Labs Fleece Jacket"</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
   <tr>
   <td colspan="2"><b>Шаги</b></td>
   </tr>
   <tr>
   <td><b>1.</b></td><td>Зайти на сайт <a href="https://www.saucedemo.com/">https://www.saucedemo.com/</a> под логином: "problem_user"</td>
   </tr>
    <tr>
   <td><b>2.</b></td><td>Кликинуть на ссылку "Sauce Labs Backpack" </td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
   <tr>
   <td><b>Ожидаемый результат</b></td><td>Должна загрузиться страница с подробным описанием "Sauce Labs Backpack"</td>
   </tr>
   <tr>
   <td><b>Фактический результат</b></td><td>Загружается страница с информацией о "Sauce Labs Fleece Jacket"</td>
   </tr>
   <tr>
   <td><b>Видео</b></td><td><img src="img/bug_3.gif" alt="bug_3"></td>
   </tr>
    <tr>
   <td colspan="2"><b></b></td>
   </tr>
    <tr>
   <td colspan="2"><b>Информация о системе</b></td>
   </tr>
   <tr>
   <td><b>Операционная система</b></td><td>Kubuntu 24.04.0 2024.10.11 LTS</td>
   </tr>
   <tr>
   <td><b>Браузер и его версия</b></td><td>Google Chrome Version 127.0.6533.99 (Official Build) (64-bit)</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
    <tr>
   <td><b>Серьезность</b></td><td>Высокая</td>
   </tr>
   <tr>
   <td><b>Приоритет</b></td><td>Высокий</td>
   </tr>
   <tr>
</table>

## Баг-репорт №4


<table border="2">
  <tr>
   <td><b>Заголовок</b></td><td>Не работает сортировка по цене</td>
   </tr>
   <tr>
   <td><b>Описание</b></td><td>При попытке отсортировать товары от наименьшей цены к наибольшей сортировка происходит некорректно</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
   <tr>
   <td colspan="2"><b>Шаги</b></td>
   </tr>
   <tr>
   <td><b>1.</b></td><td>Зайти на сайт <a href="https://www.saucedemo.com/">https://www.saucedemo.com/</a> под логином: "visual_user"</td>
   </tr>
    <tr>
   <td><b>2.</b></td><td>Выбрать вариант сортировки Price (low to high )</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
   <tr>
   <td><b>Ожидаемый результат</b></td><td>Товары должны отсортироваться по цене от наименьшей к наибольшей</td>
   </tr>
   <tr>
   <td><b>Фактический результат</b></td><td>Товары сортируются случайным образом</td>
   </tr>
   <tr>
   <td><b>Видео</b></td><td><img src="img/bug_4.gif" alt="bug_4"></td>
   </tr>
    <tr>
   <td colspan="2"><b></b></td>
   </tr>
    <tr>
   <td colspan="2"><b>Информация о системе</b></td>
   </tr>
   <tr>
   <td><b>Операционная система</b></td><td>Windows 11 Version 24H2 (Build 26100.4351)</td>
   </tr>
   <tr>
   <td><b>Браузер и его версия</b></td><td>Yandex	136.0.7103.2370 (64-разрядная версия)</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
    <tr>
   <td><b>Серьезность</b></td><td>Средняя</td>
   </tr>
   <tr>
   <td><b>Приоритет</b></td><td>Средний</td>
   </tr>
   <tr>
</table>

  ## Баг-репорт №5


<table border="2">
  <tr>
   <td><b>Заголовок</b></td><td>В описании товара присутствуют элементы кода.</td>
   </tr>
   <tr>
   <td><b>Описание</b></td><td>В описании товара "Sauce Labs Backpack" присутствует строка "carry.allTheThings()" которая не является элементом описания товара, а является, скорее всего, элементом разработческого кода.</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
   <tr>
   <td colspan="2"><b>Шаги</b></td>
   </tr>
   <td><b>1.</b></td><td>Зайти на сайт <a href="https://www.saucedemo.com/">https://www.saucedemo.com/</a> под логином: "standard_user"</td>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
   <tr>
   <td><b>Ожидаемый результат</b></td><td>Катрочка товара "Sauce Labs Backpack" должна содержать описание товара.</td>
   </tr>
   <tr>
   <td><b>Фактический результат</b></td><td>В карточке товара "Sauce Labs Backpack" присутствуют лишние элементы не относящиеся к описанию тоавра.</td>
   </tr>
   <tr>
   <td><b>Скрин</b></td><td><img src="img/bug_5.png" alt="bug_5"></td>
   </tr>
    <tr>
   <td colspan="2"><b></b></td>
   </tr>
    <tr>
   <td colspan="2"><b>Информация о системе</b></td>
   </tr>
   <tr>
   <td><b>Операционная система</b></td><td>Windows 11 Version 24H2 (Build 26100.4351)</td>
   </tr>
   <tr>
   <td><b>Браузер и его версия</b></td><td>Yandex	136.0.7103.2370 (64-разрядная версия)</td>
   </tr>
   <tr>
   <td colspan="2"><b></b></td>
   </tr>
    <tr>
   <td><b>Серьезность</b></td><td>Низкая</td>
   </tr>
   <tr>
   <td><b>Приоритет</b></td><td>Высокий</td>
   </tr>
   <tr>
</table>