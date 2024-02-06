Para realizar a instalação do MQTTX no Linux, irei usar a distribuição Ubuntu 22.04.1 LTS.

## 1. Fazer o download

Acesse o link https://mqttx.app/downloads. Ele irá redirecioná-lo para a aba de download do MQTTX. Na mesma página, você poderá selecionar a versão do MQTTX compatível com o seu sistema operacional.

![image](https://github.com/luiz200/gardenbot/assets/51883536/82d5b4ef-dc9b-442c-9d1e-9e7f6cf4740d)


Nesse caso, fiz o download da versão 1.9.9.deb.

## 2. Instalção via terminal

* Abra o terminal:

![image](https://github.com/luiz200/gardenbot/assets/51883536/e0b105bf-e797-44f9-ae63-bcd9fc93e829)

* Acesse a pasta de Download e verifique se o MQTTX está nela:

_- Acessa pasta:_

`cd Download`

_- Verificar se o MQTTX existe:_

`dir`

![image](https://github.com/luiz200/gardenbot/assets/51883536/6d549f36-32fe-471e-a3d3-74a2379f4a7d)

_- Instale o arquivo .deb usando o instalador dpkg:_

`sudo dpkg -i nome_do_arquivo.deb`

![Captura de tela 2024-02-06 204007](https://github.com/luiz200/gardenbot/assets/51883536/e9ac5033-d703-402b-977b-81cbe9e9bc51)


**Agora a sua aplicação está pronta para uso.**