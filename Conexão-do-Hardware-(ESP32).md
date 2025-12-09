# Conectando o Hardware (ESP32)

Esta página guia você na configuração do firmware do ESP32 para enviar dados ao Dashboard Rusty Weather.

## 🔌 Parâmetros de Conexão (Obrigatórios)

Para que o ESP32 converse com o Backend Rust, ele deve enviar os dados para o **mesmo endereço** e **mesmo tópico** configurados no `main.rs`.

| Parâmetro | Valor Exato |
| :--- | :--- |
| **Protocolo** | MQTT (TCP) |
| **Broker (Servidor)** | `test.mosquitto.org` |
| **Porta** | `1883` |
| **Tópico de Publicação** | `sensores/rusty_weather/unb_211068459` |
| **QoS** | 0 ou 1 |
| **Usuário/Senha** | (Deixar em branco) |

## 📡 Exemplo de Código (Arduino C++)

Abaixo um snippet funcional utilizando a biblioteca `PubSubClient`.

```cpp
#include <WiFi.h>
#include <PubSubClient.h>

// Configurações de Rede
const char* ssid = "SUA_REDE_WIFI";
const char* password = "SUA_SENHA_WIFI";

// Configurações do Broker (IGUAIS AO RUST)
const char* mqtt_server = "test.mosquitto.org";
const char* topic_name = "sensores/rusty_weather/unb_211068459";

WiFiClient espClient;
PubSubClient client(espClient);

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  
  client.setServer(mqtt_server, 1883);
}

void reconnect() {
  while (!client.connected()) {
    if (client.connect("ESP32_Client_Rust_Project")) {
      Serial.println("Conectado ao MQTT!");
    } else {
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  client.loop();

  // Simulando leitura de sensores (Substitua por dht.readTemperature(), etc)
  float temp = 25.0; 
  float umid = 60.0;
  float press = 1013.0;

  // Montando o JSON manual
  String payload = "{";
  payload += "\"temperatura\": " + String(temp) + ",";
  payload += "\"umidade\": " + String(umid) + ",";
  payload += "\"pressao\": " + String(press);
  payload += "}";

  // Publicando no tópico específico
  client.publish(topic_name, payload.c_str());
  
  Serial.println("Enviado: " + payload);
  
  // Aguarda 5 segundos antes do próximo envio
  delay(5000);
}