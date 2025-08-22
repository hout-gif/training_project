# ЗАДАНИЕ 1. Классы эквивалентности
Представь себе ресурс по выдаче кредитов. На ресурсе есть поле ввода логина. По техническому заданию поле можно заполнять любыми символами (минимальное и максимальное количество символов неважно). Требуется протестировать данное поле. Что нужно сделать:

- Определи классы эквивалентности.
- Укажи, какими символами от каждого класса будешь тестировать.


# ОТВЕТ

### Классы эквивалентности в тестировании — это группы входных данных, которые считаются одинаковыми с точки зрения поведения программы. Для каждого класса достаточно проверить один его представитель, поскольку ожидается одинаковая реакция системы на все элементы этого класса. Это позволяет сократить количество тестовых случаев и повысить эффективность тестирования.
---

<br>

<table border="2">
  <tr>
    <td><b>Класс эквивалентности</b></td>
    <td><b>№</b></td>
    <td><b>Тип</b></td>
    <td><b>Значение</b></td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td rowspan="1"><b>Класс 1: </b>пустой ввод</td>
    <td>1.</td>
    <td>Пустая строка</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td rowspan="6"><b>Класс 2: </b>один символ</td>
    <td>1.</td>
    <td>Латинская буква</td>
    <td align="center">a</td>
  </tr>
  <tr>
    <td>2.</td>
    <td>Кириллическая буква</td>
    <td align="center">ы</td>
  </tr>
  <tr>
    <td>3.</td>
    <td>Цифра</td>
    <td align="center">4</td>
  </tr>
  <tr>
    <td>4.</td>
    <td>Спецсимвол</td>
    <td align="center">@</td>
  </tr>
  <tr>
    <td>5.</td>
    <td>Пробел</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td>6.</td>
    <td>Юникод символ</td>
    <td align="center">😊</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td rowspan="6"><b>Класс 3: </b>много символов</td>
    <td>1.</td>
    <td>Латинские буквы</td>
    <td align="center">TestLogin</td>
  </tr>
  <tr>
    <td>2.</td>
    <td>Кириллические буквы</td>
    <td align="center">ТестовыйПользователь</td>
  </tr>
  <tr>
    <td>3.</td>
    <td>Цифра</td>
    <td align="center">123456789</td>
  </tr>
  <tr>
    <td>4.</td>
    <td>Спецсимволы</td>
    <td align="center">!@#$%^&*</td>
  </tr>
  <tr>
    <td>5.</td>
    <td>Комбинации</td>
    <td align="center">User_123!@#</td>
  </tr>
  <tr>
    <td>6.</td>
    <td>Юникод символы</td>
    <td align="center">😊🚀🌟</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td rowspan="1"><b>Класс 4: </b>очень длинный ввод</td>
    <td>1.</td>
    <td>очень много символов</td>
    <td align="center">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum@</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
</table>