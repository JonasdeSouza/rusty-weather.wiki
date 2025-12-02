# Arquitetura do Sistema

O projeto segue uma arquitetura orientada a eventos, desacoplando a ingestão de dados (MQTT) da visualização (HTTP).

## 🧩 Diagrama de Componentes (C4 Nível 2)

```mermaid
graph TD
    User((Usuário))
    Sensor((Sensor ESP32))
    
    subgraph "Ubuntu Host"
        Broker[Mosquitto MQTT Broker]
        
        subgraph "Rusty Weather App"
            MqttTask[Loop Assíncrono MQTT]
            SharedState[Estado Compartilhado<br/>Arc Mutex SensorData]
            WebServer[Axum Web Server]
        end
    end

    Sensor -->|Publica JSON| Broker
    Broker -->|Notifica| MqttTask
    MqttTask -->|Escrita Segura| SharedState
    User -->|HTTP GET /| WebServer
    WebServer -->|Leitura Segura| SharedState