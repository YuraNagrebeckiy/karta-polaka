# Подключение Google Диска
1. В Google Cloud Console создайте проект и включите Google Drive API.
2. OAuth consent screen: External, добавьте свой аккаунт в Test users.
3. Credentials → OAuth client ID → Web application; в Authorized JavaScript origins укажите адрес приложения (не file://).
4. Вставьте Client ID в приложении и нажмите «Отправить на Google Диск». Доступ drive.file: приложение видит только свои файлы.
На Диске лежат зашифрованные файлы .enc и vault.json. Пароль восстановить нельзя.
