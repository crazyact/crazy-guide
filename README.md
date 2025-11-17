# crazy-guide

3X-UI - панель для создания конфигов подключения к прокси различных протоколов.
В данной инструкции мы рассмотрим подключение по протоколу VLESS.

<h3> 1. Для начачала нужно арендовать VPS (Виртуальный сервер)</h3>

<b>Минимальные требования для 3X-UI:</b>

* Ubuntu 22.04 и выше
* CPU: 1 ядро
* RAM: 1 ГБ
* Диск: 10 ГБ SSD

Локацию выбираем в зависимости от ваших потребностей.

К примеру на [Waicore](https://waicore.com/?from=7120) есть хороший вариант за 3 евро.
Операционную систему выбираем Ubuntu.
На разных свйтах процесс оплаты может различаться, поэтому не буду на это заострять внимание

После оплаты дожидаемся пока сервер активируется (обычно это происходит в течении 15 минут).

<h3>2. Подключение к серверу по SSH</h3>

Установите и откройте PuTTY или [Termius](https://termius.com/download/windows) (Termius есть и для Android, iOS)

После активации на указанную вами почту придёт информация для входа на сервер в виде:
* IP-адрес сервера  
* Логин: root  
* Пароль

Введите IP-aдрес сервера => Enter или Open

<img width="428" height="158" alt="image" src="https://github.com/user-attachments/assets/b89afefb-6885-4bf4-9dad-30388519c157" />

После этого вы перейдете в консоль куда нужно будет ввести логин и пароль (текст вставляется в консоль обычно правой кнопкой мыши, а пароль может не отображаться)

<img width="706" height="236" alt="image" src="https://github.com/user-attachments/assets/e0c4e604-6b00-4810-97ae-0966eaca2285" />


<h3>3. Установка 3X-UI (одной командой) и настройка</h3>

Нужно применить команду
```
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

Во время установки:
<img width="1253" height="103" alt="image" src="https://github.com/user-attachments/assets/f4f0ba16-8711-484b-b318-e3f5a148a9af" /> - вводим ``y``

Порт панели: рекомендую поставить ``8080``
Если будут еще какие-то вопросы => ``Enter``

После установки будет примерно вот такая информация, её нужно куда-нибудь сохранить
<img width="1166" height="218" alt="image" src="https://github.com/user-attachments/assets/fc4661b8-89dc-403c-ab32-981b06001e0b" />

Копируем ссылку и открываем ее в вашем браузере и попадаем на страницу входа в панель 3x-ui. Указываем данные из ранее сохраненной информации и производим вход.

<img width="475" height="400" alt="image" src="https://github.com/user-attachments/assets/24408889-2a6d-4d49-8c85-c9fb881721cd" />

После входа мы увидим главную страницу панели:

<img width="768" height="303" alt="image" src="https://github.com/user-attachments/assets/fc26a227-3f12-4f88-a894-dcb4fbf22394" />

Переходим во вкладку Подключения (Инбаунды), далее нажимаем Добавить подключение (инбаунд)

<img width="768" height="492" alt="image" src="https://github.com/user-attachments/assets/0a64efac-9cb9-4169-a8e4-463e871a64a5" />


* Выбираем домен (к примеру dropbox.com или apple.com), если ничего другое не работает, пробуем из [списка](https://github.com/crazyact/crazy-guide/blob/main/list)
Server Name и Dest, укажем их в данные строки
* Необходимо установить порт на значение 443, так же нажать на кнопку "Get New Cert"
* После внесения изменений, необходимо нажать кнопку "Создать"

<img width="344" height="842" alt="image" src="https://github.com/user-attachments/assets/796e42f5-92be-47bf-93f2-915d0f6cdfbe" />

Соединение создано, откроем список пользоваталей

<img width="768" height="142" alt="image" src="https://github.com/user-attachments/assets/6c8937e9-eaa1-4b97-a770-a96f199af677" />

Для копирования ключа необходимо нажать на значок QR кода, после чего он будет скопирован.

<img width="768" height="47" alt="image" src="https://github.com/user-attachments/assets/66c5592e-99ed-4ff2-b4fb-688625eb2980" />
<img width="293" height="462" alt="image" src="https://github.com/user-attachments/assets/f2222c10-1da1-4c81-b396-57ab2f98be68" />

Для создания дополнительного пользователя, необходимо нажать на троеточие и выбрать меню "Добавить пользователя"

<img width="768" height="222" alt="image" src="https://github.com/user-attachments/assets/d8d52e03-de8c-436d-949c-af8654458628" />

Выбираем "Добавить пользователя"

<img width="511" height="430" alt="image" src="https://github.com/user-attachments/assets/e8cf6864-e6cd-413b-90a2-110777706ba7" />

Аналогичным образом в панели 3x-ui возможно создать профили для других пользователей (и по желанию можно обсудить с ними оплату сервера 😉)

<h3>3. Подключение ключа в клиент</h3>

Для ключей Vless есть несколько приложений для подключения:
1. [Hiddify](https://github.com/hiddify/hiddify-next/releases) (рек. для Windows)
2. [Happ](https://www.happ.su/main) (Android, iPhone)

Необходимо скопировать ключ из панели, запускаем приложение Hiddify и кликаем новый профиль:

<img width="851" height="661" alt="image" src="https://github.com/user-attachments/assets/c6487615-0396-4646-bd50-2107d110ccc5" />

Далее нажимаем добавить из буфера обмена, после чего Ваш ключ будет добавлен:

<img width="853" height="660" alt="image" src="https://github.com/user-attachments/assets/b2a6ae73-8bef-47c3-a8a1-105cfc5386a2" />

Нажимаем кнопку «Нажмите для подключения», с этого момента ваш IP адрес изменится на IP адрес вашего сервера. 

Если не возникли ошибки нужно сделать следующее

Отключим Регион "Россия"
<img width="852" height="657" alt="image" src="https://github.com/user-attachments/assets/3531ba71-2091-46e2-ad4e-4aac23d867c2" />

Необходимо установить запуск приложения от имени администратора в свойствах ярлыка

<img width="428" height="542" alt="image" src="https://github.com/user-attachments/assets/2bb6cdfe-451c-4eec-822b-d0b2fbaa1d3f" />


После данного действия, перезапускаем приложение и включаем специальный режим:

<img width="849" height="658" alt="image" src="https://github.com/user-attachments/assets/1bb138fd-2ace-463f-9573-c83a7630bbe2" />

<h4>Happ</h4>
Необходимо скопировать ключ из панели, запускаем приложение Streisand и кликаем на знак «+» в правом верхнем углу:

<img width="1080" height="1025" alt="image" src="https://github.com/user-attachments/assets/40d46673-7b80-4818-b580-f42f1522f14a" />

Выбираем пункт «Добавить из буфера обмена», после чего ключ добавлен:

<img width="1080" height="1050" alt="image" src="https://github.com/user-attachments/assets/84282ebc-722f-40e0-b4cc-e8e387190d44" />

Нажимаем кнопку включения:

<img width="1080" height="1018" alt="image" src="https://github.com/user-attachments/assets/5ce50dab-f1f9-44ea-a9f6-f1e360ef37ab" />

Готово!
