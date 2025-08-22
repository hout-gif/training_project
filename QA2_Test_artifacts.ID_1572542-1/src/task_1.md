# ЗАДАНИЕ

- Составить тест-кейс
Перейди на сайт https://www.saucedemo.com/ и составь тест-кейс на позитивную проверку авторизации (валидный логин и пароль).
- Составь тест-кейс на негативную проверку (тут не ограничиваем твою фантазию авторизацией. Можно проверить UI (интерфейс), поля ввода, работу подсказок при неправильных действиях пользователя и т. д.).



# ОТВЕТ

#### Тест-кейс (Test Case) в тестировании программного обеспечения — это структурированное описание действий, необходимых для проверки конкретной функциональности или сценария работы приложения. Цель — проверить, соответствует ли программный продукт заявленным требованиям и работает ли он корректно в различных ситуациях.

## Тест-кейс №1. Позитивная проверка.

<table border="2">
  <tr>
   <td><b>ID кейса</b></td><td colspan="3">001</td>
  </tr>
    <tr>
   <td><b>Заголовок</b></td><td colspan="3">Авторизация пользователя с корректными учетными данными</td>
  </tr>
 <tr>
  <td><b>Предусловие</b></td><td colspan="3">Пользователь открыл страницу авторизации: <a href="https://www.saucedemo.com/">https://www.saucedemo.com/</a></td>
</tr>
<tr>
  <td colspan="4"></td>
</tr>
  <tr>
    <td><b>Шаг</b></td><td><b>Ожидаемый результат</b></td><td><b>Фактически результат</b></td><td><b>Статус</b></td>
  </tr>
  <tr>
    <td>1. Ввести корректный логин: standard_user</td><td>В поле "Username" появился логин</td><td>В поле "Username" появился "standard_user"</td><td align="center">✅</td>
  </tr>
  <tr>
    <td>2. Ввести корректный пароль: secret_sauce</td><td>В поле "Password" появились знаки "*"</td><td>Поле "Password" заполнилось символами "************"</td><td align="center">✅</td>
  </tr>
  <tr>
    <td>3. Нажать кнопку "Login"</td><td>Пользователь перенаправлен на главную страницу</td><td>Открылась страница с товарами</td><td align="center">✅</td>
  </tr>
 <tr>
  <td colspan="4"></td>
</tr>
   <tr>
   <td><b>Постусловие</b></td><td colspan="3">Выйти из аккаунта</td>
  </tr>
</table>


## Тест-кейс №2. Негативная проверка.


<table border="2">
  <tr>
   <td><b>ID кейса</b></td><td colspan="3">002</td>
  </tr>
  <tr>
   <td><b>Заголовок</b></td><td colspan="3">Авторизация пользователя с корректным логином и пустым полем "Password"</td>
  </tr>
 <tr>
  <td><b>Предусловие</b></td><td colspan="3">Пользователь открыл страницу авторизации: <a href="https://www.saucedemo.com/">https://www.saucedemo.com/</a></td>
</tr>
<tr>
  <td colspan="4"></td>
</tr>
  <tr>
    <td><b>Шаг</b></td><td><b>Ожидаемый результат</b></td><td><b>Фактически результат</b></td><td><b>Статус</b></td>
  </tr>
  <tr>
    <td>1. Ввести корректный логин: standard_user</td><td>В поле "Username" появился логин</td><td>В поле "Username" появился "standard_user"</td><td align="center">✅</td>
  </tr>
  <tr>
    <td>2. Оставить поле "Password" пустым</td><td>В поле "Password" нет ни каких символов</td><td>Поле "Password" пустое</td><td align="center">✅</td>
  </tr>
  <tr>
    <td>3. Нажать кнопку "Login"</td><td>Появилось сообщение об ошибке. Вход не выполнен.</td><td>Появилось предупреждение: "Epic sadface: Password is required". Вход не выполнен.</td><td align="center">✅</td>
  </tr>
 <tr>
  <td colspan="4"></td>
</tr>
   <tr>
   <td><b>Постусловие</b></td><td colspan="3">Обновить страницу</td>
  </tr>
</table>

## Тест-кейс №3. Негативная проверка.


<table border="2">
  <tr>
   <td><b>ID кейса</b></td><td colspan="3">003</td>
  </tr>
    <tr>
   <td><b>Заголовок</b></td><td colspan="3">Авторизация пользователя с пустыми полями "Username" и "Password"</td>
  </tr>
 <tr>
  <td><b>Предусловие</b></td><td colspan="3">Пользователь открыл страницу авторизации: <a href="https://www.saucedemo.com/">https://www.saucedemo.com/</a></td>
</tr>
<tr>
  <td colspan="4"></td>
