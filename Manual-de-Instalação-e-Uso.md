# Manual de Uso

Este guia cobre a instalação em ambiente Linux (Ubuntu/Debian), conforme especificado nos requisitos do projeto.

## 📋 Pré-requisitos

1.  **Rust & Cargo:** Compilador e gerenciador de pacotes.
2.  **GCC/Build-essential:** Para o linker.
3.  **Mosquitto:** Broker MQTT.

### Passo 1: Instalação das Dependências

Abra o terminal e execute:

```bash
# Ferramentas de sistema e Broker MQTT
sudo apt update && sudo apt install build-essential mosquitto mosquitto-clients -y
```
# Instalação do Rust (Oficial)
```bash
curl --proto '=https' --tlsv1.2 -sSf [https://sh.rustup.rs](https://sh.rustup.rs) | sh
source "$HOME/.cargo/env"
```

# ▶️ Executando o Projeto

    Clone o Repositório:
    ```bash

git clone [https://github.com/JonasdeSouza/rusty-weather.git](https://github.com/JonasdeSouza/rusty-weather.git)
cd rusty-weather
```
Inicie a Aplicação:
```bash

    cargo run
```
    Aguarde a compilação. Você verá a mensagem: Dashboard v2 rodando em http://localhost:3000

# 🧪 Como Testar (Simulação de Sensores)

Como não temos um ESP32 físico conectado no momento, simulamos o envio de dados via terminal.

    Mantenha o cargo run rodando em um terminal.

    Abra o navegador em http://localhost:3000.

    Abra um segundo terminal e envie dados:

```bash

# Simula um dia quente e seco
mosquitto_pub -h localhost -t sensores/esp32 -m '{"temperatura": 32.5, "umidade": 45.0, "pressao": 1008.0}'

# Simula um dia frio e chuvoso
mosquitto_pub -h localhost -t sensores/esp32 -m '{"temperatura": 18.2, "umidade": 95.0, "pressao": 1015.5}'
```
Observe o Dashboard atualizar instantaneamente no navegador.

