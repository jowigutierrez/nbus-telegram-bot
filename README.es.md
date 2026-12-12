[English](README.md) · **Español**

# NBUS: reservas recurrentes de autobús desde Telegram

Un proyecto personal en Python para reservar mi trayecto habitual desde Telegram sin repetir los mismos pasos en la web del operador.

## El problema

Reservar el mismo trayecto implicaba abrir la web, elegir fecha y hora de salida y pasar por el proceso de pago cada vez. El bot reúne esas opciones en un menú de Telegram.

## Cómo funciona

- Elige la fecha y si quieres un billete de ida, de vuelta o de ida y vuelta desde el menú de Telegram.
- Para trayectos del mismo día, el menú de salidas descarta los autobuses que salen en los próximos 20 minutos.
- Una sesión asíncrona de Playwright automatiza la reserva en la web del operador. Si falla el proceso, el bot puede enviar una captura a Telegram para ayudar a detectar qué ha cambiado.

## Tecnologías

Python · Playwright (Chromium) · `python-telegram-bot`

## Configuración local

```bash
pip install -r requirements.txt
playwright install chromium
python bot.py
```

Antes de arrancar el bot, crea un archivo `.env` local con el token del bot y tu ID de usuario de Telegram, los datos de tu bono y el correo y código postal que usas en el pago. Los nombres de las variables están en `bot.py`. Mantén `.env` fuera del control de versiones y usa el bot solo con tu propia cuenta. El flujo de reserva puede realizar una compra real; no es un modo de prueba.
