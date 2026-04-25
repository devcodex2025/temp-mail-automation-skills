---
name: temp-mail-automation
description: Створення тимчасової пошти через Mail.tm API, генерація пароля, автоматичне отримання OTP. Використовується в link-building для реєстрацій.
compatibility: opencode
version: 1.2
---

## Основні функції
- `temp_mail_create()` — створює нову email + пароль (через POST /accounts)
- `temp_mail_get_token(email, password)` — отримує Bearer token
- `temp_mail_get_messages(token)` — отримує листи
- `temp_mail_wait_for_otp(token, max_wait_seconds=180)` — polling кожні 4 секунди, витягує 6-значний код підтвердження
- Генерує надійний пароль (16+ символів)

## Приклад HTTP-запитів (агент може використовувати http_request або fetch)
1. Отримати домени: GET https://api.mail.tm/domains
2. Створити акаунт: POST https://api.mail.tm/accounts  
   Body: {"address": "random123@domain.com", "password": "StrongPass123!"}
3. Отримати токен: POST https://api.mail.tm/token  
   Body: {"address": "...", "password": "..."}
4. Читати листи: GET https://api.mail.tm/messages  
   Header: Authorization: Bearer <token>

## Правила
- Нова пошта + новий пароль для кожного сайту.
- Після використання акаунт можна видалити (DELETE /accounts/{id}).
- Якщо API недоступний — fallback на браузерний метод (перейти на mail.tm).
