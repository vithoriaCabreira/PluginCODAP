# 📊 GoGoData — Plugin CODAP com MQTT

Este projeto implementa um **plugin para o CODAP (Common Online Data Analysis Platform)** que permite a **integração em tempo real com dispositivos GoGoBoard via protocolo MQTT**.

O plugin recebe dados de sensores publicados em um broker MQTT e os envia automaticamente para o CODAP, criando um fluxo contínuo de dados para análise.

---

## 🚀 Funcionalidades

* 📡 Conexão com broker MQTT (HiveMQ Cloud)
* 📥 Recepção de dados em tempo real via tópicos MQTT (`plog/#`)
* 📊 Envio automático de dados para o CODAP
* 🧪 Geração de dados fake para testes
* 📋 Log visual dos dados recebidos
* 🟢 Indicador de status de conexão
* 🔄 Fila de envio caso o CODAP ainda não esteja disponível
* 💻 Modo standalone (funciona mesmo sem CODAP)

---

## 🧠 Tecnologias utilizadas

* JavaScript (Vanilla)
* HTML5 + CSS (Tailwind)
* MQTT (via `mqtt.js`)
* CODAP Plugin API
* iframe-phone (comunicação com CODAP)

---

## 📂 Estrutura do projeto

```
PluginCODAP/
│── index.html              # Interface do plugin
│── plugin.js               # Lógica principal (MQTT + CODAP)
│── codap-plugin-api.js     # API de comunicação com CODAP
│── iframe-phone.js         # Comunicação entre iframe e CODAP
│── README.md
```

---

## ⚙️ Como executar

1. Clone o repositório:

```bash
git clone https://github.com/vithoriaCabreira/PluginCODAP.git
```

2. Abra o projeto:

```bash
cd PluginCODAP
```

3. Execute:

* Abra o arquivo `index.html` no navegador

---

## 🔌 Integração com o CODAP

O plugin detecta automaticamente se está rodando dentro do CODAP.

Quando conectado:

* Cria automaticamente um **DataContext chamado `GoGoBoardData`**
* Estrutura de dados:

| Campo     | Tipo        |
| --------- | ----------- |
| timestamp | date        |
| board     | categorical |
| sensor    | categorical |
| value     | numeric     |

Os dados são enviados como novos itens para:

```
dataContext[GoGoBoardData].item
```

---

## 📡 Integração MQTT

* Broker: HiveMQ Cloud
* Protocolo: WebSocket Secure (`wss`)
* Tópico inscrito:

```
plog/#
```

### 📥 Formato esperado das mensagens

**Tópico:**

```
plog/{board}/{sensor}
```

**Payload:**

```
nomeGoGo luz=846.00
```

### 📤 Exemplo convertido:

```json
{
  "timestamp": "2026-03-22T12:00:00.000Z",
  "board": "gogo1",
  "sensor": "luz",
  "value": 846.00
}
```

---

## 🔄 Sistema de fila

Caso o CODAP ainda não esteja disponível:

* Os dados são armazenados em uma fila (`codapSendQueue`)
* Assim que o CODAP conecta, os dados são enviados automaticamente

---

## 🧪 Modo de teste

O botão **"Enviar Dados Fake"**:

* Gera 5 leituras simuladas
* Intervalo de 2 segundos
* Útil para testar integração sem MQTT

---

## 💡 Funcionamento interno

* O plugin usa `iframe-phone` para comunicação com o CODAP 
* A API `codapInterface` gerencia requisições e estado do plugin 
* A interface é construída com Tailwind e scripts carregados no HTML 
* A lógica principal de integração MQTT + CODAP está em `plugin.js` 

---

## 🖥️ Interface

O plugin possui:

* Botão de envio fake
* Indicador de status (verde/vermelho/cinza)
* Log de dados enviados
* Feedback em tempo real

---

## 🚧 Melhorias futuras

* Configuração dinâmica do broker MQTT
* Suporte a múltiplos DataContexts
* Gráficos em tempo real dentro do plugin
* Autenticação segura (remover credenciais hardcoded)
* Filtros por sensor ou board

---

## ⚠️ Segurança

Atualmente, o projeto contém credenciais MQTT no código:

```js
username: "admin"
password: "Gogoboard!1"
```

⚠️ Recomenda-se mover essas informações para variáveis de ambiente ou backend seguro.

---

## 👩‍💻 Autora

**Vithoria Cabreira**
Estudante de Engenharia da Computação

🔗 GitHub: https://github.com/vithoriaCabreira

---

## 📄 Licença

Este projeto pode ser utilizado para fins acadêmicos e educacionais.

---

⭐ Se este projeto te ajudou, considere dar um star!