</tr>
  <tr>
    <td><b>Шаг</b></td><td><b>Ожидаемый результат</b></td><td><b>Фактически результат</b></td><td><b>Статус</b></td>
  </tr>
  <tr>
    <td>1. Оставить поле "Username" пустым</td><td>В поле "Username" нет ни каких символов</td><td>Поле "Username" пустое</td><td align="center">✅</td>
  </tr>
  <tr>
    <td>2. Оставить поле "Password" пустым</td><td>В поле "Password" нет ни каких символов</td><td>Поле "Password" пустое</td><td align="center">✅</td>
  </tr>
  <tr>
    <td>3. Нажать кнопку "Login"</td><td>Появилось сообщение об ошибке. Вход не выполнен.</td><td>Появилось предупреждение: "Epic sadface: Username is required". Вход не выполнен.</td><td align="center">✅</td>
  </tr>
 <tr>
  <td colspan="4"></td>
</tr>
   <tr>
   <td><b>Постусловие</b></td><td colspan="3">Обновить страницу</td>
  </tr>
</table>

 ## Тест-кейс №4. Негативная проверка.


<table border="2">
  <tr>
   <td><b>ID кейса</b></td><td colspan="3">004</td>
  </tr>
    <tr>
   <td><b>Заголовок</b></td><td colspan="3">Авторизация пользователя с корректным логином и неверным паролем</td>
  </tr>
 <tr>
  <td><b>Предусловие</b></td><td colspan="3">Пользователь открыл страницу авторизации: <a href="https://www.saucedemo.com/">https://www.saucedemo.com/</a></td>
</tr>
<tr>
  <td colspan="4"></td>
</tr>
  <tr>
    <td><b>Шаг</b></td><td><b>Ожидаемый результат</b></td><td><b>Фактически результат</b></td><td><b>Статус</b></td>
  </tr>
  <tr>
    <td>1. Ввести корректный логин: standard_user</td><td>В поле "Username" появился логин</td><td>В поле "Username" появился "standard_user"</td><td align="center">✅</td>
  </tr>
  <tr>
    <td>2. Вести в поле "Password" 123</td><td>В поле "Password" появились символы</td><td> Поле "Password" заполнилось символами "***"</td><td align="center">✅</td>
  </tr>
  <tr>
    <td>3. Нажать кнопку "Login"</td><td>Появилось сообщение об ошибке. Вход не выполнен.</td><td>Появилось предупреждение: "Epic sadface: Username and password do not match any user in this service". Вход не выполнен.</td><td align="center">✅</td>
  </tr>
 <tr>
  <td colspan="4"></td>
</tr>
   <tr>
   <td><b>Примечания</b></td><td colspan="3">Текст об ошибке выходит за границы области отведенной для него</td>
  </tr>
  <tr>
   <td><b>Постусловие</b></td><td colspan="3">Обновить страницу</td>
  </tr>
</table>

 ## Тест-кейс №5. Негативная проверка.


<table border="2">
  <tr>
   <td><b>ID кейса</b></td><td colspan="3">005</td>
  </tr>
    <tr>
   <td><b>Заголовок</b></td><td colspan="3">Авторизация пользователя с логином состоящим из кириллицы и корректным паролем</td>
  </tr>
 <tr>
  <td><b>Предусловие</b></td><td colspan="3">Пользователь открыл страницу авторизации: <a href="https://www.saucedemo.com/">https://www.saucedemo.com/</a></td>
</tr>
<tr>
  <td colspan="4"></td>
</tr>
  <tr>
    <td><b>Шаг</b></td><td><b>Ожидаемый результат</b></td><td><b>Фактически результат</b></td><td><b>Статус</b></td>
  </tr>
  <tr>
    <td>1. Ввести логин: хоутента</td><td>Появилось сообщение о недопустимости использования кириллицы</td><td>В поле "Username" появилась надпись "хоутента"</td><td align="center">❌</td>
  </tr>
  <tr>
    <td>2. Вести в поле "Password" secret_sauce</td><td>В поле "Password" появились символы</td><td> Поле "Password" заполнилось символами "************"</td><td align="center">✅</td>
  </tr>
  <tr>
    <td>3. Нажать кнопку "Login"</td><td>Появилось сообщение об ошибке. Вход не выполнен.</td><td>Появилось предупреждение: "Epic sadface: Username and password do not match any user in this service". Вход не выполнен.</td><td align="center">✅</td>
  </tr>
 <tr>
  <td colspan="4"></td>
</tr>
   <tr>
   <td><b>Примечания</b></td><td colspan="3">Текст об ошибке выходит за границы области отведенной для него</td>
  </tr>
  <tr>
   <td><b>Постусловие</b></td><td colspan="3">Обновить страницу</td>
  </tr>
</table>