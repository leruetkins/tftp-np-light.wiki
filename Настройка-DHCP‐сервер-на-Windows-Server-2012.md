# Настройка DHCP-сервер на Windows Server 2012

Если вы не хотите воспользоваться нашей службой WTDHCP, то для настройки DHCP-сервера вам пригодится следующая методичка на примере Windows Server 2012, любезно предоставленная нашим пользователем `Rushmore`.

У нас простая сетка 192.168.1.0/24. Роутер во внешний мир пусть будет по адресу 192.168.1.1, на нем же DNS сервер.

DHCP сервер будет 192.168.1.2. Устанавливаем на нем Windows 2012 R2, добавляем роль DHCP Server. **Серверу надо дать статический IP-адрес!**

Сервер терминалов будет 192.168.1.3, на нем установлены WTware 5.4.16, все настройки по умолчанию. WTware DHCP отключен, TFTP включен.

Логинимся в DHCP сервер администратором, запускаем консоль управления DHCP.

![Консоль управления DHCP][dhcp1]

Создаем новый диапазон адресов (scope).

![Новый диапазон адресов][dhcp2]

Назовем наш диапазон LAN.

![Имя диапазона][dhcp3]
![Диапазон адресов][dhcp4]

Исключим первые 15 адресов из раздачи (в принципе можно это не делать, потом внести все статические адреса в резервации).

![Изсключить адреса из раздачи][dhcp5]

Длительность аренды адреса оставим по умолчанию.

![Аренда адреса][dhcp6]

Конфигурируем опции.

![Настроить опции DHCP][dhcp7]

Роутер (шлюз по умолчанию).

![Роутер, шлюз по умолчанию][dhcp8]

Адрес сервера DNS и имя локального домена (если нужно).

![Адрес сервера DNS и имя домена][dhcp9]

WINS — укажите, если используете этот анахронизм.

![WINS сервера][dhcp10]

Активируем диапазон.

![Активируем диапазон][dhcp11]

Жмем Finish.

![Завершение мастера создания диапазона][dhcp12]

Диапазон адресов создан.

![Диапазон создан][dhcp13]

На этом этапе рабочие станции будут получать адреса и базовые настройки от DHCP сервера. Теперь приступим к конфигурированию загрузки по сети (network boot).

Загружать по сети будем два типа клиентов:
1. x86 — BIOS
2. x86 — UEFI 64-bit

Для выбора нужных файлов загрузки воспользуемся политиками DHCP. Политики DHCP — это правила, которые позволяют назначать IP-адреса и/или опции DHCP для клиентов, которые соответствуют условиям политики.

При получении запроса от клиента DHCP сервер назначает адреса и опции в следующем порядке:
1. Политики, назначенные для диапазона (Scope Policies) в порядке приоритета.
2. Опции, назначенные для диапазона (Scope Options)
3. Политики, назначенные для сервера (Server Policies) в порядке приоритета.
4. Опции, назначенные для сервера (Server Options)

![Политики DHCP][dhcp14]

У каждой политики есть приоритет. Приоритеты нумеруются начиная с 1. Чем меньше номер, тем приоритетнее политика. Если в двух политиках определены одинаковые опции, клиенту отправляется та, которая определена в политике с более высоким приоритетом. Приоритет политики можно менять через GUI, кликнув правой кнопкой мыши по названию политики и выбрать "Up" или "Down".

**На MAC-адреса, прописанные в резервациях (Reservations) действие политик _не распространяется_!**

Условия применения политик могут быть следующие:
1. Vendor Class
2. User Class
3. MAC-адрес
4. PXE GUID клиента
5. Доменное имя клиента (опция 12)
6. DHCP Relay, обслуживающий запрос клиента.

Нас интересуют в основном Vendor Class. Перед созданием политики надо создать нужные нам Vendor Class.

![Vendor class][dhcp15]

Надо определить четыре класса:
1. PXE Client x86
2. PXE Client UEFI x64
3. PXE Client UEFI BC
4. WTware

Жмем "Add…" чтобы добавить новый Vendor Class.

![Добавить новый vendor class][dhcp16]

Заполняем имя класса: PXE Client x86
Заполняем ID класса: PXEClient:Arch:00000

Можно заполнять либо Binary (16-ричные значения), либо ASCII (просто набивать текст). Тут важно не ошибиться, иначе ничего не заработает.

![Новый x86 класс][dhcp17]

Нажимаем OK и видим:

![Классы DHCP Vendor][dhcp18]

Аналогично добавляем следующие классы:
- Имя класса: PXE Client EFI BC
- ID класса: PXEClient:Arch:00007

![Новый EFI класс][dhcp19]

Имя класса: PXE Client EFI x64
ID класса: PXEClient:Arch:00009

