## Диаграмма последовательности (Аутентификация)

<img width="920" height="460" alt="Sequence Diagram - Authentication" src="https://github.com/user-attachments/assets/c17a9dfb-d0a9-45ce-b6cc-5869fef422fd" />

### Описание
Показывает взаимодействие объектов во времени при успешном входе в систему:
1. Оператор вводит логин/пароль в `LoginForm`.
2. `AuthController` делегирует проверку `UserRepository`.
3. Репозиторий выполняет `SELECT` к базе данных.
4. При совпадении данных возвращается объект `User`, и открывается главное меню.

---

## Диаграмма последовательности (Добавление абитуриента)

<img width="920" height="460" alt="Sequence Diagram - Create Applicant" src="https://github.com/user-attachments/assets/0361e12a-133b-4aa1-a72a-5f2e4b5f138b" />

### Описание
Описывает сценарий добавления новой записи:
1. Оператор заполняет поля в `ApplicantForm` и нажимает «Сохранить».
2. `ApplicantController` проводит валидацию данных.
3. `ApplicantRepository` выполняет `INSERT` в таблицу `applicant`.
4. Система возвращает сообщение об успехе, которое отображается пользователю.

---

[[← Назад|Стельченко Прохор — Индивидуальное задание 1]]