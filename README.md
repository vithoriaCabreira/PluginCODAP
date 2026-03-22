# 📊 GoGoData — Plugin CODAP com MQTT

Este projeto implementa um **plugin para o CODAP (Common Online Data Analysis Platform)** que permite a integração de dados em tempo real provenientes de dispositivos externos via protocolo **MQTT**.

O plugin atua como uma ponte entre sensores (como GoGoBoard) e o CODAP, permitindo análise de dados de forma dinâmica e interativa.

---

## 🚀 Funcionalidades

* 📡 Conexão com broker MQTT via WebSocket
* 📥 Recepção de dados em tempo real
* 📊 Envio automático de dados para o CODAP
* 🧪 Geração de dados simulados para testes
* 📋 Log visual dos dados recebidos
* 🟢 Indicador de status da conexão
* 🔄 Fila de envio (caso o CODAP ainda não esteja disponível)
* 💻 Modo standalone (funciona fora do CODAP)

---

## 🧠 Tecnologias utilizadas

* JavaScript (Vanilla)
* HTML5 + CSS (Tailwind)
* MQTT (`mqtt.js`)
* CODAP Plugin API
* iframe-phone

---

## 📂 Estrutura do projeto

```id="1lqg5q"
PluginCODAP/
│── index.html              # Interface do plugin
│── plugin.js               # Lógica principal (MQTT + CODAP)
│── codap-plugin-api.js     # API de comunicação com CODAP
│── iframe-phone.js         # Comunicação com o CODAP
│── README.md
```

---

## ⚙️ Como executar

1. Clone o repositório:

```bash id="a3e2c9"
git clone https://github.com/vithoriaCabreira/PluginCODAP.git
```

2. Acesse a pasta:

```bash id="x91k2p"
cd PluginCODAP
```

3. Abra o arquivo `index.html` no navegador

---

## 🔌 Integração com o CODAP

Quando executado dentro do CODAP, o plugin:

* Detecta automaticamente o ambiente
* Cria um **DataContext** chamado `GoGoBoardData`
* Envia os dados recebidos como novos itens

### Estrutura dos dados

| Campo     | Tipo     |
| --------- | -------- |
| timestamp | date     |
| board     | categori |