![Новый EFI x64 класс][dhcp20]

Имя класса: wtware
ID класса: wtware

![Новый WTware класс][dhcp22]

Классы определены. Нажимаем "Close" и приступаем к созданию политик, которые будут пользоваться нашими классами.

![Классы DHCP Vendors готовы][dhcp23]
![Новая политика DHCP][dhcp24]

Имя политики: pxeclient-x86

Политика будет определять загрузку BIOS клиентов.

![x86 политика][dhcp25]

Добавляем условие для нашей политики.

![Добавить условие политики][dhcp26]

Устанавливаем так, как на картинке:

![Значение условия][dhcp27]

Обратите внимание на чекбокс "Append wildcard(*)". Это означает, что любой Vendor Class, который начинается с "PXEClient:Arch:00000", будет соответствовать условию.

Нажимаем "Add".

![Добавить условие][dhcp28]

Нажимаем OK.

![Сохранить][dhcp29]

Условие добавлено, жмем Next.

![Далее][dhcp30]

Нам не нужно резервировать IP-адреса, поэтому жмем No и Next.

![Не резервировать IP адреса][dhcp31]

Конфигурируем опцию 66.

192.168.1.3 — адрес нашего TFTP сервера, на котором лежат загрузочные файлы WTware.

![Настроить 66 параметр][dhcp32]

Конфигурируем опцию 67.

Имя загрузочного файла: 5.4.16/wtware.pxe

> Для загрузки по HTTP имя загрузочного файла: 5.4.16/wtware.http

![Настроить 67 параметр][dhcp33]

Жмем Next и завершаем конфигурирование политики.

![Конец настройки политики][dhcp34]

Политика добавлена.

![Политика создана][dhcp35]

Следующая политика будет определять загрузку UEFI x64 клиентов. Имя политики: pxeclient-uefi64

![UEFI x64 политика][dhcp36]

Добавляем первое условие.

![Добавить первое условие политики][dhcp37]

Добавляем второе условие.

![Добавить второе условие политики][dhcp38]

Условие политики будет срабатывать при совпадении с любым из двух Vendor Class.

![Любой из двух Vendor Classes][dhcp39]

![Далее][dhcp40]

Конфигурацию IP-адресов пропускаем, как в предыдущей политике.

Далее конфигурируем опции по аналогии с предыдущей политикой:
- опция 66: 192.168.1.3
- опция 67: 5.4.16/bootx64.efi

> Для загрузки по HTTP опция 67: 5.4.16/http.efi

![Параметры 66, 67][dhcp41]

Завершаем конфигурирование политики.

![Конец настройки политики][dhcp42]

Вторая политика готова.

![Добавлена вторая политика][dhcp43]

Осталась последняя политика — для WTware. Она читает опции 66 и 67 для определения пути загрузки пакетов. Делаем аналогично предыдущей политике:

Имя политики: wtware

В условии политики устанавливаем Vendor Class "wtware"
- Опция 66 = 192.168.1.3
- Опция 67 = 5.4.16/wtware.pxe

> Для загрузки по HTTP опция 67 = 5.4.16/http.efi (имя файла именно такое, иначе под UEFI загрузка не переключится на HTTP).

Сюда же можно добавить специфические для WTware опции 18 и 179, по желанию.

![WTware политика][dhcp50]

Конфигурация завершена. Все типы клиентов должны загружаться.

![Настройка DHCP завершена][dhcp51]

Здесь, конечно, рассмотрен простейший случай. В реальных сетях все намного сложнее.

**Важное дополнение:** Поскольку политики несовместимы с резервациями, если вам потребуется указать имя хоста (опция 12) или дать определенному клиенту выделенный IP-адрес, создайте новую политику по условию "MAC-address" и настройте нужные параметры для этого MAC-адреса через свойства политики.

