# Effective Mobile DevOps Test

## Описание проекта
Данный проект состоит из двух контейнеров:
- **backend** – простой HTTP-сервер на Python, отвечающий "Hello from Effective Mobile!" на `GET /`.
- **nginx** – reverse proxy, принимающий запросы на порту 80 и перенаправляющий их на backend (порт 8080).

## Требования для запуска
1. Наличие Docker и Docker-compose на машине, проверить можно следующей командой:
    ```bash
    docker --version
    docker-compose --version
    ```
2. Наличие подключения к сети для скачивания образов nginx и python

## Как запустить проект
1. Склонировать репозиторий 
    ```bash
    git clone https://github.com/Colm1349/effective-mobile-devops-test.git
    ```
2. Перейти в корень скаченного проекта  
    ```bash
    cd effective-mobile-devops-test
    ```
3.  Запустить проект командой
    ```bash
    docker-compose up -d
    ```
4. Дождаться запуска контейнеров 
5. Проверить что всё работает корректно выполнив команду
   ```bash
   curl http://localhost:80
   ```
6. [ОПЦИОНАЛЬНО] Убедиться в недоступности контейнера с backend'ом выполнив команду 
   ```bash
   curl http://localhost:8080
   ``` 

Для пунктов 5 и 6 вместо выполнения команды в терминале можно использовать Ваш любимый браузер

### Как остановить проект
1. Простой вариант
    ```bash
    docker-compose down 
    ```
2. Вариант с удалением образов и сети  
    ```bash
    docker-compose down --rmi all
    ```

## Cхема работы проекта

```mermaid
graph LR
    A[Клиент] -->|"curl http://localhost:80"| B["Nginx"]
    B -->|"Запрос в backend (порт 8080)"| C["Backend "]
    C -->|"Ответ &quotHello from Effective Mobile!&quot" | B
    B -->|Ответ клиенту| A

    %% Добавляем цвет
    linkStyle 0,1 stroke:lightblue, stroke-width:3px;
    linkStyle 2,3 stroke:green, stroke-width:3px;
```
