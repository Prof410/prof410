<p align="center">
  <img src="assets/banner.svg" alt="Илья Ильинский — Python-разработка и аналитика данных" width="100%">
</p>

<p align="center">
  <img src="assets/avatar.png" alt="Илья Ильинский" width="200">
</p>

## Обо мне

Работаю в электроэнергетике: аналитика данных, сбор и обработка информации, автоматизация процессов. Пишу на Python: парсеры, Telegram-боты, отчёты, ИИ-поиск по документам.

Активно использую ИИ в программировании и работе: Hermes и DeepSeek Harness помогают писать и проверять код, разбирать данные и документацию, автоматизировать рутинные задачи.

- внедрение ИИ
- парсинг данных
- автоматизация

## Проекты

1. [**Корпоративный консультант по базе ИИ по нормативным документам**](https://github.com/Prof410/rag4-showcase) — внутренний веб-сервис: сотрудники задают вопросы по нормативным документам электроэнергетики и получают ответы со ссылками на конкретный документ и пункт. Документы (Word, PDF) загружаются в базу, разбиваются на смысловые фрагменты и индексируются; поиск гибридный — BM25 + FAISS на локальных эмбеддингах sentence-transformers, ответ формирует LLM (DeepSeek). Стек: FastAPI, React + TypeScript, SQLite.<br><br>Сервис ведёт реестр документов (название, дата, редакция, источник, дата загрузки), проверяет актуальность редакций и уведомляет о новых, хранит архив старых редакций. Есть разграничение доступа, журнал действий и отчёты, оценка ответов, избранное, рабочие пространства и экспорт в Word. Работает во внутреннем контуре организации.
2. [**Парсинг ПУНЦ**](https://github.com/Prof410/punts-parser) — автоматический сбор и разбор данных о предельных уровнях нерегулируемых цен с сайта АТС (atsenergo.ru): скачивание файлов, обработка и сборка сводных таблиц по 134 участникам рынка за месяц.
3. [**Сбор данных с сайтов ГП**](https://github.com/Prof410/gp-sites-parser) — автоматический сбор и анализ данных с сайтов гарантирующих поставщиков.

## Стек

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![LLM / RAG](https://img.shields.io/badge/LLM_%2F_RAG-6A5ACD?style=for-the-badge)

## Контакты

- Telegram: [@prof410](https://t.me/prof410)
