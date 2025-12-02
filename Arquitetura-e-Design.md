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
```
# 🧠 Decisões Técnicas

## 1. Gerenciamento de Memória (Arc<Mutex>)

Para permitir que o Loop MQTT escreva dados e o Servidor Web leia dados simultaneamente, utilizamos:

    Arc (Atomic Reference Counting): Permite que múltiplos componentes possuam referência ao mesmo local de memória.

    Mutex (Mutual Exclusion): Garante que apenas uma thread altere os dados por vez, prevenindo Data Races.

## 2. Runtime Assíncrono (Tokio)

O Rust não possui runtime nativo. Escolhemos o Tokio por ser o padrão da indústria, permitindo gerenciar milhares de conexões com poucas threads de sistema operacional (Green Threads).
## 3. Protocolo de Dados

Utilizamos JSON para portabilidade. A validação é feita via tipagem estática do Rust (serde), rejeitando payloads incompletos automaticamente.
