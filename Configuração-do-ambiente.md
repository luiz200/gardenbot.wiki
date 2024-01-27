## Configuração do ambiente

Para configurar sua máquina e executar o projeto, você deve seguir os passos abaixo:

### **1. Crie uma pasta através do terminal/prompt:**

> `mkdir sua_pasta`

> Obs.: Esse comando serve para terminal e prompt

### **2. Acesse a pasta:**

> `cd sua_pasta`

### **3. Dentro da pasta, crie o ambiente virtual:**

> `python -m venv env`

### **4. Ative o ambiente virtual:**

> **Windows**

> `.\env\Scripts\activate`

> **Linux**

> `source env/bin/activate`

### **5. Clone o repositório:** 

> `git clone https://github.com/luiz200/gardenbot.git`

### **6. Acesse a pasta:**

> `cd gardenbot\plataforma-web`  

### **7. Instale as bibliotecas:**

> `pip install -r requirements.txt`

### **8. Execute a aplicação:**

> `flask run --host=0.0.0.0 --port=8080`

> Com esse comando, você conseguirá acessar a aplicação de qualquer computador.

**Recomendo criar um arquivo .env para as variáveis de ambiente dentro da pasta .\plataforma-web**