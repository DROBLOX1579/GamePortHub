GAMEPORT HUB - TERMUX

1) Extract this ZIP into ~/GamePortHub
2) In Termux:
   cd ~/GamePortHub
   pip install -r requirements.txt
   export ADMIN_PASSWORD='ตั้งรหัสผ่านของคุณ'
   export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
   python app.py

3) Open:
   http://127.0.0.1:8080
   http://127.0.0.1:8080/admin/login

Keep the server local until online hosting, persistent storage and HTTPS are configured.
Do not upload passwords or SECRET_KEY to GitHub.
