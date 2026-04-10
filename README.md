# Sistema-Alerta-de-Enchente

# 🌊 Sistema de Alerta de Enchentes com Arduino e IoT

## 📌 Descrição do Projeto

Este projeto consiste no desenvolvimento de um sistema inteligente de monitoramento e alerta de enchentes utilizando Arduino e Internet das Coisas (IoT). A solução foi criada em equipe com o objetivo de detectar o aumento do nível da água em tempo real e emitir alertas preventivos para reduzir riscos à população.

O sistema realiza a coleta de dados por meio de sensores, processa essas informações em um microcontrolador e transmite os dados via internet utilizando protocolo MQTT, permitindo o monitoramento remoto.

---

## 🎯 Objetivos

* Monitorar o nível da água em áreas de risco
* Emitir alertas sonoros e visuais em situações críticas
* Enviar dados em tempo real para uma plataforma de monitoramento
* Aplicar conceitos de IoT, automação e comunicação de dados

---

## 🛠️ Tecnologias Utilizadas

* Arduino / ESP8266
* Linguagem C/C++ (Arduino IDE)
* Protocolo MQTT
* Sensores ultrassônicos (medição de distância)
* LEDs e buzzer (alertas)
* Wi-Fi (conectividade)

---

## ⚙️ Funcionamento do Sistema

1. O sensor ultrassônico mede a distância entre o dispositivo e o nível da água.
2. Os dados são processados pelo microcontrolador.
3. O sistema classifica o nível de risco (baixo, médio, alto).
4. LEDs indicam visualmente o estado atual.
5. Um buzzer é acionado em caso de risco elevado.
6. Os dados são enviados via MQTT para uma interface de monitoramento.

---

## 🚨 Níveis de Alerta

* 🟢 **Baixo risco**: Nível da água normal
* 🟡 **Médio risco**: Atenção necessária
* 🔴 **Alto risco**: Possível enchente (alerta ativado)

---

## 🌐 Comunicação e IoT

O sistema utiliza o protocolo MQTT para publicação dos dados coletados, permitindo:

* Monitoramento remoto
* Integração com dashboards
* Escalabilidade para múltiplos sensores

---

## 🧠 Aprendizados

Durante o desenvolvimento do projeto, foram aplicados e desenvolvidos conhecimentos em:

* Programação embarcada
* Comunicação via MQTT
* Integração de hardware e software
* Internet das Coisas (IoT)
* Trabalho em equipe e metodologia de projeto

---

## 📷 Estrutura do Projeto

```
📁 projeto-enchentes-iot
 ┣ 📂 codigo
 ┣ 📂 diagramas
 ┣ 📂 imagens
 ┗ README.md
```

---

## 🚀 Possíveis Melhorias

* Integração com aplicativo mobile
* Uso de sensores mais precisos
* Implementação de armazenamento em nuvem
* Sistema de notificações (SMS ou push)

---

## 👨‍💻 Autoria

Projeto desenvolvido em equipe como parte de atividade acadêmica no curso técnico de Desenvolvimento de Sistemas.

---

## 📄 Licença

Este projeto é de caráter acadêmico e educacional.

---

💡 *Este projeto demonstra habilidades práticas em IoT, programação e desenvolvimento de soluções tecnológicas para problemas reais.*

---

## 💻 Código Exemplo (ESP8266 + MQTT)

````markdown
```cpp
#include <ESP8266WiFi.h>
#include <PubSubClient.h>

// WiFi
const char* ssid = "SEU_WIFI";
const char* password = "SUA_SENHA";

// MQTT
const char* mqtt_server = "broker.hivemq.com";
WiFiClient espClient;
PubSubClient client(espClient);

// Pinos
#define TRIG D5
#define ECHO D6
#define LED_VERDE D1
#define LED_AMARELO D2
#define LED_VERMELHO D3
#define BUZZER D4

long duracao;
float distancia;

void setup() {
  Serial.begin(115200);
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
  pinMode(LED_VERDE, OUTPUT);
  pinMode(LED_AMARELO, OUTPUT);
  pinMode(LED_VERMELHO, OUTPUT);
  pinMode(BUZZER, OUTPUT);

  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  client.setServer(mqtt_server, 1883);
}

void reconnect() {
  while (!client.connected()) {
    if (client.connect("ESP8266Client")) {
      Serial.println("Conectado ao MQTT");
    } else {
      delay(2000);
    }
  }
}

float medirDistancia() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  duracao = pulseIn(ECHO, HIGH);
  distancia = duracao * 0.034 / 2;
  return distancia;
}

void loop() {
  if (!client.connected()) reconnect();
  client.loop();

  float nivel = medirDistancia();
  Serial.print("Distancia: ");
  Serial.println(nivel);

  String status;

  if (nivel > 30) {
    digitalWrite(LED_VERDE, HIGH);
    digitalWrite(LED_AMARELO, LOW);
    digitalWrite(LED_VERMELHO, LOW);
    digitalWrite(BUZZER, LOW);
    status = "BAIXO";
  } else if (nivel > 15) {
    digitalWrite(LED_VERDE, LOW);
    digitalWrite(LED_AMARELO, HIGH);
    digitalWrite(LED_VERMELHO, LOW);
    digitalWrite(BUZZER, LOW);
    status = "MEDIO";
  } else {
    digitalWrite(LED_VERDE, LOW);
    digitalWrite(LED_AMARELO, LOW);
    digitalWrite(LED_VERMELHO, HIGH);
    digitalWrite(BUZZER, HIGH);
    status = "ALTO";
  }

  client.publish("enchente/nivel", String(nivel).c_str());
  client.publish("enchente/status", status.c_str());

  delay(2000);
}
````

````

---

## 📊 Exemplo de Tópicos MQTT

```markdown
- enchente/nivel   -> valor da distância medida
- enchente/status  -> nível de risco (BAIXO, MEDIO, ALTO)
````

---

