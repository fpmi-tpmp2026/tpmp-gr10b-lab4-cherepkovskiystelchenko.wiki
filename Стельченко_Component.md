## Диаграмма компонентов

<img width="550" height="400" alt="Component Diagram - System Architecture" src="https://github.com/user-attachments/assets/8ca119bd-d9d8-47d2-85d8-1142239d5bf6" />

### Описание
Отражает трехуровневую архитектуру приложения:
- **Presentation Layer** — формы и диалоги (`MainWindow`, `LoginDialog`, `ApplicantView`, `VuzView`, `ReportView`).
- **Business Logic Layer** — контроллеры (`AuthController`, `ApplicantController`, `VuzController`, `ReportController`).
- **Data Access Layer** — репозитории (`ApplicantRepository`, `VuzRepository`, `UserRepository`) и менеджер подключения `DatabaseConnection`.
- **База данных** — файл `applicants.db` (SQLite).

---

[[← Назад|Стельченко Прохор — Индивидуальное задание 1]]