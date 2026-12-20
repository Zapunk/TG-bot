## Это ТГ-бот прикол. Не относись серьезно

- Ссылочка на сам бот 
    https://t.me/ProsriChirik_bot

### Запуск на хосте

- Создать файл с переменными окружения и вставить в него Токен и ссылку на платежную систему

```bash
BOT_TOKEN=your_token
PAYMENT_LINK=your_payment_link
```

- Из директории с ботом

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -U aiogram
pip install 'qrcode[pil]'
pip install python-dotenv
python3 bot.py
```

- Если не установлены еще какие-то модули:

```bash
pip install <module_name>
```