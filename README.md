Так как в моем приложении нет продуктов и заказов, а есть только пользователи, и работает приложение на MySQL. Я немного адаптировал задания под мой кейс

Задание 1:
Найти всех пользователей, зарегистрированных в текущем месяце, и отсортировать их от новых к старым

<img width="746" height="150" alt="Снимок экрана 10" src="https://github.com/user-attachments/assets/039ae4ab-d87c-4ba1-b875-19c9ed722509" />
<img width="1122" height="673" alt="Снимок экрана 11" src="https://github.com/user-attachments/assets/2f9be8a7-4b85-4a07-94e4-2a43cc522991" />

Задание 2:
Найти всех пользователей с email в домене example.com

<img width="326" height="143" alt="Снимок экрана 12" src="https://github.com/user-attachments/assets/3405f142-9b50-49e9-b17b-2ebe5281a3b6" />

<img width="876" height="682" alt="Снимок экрана 13" src="https://github.com/user-attachments/assets/40544942-0d15-4f45-bac7-f31043a2636f" />

Задание 3:
Запрос показывает пользователей, которые заходили на сайт за последнюю неделю

<img width="642" height="142" alt="Снимок экрана 14" src="https://github.com/user-attachments/assets/39ebe82e-b294-4ced-8c90-bda92bad53e0" />
<img width="1032" height="632" alt="Снимок экрана 15" src="https://github.com/user-attachments/assets/1cf80afa-58ff-4d1f-9635-133562e312a2" />

Задание 4:
Выбрать пользователей, которые ни разу не заходили на сайт после регистрации

<img width="402" height="123" alt="Снимок экрана 16" src="https://github.com/user-attachments/assets/b5291a5d-f1a9-4352-8e1c-7e93615f1199" />
<img width="933" height="87" alt="Снимок экрана 17" src="https://github.com/user-attachments/assets/810a021a-cec0-4612-a969-2d4e8922e9c4" />

Задание 5:
Запрос находит 10 пользователей с самыми длинными именами

<img width="555" height="157" alt="Снимок экрана 18" src="https://github.com/user-attachments/assets/bc6d33f0-44ce-4b67-8b65-8df943493c47" />
<img width="903" height="398" alt="Снимок экрана 19" src="https://github.com/user-attachments/assets/0d34d1bc-40a9-43c8-9b6d-40ab8eea8786" />

Задание 6:
Запрос показывает, сколько пользователей регистрировалось в каждый день

<img width="697" height="125" alt="Снимок экрана 20" src="https://github.com/user-attachments/assets/f1902b4a-4199-4791-939b-eb6357673b43" />
<img width="245" height="67" alt="Снимок экрана 21" src="https://github.com/user-attachments/assets/4d989a71-6e52-4dba-9cf9-bdad238f7ecf" />

| № | Описание теста (SQL-запрос) | Результат | Ошибки | Предупреждения |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Выборка пользователей, зарегистрированных в текущем месяце | Успешно (возвращены данные за ноябрь) | 0 | 0 |
| 2 | Выборка пользователей с определенным доменом email | Успешно (найдено 5 записей) | 0 | 0 |
| 3 | Выборка активных пользователей (за последние 7 дней) | Успешно | 0 | 0 |
| 4 | Выборка спящих пользователей (ни разу не входили) | Успешно | 0 | 0 |
| 5 | Выборка пользователей с самым длинным именем | Успешно | 0 | 0 |
| 6 | Количество регистраций по дням | Успешно | 0 | 0 |
| **Итого** | **Проверено запросов** | **6** | **0** | **0** |











