Requirements Specification — Intelligent Urban Transport System
1) Project context
Problem:
Міська транспортна інфраструктура перевантажена, виникають затори, аварійність зростає, а реакція на події відбувається із запізненням. Існуючі механізми управління не дозволяють прогнозувати завантаженість доріг та оперативно оптимізувати транспортні потоки.
System goal:
Забезпечити прогнозування трафіку, оптимізацію маршрутів та підтримку прийняття рішень для міських служб у реальному часі з використанням AI.
In-scope:
•	Збір даних з сенсорів, GPS, камер та метеосервісів
•	Прогнозування завантаженості доріг (AI-модуль)
•	Рекомендації маршрутів
•	Журналювання рішень
•	Human-in-the-loop для критичних випадків
Out-of-scope:
•	Будівництво нової дорожньої інфраструктури
•	Управління приватними авто
•	Обробка персональних штрафів
•	Міжміський транспорт

2) Stakeholders Map
| Stakeholder         | Role                   | Goal                 | Pain/Risk        | Influence | Interest | Acceptance Signal           |
| ------------------- | ---------------------- | -------------------- | ---------------- | --------- | -------- | --------------------------- |
| Міська влада        | Стратегічне управління | Зменшення заторів    | Політичні ризики | H         | H        | Середній час поїздки ↓ ≥15% |
| Підрядна організація| Оперативне керування   | Контроль світлофорів | Неточні прогнози | H         | H        | Менше ручних втручань       |
| Водії               | Користувачі            | Швидший маршрут      | Невірний ETA     | M         | H        | ETA error < 10%             |
| Пасажири            | Користувачі            | Дотримання графіку   | Запізнення       | L         | H        | Пунктуальність ↑            |
| Логістичні компанії | Планування             | Мін. простоїв        | SLA порушення    | M         | H        | SLA ≥ 95%                   |
| Data team           | Дані                   | Якість фіч           | Drift            | M         | H        | PSI alerts працюють         |
| Метеослужба         | Дані                   | Інтеграція           | API помилки      | L         | M        | Дані оновлюються            |

2.2 Power–Interest grid
High Power / High Interest:
Міська влада, Підрядна організація

Low Power / High Interest:
Водії, Пасажири, Логістичні компанії

Low Power / Low Interest:
Метеосервіс

3) Functional requirements (FR)
FR-01: Data ingestion
•	Owner: Data team
•	Priority: Must
•	Statement: Система повинна збирати дані з сенсорів, GPS та метеосервісів у реальному часі.
•	Acceptance criteria:
o	Given активні сенсори, When надходять дані, Then вони зберігаються в БД з timestamp.
o	Then втрата даних <1%.

FR-02: Data validation
•	Owner: Data team
•	Priority: Must
•	Statement: Система повинна перевіряти повноту та коректність даних.
•	Acceptance criteria:
o	Given вхідний запис, When поле відсутнє, Then запис маркується як invalid.
o	Then лог створюється в audit table.

FR-03: Traffic prediction
•	Owner: Міська влада
•	Priority: Must
•	Statement: Система повинна прогнозувати завантаженість дороги на 30 хвилин наперед.
•	Acceptance criteria:
o	Given запит API, When передано координати та час, Then повертається congestion_index (0–100).
o	Then результат логуються.


FR-04: Traffic prediction
•	Owner: Міська влада
•	Priority: Must
•	Statement: Система повинна прогнозувати завантаженість дороги на 30 хвилин наперед.
•	Acceptance criteria:
o	API повертає congestion_index (0–100).
o	Всі запити логуються.

FR-05: Route recommendation
•	Owner: Водії
•	Priority: Must
•	Statement: Система повинна надавати альтернативний маршрут.
•	Acceptance criteria:
o	Given A→B, Then повертається маршрут + ETA.
o	ETA показується у UI.

FR-06: Event classification
•	Owner: Підрядна організація
•	Priority: Must
•	Statement: Система повинна класифікувати події (аварія, затор, ремонт).
•	Acceptance criteria:
o	Event type зберігається в БД.
o	Confidence score доступний.


FR-07: Audit logging
•	Owner: Міська влада
•	Priority: Must
•	Statement: Всі AI-рішення повинні логуватись.
•	Acceptance criteria:
o	correlation_id зберігається.
o	Логи доступні для аудиту.

FR-8: Monitoring dashboard
•	Owner: Підрядна організація
•	Priority: Should
•	Statement: Система повинна надавати dashboard з KPI.
•	Acceptance criteria:
o	KPI оновлюються кожні 60 секунд.


FR-9: Model retraining pipeline
•	Owner: Data team
•	Priority: Should
•	Statement: Система повинна підтримувати регулярне перенавчання моделі.
•	Acceptance criteria:
o	Retraining запускається щомісяця.
o	Model version зберігається.


4) AI-Specific Requirements (ASR)

ASR-01: Prediction Accuracy
•	Metric: MAE
•	Target: MAE ≤ 8 авто
•	Measurement: offline evaluation (last 30 days)
•	Fallback: Increase human review + retraining

ASR-02: Latency
•	Metric: p95 end-to-end
•	Target: ≤ 300 ms
•	Measurement: API gateway monitoring
•	Fallback: Switch to rule-based baseline

ASR-03: Explainability
•	Metric: Explanation coverage
•	Target: 100% predictions have top-3 features
•	Measurement: Log audit
•	Fallback: Disable auto-decision

ASR-04: Autonomy Boundary
•	Metric: % automated decisions
•	Target: ≤ 80%
•	Measurement: Daily monitoring
•	Fallback: Require operator review

ASR-05: Robustness
•	Metric: Performance degradation
•	Target: MAE increase ≤ 20% при 10% missing data
•	Fallback: Auto-imputation + alert

ASR-06: Drift Detection
•	Metric: PSI
•	Target: PSI < 0.2
•	Measurement: Weekly monitoring
•	Fallback: Trigger retraining

ASR-07: Fairness
•	Metric: ΔMAE across districts
•	Target: ≤ 15% difference
•	Fallback: Rebalance training dataset

ASR-08: Availability
•	Metric: Uptime
•	Target: ≥ 99%
•	Fallback: Historical average model

5) Assumptions & Constraints
•	Сенсори покривають ≥70% доріг
•	Дані GPS оновлюються кожні 30 сек
•	Хмарна інфраструктура доступна
•	GDPR-compliance
•	Retraining щомісяця
•	Обмеження бюджету на compute

6) Risks & Mitigations
| Risk                | Mitigation                  |
| ------------------- | --------------------------- |
| Data drift          | PSI monitoring + retraining |
| Bias по районах     | Fairness audit              |
| Cold start          | Historical averages         |
| False predictions   | Human override              |
| Data breach         | Encryption + RBAC           |
| Sensor failure      | Alert + imputation          |
| Model abuse         | API rate limiting           |
| Over-reliance on AI | Autonomy threshold          |

Definition of Done
≥10 stakeholders
≥12 FR з acceptance criteria
≥8 ASR з метрикою/порогом/setup/fallback
Є autonomy, latency, explainability
Є ризики, припущення
Немає нефальсифікованих формулювань