[dhcp1]: https://github.com/user-attachments/assets/46ede1ac-3207-42a0-914d-952d9a531c30
[dhcp2]: https://github.com/user-attachments/assets/75a3913f-0c41-4fa7-ac76-0acf4219f89e
[dhcp3]: https://github.com/user-attachments/assets/395f53bd-2999-4d8e-9606-2a0ba976f158
[dhcp4]: https://github.com/user-attachments/assets/00beb5c5-9d66-47b9-8ec1-28683281cba0
[dhcp5]: https://github.com/user-attachments/assets/55f75be6-9994-4b4b-bd37-621e4a6f33ac
[dhcp6]: https://github.com/user-attachments/assets/59ff9ec2-7b19-4c8e-92f4-2e9f690a78f2
[dhcp7]: https://github.com/user-attachments/assets/7fc498ad-55c3-44dc-847c-66f2ba3a16e3
[dhcp8]: https://github.com/user-attachments/assets/c6424d86-a05f-4222-b09f-7ff72c539b0e
[dhcp9]: https://github.com/user-attachments/assets/fe0b5ada-b893-43d7-be26-a59122133793
[dhcp10]: https://github.com/user-attachments/assets/c2ad4930-8e71-4bf1-b408-07d33bce1dfc
[dhcp11]: https://github.com/user-attachments/assets/8f064ca8-0555-491d-b745-9406a45c0fac
[dhcp12]: https://github.com/user-attachments/assets/7a57f006-c086-47ae-8cd2-94162823e84b
[dhcp13]: https://github.com/user-attachments/assets/f8509cf8-202a-49ee-b77c-2d0b17bfbd0c
[dhcp14]: https://github.com/user-attachments/assets/2c4b433c-2e78-4ad2-8788-0f238729cdd1
[dhcp15]: https://github.com/user-attachments/assets/a539e99b-ac72-444b-bfaf-d5b1e703b8bf
[dhcp16]: https://github.com/user-attachments/assets/37ee81f9-0007-471f-8324-4ad08aac946d
[dhcp17]: https://github.com/user-attachments/assets/e76a3e31-9667-45b0-9ae9-25b4ad7c4761
[dhcp18]: https://github.com/user-attachments/assets/7ed7d1e5-feda-42f6-8ffd-25ff9358ee9e
[dhcp19]: https://github.com/user-attachments/assets/1322d76c-99f9-484b-9bab-cdc61aefce64
[dhcp20]: https://github.com/user-attachments/assets/bec0addf-9d5f-4eb0-b2e4-e29cf0934020
[dhcp22]: https://github.com/user-attachments/assets/65bf504d-23ca-43ff-854b-ebd04bcfd037
[dhcp23]: https://github.com/user-attachments/assets/c4d048be-cec8-41ad-8f2d-641d59b89746
[dhcp24]: https://github.com/user-attachments/assets/edfc465f-4d00-4cb0-a5e6-a2be83336567
[dhcp25]: https://github.com/user-attachments/assets/b87d5ca3-9004-4257-bd21-f1a6480eee7b
[dhcp26]: https://github.com/user-attachments/assets/6ae34bfe-4200-465d-9090-a030dde1a64c
[dhcp27]: https://github.com/user-attachments/assets/cf1400ae-d4c7-4a7a-be25-ca8e7ac9eb30
[dhcp28]: https://github.com/user-attachments/assets/557e7816-db1e-4ce7-901f-51782a99419e
[dhcp29]: https://github.com/user-attachments/assets/ef4735a0-1e42-4c7b-9a53-2320c9ddd995
[dhcp30]: https://github.com/user-attachments/assets/36e9fdfb-c425-484a-a658-f2b86a320af4
[dhcp31]: https://github.com/user-attachments/assets/a6024baf-1f53-44c5-809b-6f3e3d971358
[dhcp32]: https://github.com/user-attachments/assets/66bd105b-d09c-4dfd-bf2a-dfc8c59414fd
[dhcp33]: https://github.com/user-attachments/assets/42ddf2ab-6e03-4261-a4a1-674071cfd9a9
[dhcp34]: https://github.com/user-attachments/assets/15f12b9c-7995-4ebc-85e3-c0cddcca9475
[dhcp35]: https://github.com/user-attachments/assets/31ac5873-3be8-40f9-879f-b6ff5aec7256
[dhcp36]: https://github.com/user-attachments/assets/ebc9a4a2-0e54-4f53-acea-f6f72d98f69d
[dhcp37]: https://github.com/user-attachments/assets/dbb2bcc3-4650-487d-800f-600d28a4fbc5
[dhcp38]: https://github.com/user-attachments/assets/bda80a2a-7699-4e9b-bdac-142e72fb4d66
[dhcp39]: https://github.com/user-attachments/assets/1b1d5a35-d242-4454-9868-576e230ca7a7
[dhcp40]: https://github.com/user-attachments/assets/f75329a9-77ef-4b35-b5a6-392321bf832a
[dhcp41]: https://github.com/user-attachments/assets/bfebbabd-f191-4064-b5f7-d1f1f7534662
[dhcp42]: https://github.com/user-attachments/assets/aad81ea5-9101-4626-8f64-b4ca8e5e7162
[dhcp43]: https://github.com/user-attachments/assets/98a40001-5181-465a-9583-0fc139efb127
[dhcp50]: https://github.com/user-attachments/assets/fa8d98a4-b49f-4c02-b0ab-fb7b6ca23565
[dhcp51]: https://github.com/user-attachments/assets/cabed00f-1b33-440c-9602-5b08bfc17e8c


