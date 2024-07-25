Para configurar as variáveis de ambiente necessárias para o seu projeto, siga estas etapas:

1. Navegue até a pasta `...\gardenbot\plataforma-web` no seu sistema de arquivos.

2. Crie um arquivo chamado `.env` nesta pasta.

3. Abra o arquivo `.env` com um editor de texto e adicione as seguintes variáveis:

   ```plaintext
   # Configuração do MQTT

   MQTT_BROKER_URL='broker.emqx.io'
   MQTT_BROKER_PORT=1883
   MQTT_USERNAME='seu_user'
   MQTT_PASSWORD='sua_senha'
   MQTT_KEEPALIVE=1
   MQTT_TLS_ENABLED=False

   # Configuração do Flask

   FLASK_APP=app.py

1. Navegue até a pasta `...\gardenbot\bot-telegram` no seu sistema de arquivos.

2. Crie um arquivo chamado `.env` nesta pasta.

3. Abra o arquivo `.env` com um editor de texto e adicione as seguintes variáveis:

   ```plaintext
   # Configuração do Telegram

   TELEGRAM_BOT_TOKEN='seu-bot-token'
