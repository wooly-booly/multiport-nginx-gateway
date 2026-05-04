### Архитектура
* **Gateway**: Один входной контейнер Nginx, который слушает все порты.
* **SSL**: Один сертификат на домен, который «шарится» между всеми портами.
* **Автоматизация**: Переменные берутся из `.env`.

---

### Шаг 1: Подготовка внешней сети
Все ваши проекты (PHP, Java, Python) должны быть подключены к одной виртуальной сети, чтобы шлюз их «видел».
```bash
docker network create proxy-network
```

### Шаг 2: Файловая структура шлюза
Создайте папку `gateway` и разместите в ней следующие файлы:

#### 1. `.env`
Здесь хранятся ваши настройки.

```ini
DOMAIN=site.com
CERTBOT_EMAIL=admin@site.com
```

### Шаг 2: «Холодный старт» (запуск на новом сервере)

Чтобы Nginx не упал из-за отсутствия файлов сертификатов, выполните эти команды последовательно:

1.  **Получаем сертификат** (временный запуск Certbot на 80 порту):
    Замените переменные вручную или убедитесь, что они подхватятся из `.env`:
    ```bash
    source .env && docker compose run --rm --entrypoint certbot -p 80:80 certbot certonly --standalone \
        -d "$DOMAIN" \
        --email "$CERTBOT_EMAIL" \
        --agree-tos --no-eff-email
    ```
2.  **Запускаем всё:**
    ```bash
    docker compose up -d
    ```

---

### Шаг 3: Как подключать новые приложения
Когда вы запускаете свой проект (например, на Java), в его `docker-compose.yml` вам нужно сделать только две вещи:
1.  Дать сервису имя, которое вы указали в `proxy_pass` (например, `java-app`).
2.  Подключить его к внешней сети `proxy-network`.

Пример для `java-app`:
```yaml
services:
  java-app:
    image: my-java-app
    networks:
      - proxy-network

networks:
  proxy-network:
    external: true
```
