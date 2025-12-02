# 📖 Manual de Instalação e Uso

Bem-vindo ao guia de operação do **Rusty Weather**. Este documento contém todas as etapas necessárias para configurar o ambiente, compilar o projeto e executar a simulação de sensores no Linux (Ubuntu/Debian).

---

## ⚙️ 1. Pré-requisitos do Sistema

Antes de iniciar, certifique-se de que seu sistema possui as dependências básicas instaladas.

### 1.1 Ferramentas de Build e Broker MQTT

O projeto necessita do `build-essential` para linkagem e do `mosquitto` para gerenciar as mensagens IoT.

```bash
sudo apt update
sudo apt install build-essential mosquitto mosquitto-clients -y
```
### 1.2 Linguagem Rust

Instale a toolchain oficial do Rust (Rustup):

```bash
curl --proto '=https' --tlsv1.2 -sSf [https://sh.rustup.rs](https://sh.rustup.rs) | sh
source "$HOME/.cargo/env"
```

Para verificar a instalação, rode rustc --version.

## 🚀 2. Instalação e Execução

### 2.1 Clonar o Repositório

Baixe o código fonte para sua máquina local:

```bash
git clone [https://github.com/JonasdeSouza/rusty-weather.git](https://github.com/JonasdeSouza/rusty-weather.git)
cd rusty-weather
```

### 2.2 Compilar e Rodar

Execute o comando abaixo para baixar as crates (bibliotecas), compilar o binário e iniciar o servidor:

```bash
cargo run
```

A primeira execução pode demorar alguns minutos para compilar as dependências.

Saída esperada no terminal:
```Plaintext

   Compiling dashboard_iot v0.1.0 (...)
    Finished dev [unoptimized + debuginfo] target(s) in 2.34s
     Running `target/debug/dashboard_iot`
Servidor Web rodando em http://localhost:3000
```

## 🖥️ 3. Visualizando o Dashboard

    Mantenha o terminal rodando o cargo run.

    Abra seu navegador preferido (Firefox, Chrome, Brave).

    Acesse o endereço: http://localhost:3000.

Você verá os cartões de Temperatura, Umidade e Pressão aguardando dados (valores iniciais zerados).

## 🧪 4. Simulando Sensores (Testes)

Como este projeto utiliza uma arquitetura desacoplada via MQTT, você pode simular um dispositivo ESP32 enviando dados pelo terminal.

    Abra um novo terminal (mantenha o servidor rodando no primeiro).

    Envie um payload JSON de teste usando o mosquitto_pub:

### Cenário 1: Dia Ameno

```bash
mosquitto_pub -h localhost -t sensores/esp32 -m '{"temperatura": 24.5, "umidade": 55.0, "pressao": 1013.0}'
```

### Cenário 2: Alerta de Calor

```bash
mosquitto_pub -h localhost -t sensores/esp32 -m '{"temperatura": 35.2, "umidade": 30.0, "pressao": 1009.5}'
```

    Resultado: Observe que o Dashboard no seu navegador atualiza os valores instantaneamente sem precisar recarregar a página (F5), graças à atualização do estado em memória.
