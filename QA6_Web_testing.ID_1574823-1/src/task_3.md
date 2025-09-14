# ЗАДАНИЕ 3. Движки браузеров
- Перейди на сайт «Школы 21»: https://21-school.ru/.
- Протестируй сайт на отображение интерфейса в разных браузерах (Chrome, Firefox, Edge).
- Сравни результаты и выпиши отличия в отображении элементов.



# ОТВЕТ

### Движки браузеров — это программное обеспечение, которое отвечает за отображение веб-страниц и выполнение веб-кода (HTML, CSS, JavaScript). Они являются ядром браузеров и обеспечивают их работу.<br><br> - Blink — движок, используемый в Google Chrome, Microsoft Edge, Opera. <br> - WebKit — движок, использовавшийся в Safari и раньше в Chrome. <br> - Gecko — движок, используемый в Mozilla Firefox. <br> - Servo — экспериментальный движок, разрабатываемый Mozilla. 

<br>

<br>


<b>Тест-кейс №01</b><br> Проверка отображения главной страницы [https://21-school.ru/](https://21-school.ru/) в браузерах Chrome, Firefox и Edge

<b>Цель:</b><br>
Убедиться, что главная страница сайта отображается одинаково и корректно во всех указанных браузерах.

<b>Предусловия:</b><br>
- Установлены последние версии браузеров:
 1. Chrome (версия: 139.0.7258.154)
 2. Firefox (версия: 142.0.1)
 3. Edge (версия: 139.0.3405.119)
- Устройство azerty RB-1452 (с операционной сиитемой Windows 11 Pro) подключено к интернету.
- Браузеры закрыты и не имеют открытых сессий сайта.

<br>

<table border="1">
  <tr>
    <td style="text-align: center; vertical-align: middle;"><img src="img/chrome.png" alt="chrome" width="35"> <br>chrome</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/firefox.png" alt="firefox" width="40"> <br>firefox</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/edge.png" alt="edge" width="70"> <br>edge</td>
  </tr>
  <tr>
    <td colspan="3">1. <b>Запуск браузера:</b> Открыть браузер (Chrome, Firefox или Edge).</td>
  </tr>
  <tr>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
  </tr>
   <tr>
    <td colspan="3">2. <b>Открытие сайта:</b> В адресной строке ввести URL сайта <a href="https://21-school.ru/">https://21-school.ru/</a>  и нажать Enter. </td>
  </tr>
  <tr>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
  </tr>
     <tr>
    <td colspan="3">3. <b>Загрузка страницы:</b> Дождаться полной загрузки страницы. </td>
  </tr>
  <tr>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
  </tr>
     <tr>
    <td colspan="3">4. <b>Визуальная проверка:</b></td>
  </tr>
  <tr>
    <td colspan="3">4.1 Все изображения и логотипы отображаются без ошибок.</td>
  </tr>
  <tr>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
  </tr>
  <tr>
    <td colspan="3">4.2 Текст хорошо воспринимается, шрифты совпадают с дизайнерским решением.</td>
  </tr>
  <tr>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
  </tr>
   <tr>
    <td colspan="3">4.3 Элементы интерфейса размещены в соответствии с заданным макетом.</td>
  </tr>
  <tr>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
  </tr>
   <tr>
    <td colspan="3">4.3 Интерфейс адаптивен и корректно отображается.</td>
  </tr>
  <tr>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
  </tr>
      <tr>
    <td colspan="3">5. <b>Сравнение:</b></td>
  </tr>
   <tr>
    <td colspan="3"><b>Отличие #1:</b> В firefox фраза "помогаем раскрыть" написана в одну строку, тогда как в chrome и edge в две строки </td>
  </tr> 
<td style="text-align: center; vertical-align: middle;"><img src="img/01_chrome.png" alt="chrome" width="800"> <br>chrome</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/01_firefox.png" alt="firefox" width="800"> <br>firefox</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/01_edge.png" alt="edge" width="800"> <br>edge</td>
  </tr>  
  <tr>
    <td colspan="3"></td>
  </tr>
   <tr>
    <td colspan="3"><b>Отличие #2:</b> В firefox декоративный блок "Алгоритмы" расположен в одну строку с "С,С++" и "Языки программирования", тогда как в chrome и edge в две строки </td>
  </tr> 
  <td style="text-align: center; vertical-align: middle;"><img src="img/02_chrome.png" alt="chrome" width="800"> <br>chrome</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/02_firefox.png" alt="firefox" width="800"> <br>firefox</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/02_edge.png" alt="edge" width="800"> <br>edge</td>
  </tr> 
   <tr>
    <td colspan="3"></td>
  </tr>
   <tr>
    <td colspan="3"><b>Отличие #3:</b> В firefox в фразе "открыты 24/7/365, а на обучение" "на" расположена на первой строке, тогда как в chrome и edge перенесена на вторую строку. </td>
  </tr> 
  <td style="text-align: center; vertical-align: middle;"><img src="img/03_chrome.png" alt="chrome" width="800"> <br>chrome</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/03_firefox.png" alt="firefox" width="800"> <br>firefox</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/03_edge.png" alt="edge" width="800"> <br>edge</td>
  </tr> 
   <tr>
    <td colspan="3"></td>
  </tr>
    <tr>
    <td colspan="3"><b>Отличие #4:</b> В firefox в фразе "Образовательное пространство г. Магадан" в зоне видимости находится "Магада", тогда как в chrome и edge видно "Мага". </td>
  </tr> 
  <td style="text-align: center; vertical-align: middle;"><img src="img/04_chrome.png" alt="chrome" width="800"> <br>chrome</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/04_firefox.png" alt="firefox" width="800"> <br>firefox</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/04_edge.png" alt="edge" width="800"> <br>edge</td>
  </tr> 
   <tr>
    <td colspan="3"></td>
  </tr>
   <tr>
    <td colspan="3"><b>Отличие #5:</b> В firefox в блоке "Заявка на поступление" присутствует градиентная заливка, тогда как в chrome и edge цвет фона однотонный. </td>
  </tr> 
  <td style="text-align: center; vertical-align: middle;"><img src="img/05_chrome.png" alt="chrome" width="800"> <br>chrome</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/05_firefox.png" alt="firefox" width="800"> <br>firefox</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/05_edge.png" alt="edge" width="800"> <br>edge</td>
  </tr> 
   <tr>
    <td colspan="3"  style="text-align: center; vertical-align: middle;"><img src="img/05___.gif" alt="chrome" width="800"></td>
  </tr>
   <tr>
    <td colspan="3"></td>
  </tr>
     <tr>
    <td colspan="3"><b>Отличие #6:</b> В edge в блоке "Заявка на поступление" в плейхолдере "Выбери кампус" обрезан верхний хвост у буквы "б", тогда как в chrome и firefox плейхолдер отображается корректно. </td>
  </tr> 
  <td style="text-align: center; vertical-align: middle;"><img src="img/06_chrome.png" alt="chrome" width="800"> <br>chrome</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/06_firefox.png" alt="firefox" width="800"> <br>firefox</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/06_edge.png" alt="edge" width="800"> <br>edge</td>
  </tr> 
   <tr>
    <td colspan="3"></td>
  </tr>
    <tr>
    <td colspan="3"><b>Отличие #7:</b> В edge в блоке "Заявка на поступление" в плейхолдере "Выбери кампус" обрезан верхний хвост у буквы "б", тогда как в chrome и firefox плейхолдер отображается корректно. </td>
  </tr> 
  <td style="text-align: center; vertical-align: middle;"><img src="img/07_chrome.png" alt="chrome" width="800"> <br>chrome</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/07_firefox.png" alt="firefox" width="800"> <br>firefox</td>
    <td style="text-align: center; vertical-align: middle;"><img src="img/07_edge.png" alt="edge" width="800"> <br>edge</td>
  </tr> 
  <tr>
    <td colspan="3">6. <b>Постусловия:</b> Закрыть все браузеры.</td>
  </tr>
  <tr>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
    <td style="text-align: center; vertical-align: middle;">✅</td>
  </tr>
</table>