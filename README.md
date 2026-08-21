# сlaint — Интеллектуальный тренажер общения с клиентом для менеджеров по недвижимости

> **Проект разработан в рамках хакатона.** Это комплексное SaaS-решение для обучения отделов продаж недвижимости с помощью AI-симуляции реальных диалогов.

##  О проекте
Менеджеры в недвижимости часто "сливают" дорогих лидов из-за нехватки опыта в отработке возражений. **Claint AI** позволяет тренироваться на виртуальных клиентах с разными психотипами, получая мгновенный разбор ошибок и рекомендации по улучшению навыков.

---

## Архитектура системы
Мы выбрали микросервисную архитектуру для обеспечения высокой производительности и масштабируемости:
*   **Frontend:** React (SPA для взаимодействия с пользователем).
*   **Backend (Business Logic):** Высокопроизводительные сервисы на Go.
*   **AI Engine:** Python-сервис для работы с LLM и анализа речи.
*   **Communication:** gRPC (Protocol Buffers) для быстрого взаимодействия между микросервисами.

---

## Репозитории проекта

Система состоит из следующих компонентов:

| Компонент | Технологии | Ссылка |
| :--- | :--- | :--- |
| **Frontend** | React, Tailwind CSS | [ claintfront](https://github.com/scheliwilli/claintfront) |
| **AI Microservice** | Python, LLM, FastAPI | [ claint_ai](https://github.com/lavatee/claint_ai) |
| **Dialogs & Logic** | Go, PostgreSQL | [ claint_dialogs](https://github.com/lavatee/claint_dialogs) |
| **API Gateway** | Go, Gin/Echo | [ claint_api_gateway](https://github.com/lavatee/claint_api_gateway) |
| **Shared Protos** | Protocol Buffers, gRPC | [ claint_protos](https://github.com/lavatee/claint_protos) |

---

##  Ключевые фичи
*   **Симуляция реальных сценариев:** Отработка возражений "Дорого", "Я просто смотрю", "Мне нужно посоветоваться".
*   **Адаптивный AI:** Клиент может менять настроение и линию поведения в зависимости от ответов менеджера.
*   **Аналитика и фидбек:** После завершения диалога система выдает подробный отчет с оценкой по критериям (эмпатия, следование скрипту, закрытие сделки).
*   **Высокая скорость:** Благодаря API Gateway на Go и эффективному межсервисному взаимодействию, задержки минимальны.

---

##  Стек технологий
*   **Languages:** Go, Python, JavaScript
*   **Frontend:** React
*   **AI:** OpenAI API / Llama (через Python service)
*   **Communication:** gRPC, Protobuf
*   **Infrastructure:** Docker, Nginx

---

##  Команда
*   [Ваше имя/ник] — Backend / Architecture / DevOps
*   [Имя напарника] — AI / Python Backend
*   [Имя напарника] — Frontend Developer

---
