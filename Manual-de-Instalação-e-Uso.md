# 📖 Manual de Instalação, Uso e Deploy

Bem-vindo ao guia de operação do **Rusty Weather**. Este documento cobre desde a execução local até o deploy na nuvem e a simulação de sensores em diferentes sistemas operacionais.

---

## ⚙️ 1. Pré-requisitos do Sistema

O projeto funciona tanto em Linux quanto Windows, mas requer ferramentas específicas.

### 1.1 Linux (Ubuntu/Debian)
Instale as ferramentas de build e o cliente MQTT:
```bash
sudo apt update
sudo apt install build-essential mosquitto-clients -y
```
### 1.2 Windows
Rust: Baixe e instale o rustup-init.exe em [rust-lang.org](https://www.rust-lang.org/tools/install).

Mosquitto: Baixe o instalador em [mosquitto.org](https://mosquitto.org/download/) para ter acesso aos comandos de terminal.

Visual Studio Build Tools: Necessário para compilar C++ no Rust.

### 1.3 Linguagem Rust (Geral)
Instale a toolchain oficial:

```bash
curl --proto '=https' --tlsv1.2 -sSf [https://sh.rustup.rs](https://sh.rustup.rs) | sh
source "$HOME/.cargo/env"

Para verificar a instalação, rode rustc --version.
```

## 🚀 2. Instalação e Execução Local
### 2.1 Clonar o Repositório
Baixe o código fonte para sua máquina local:

```bash
git clone [https://github.com/JonasdeSouza/rusty-weather.git](https://github.com/JonasdeSouza/rusty-weather.git)
cd rusty-weather
```
### 2.2 Compilar e Rodar
O projeto está configurado para conectar automaticamente ao broker público (test.mosquitto.org).

```bash
cargo run
```
Nota: A primeira execução pode demorar alguns minutos para compilar as dependências.

Saída esperada:

```plaintext
Compiling dashboard_iot v0.1.0 (...)
Servidor Web rodando na nuvem (Porta 3000)
```
Agora acesse: [http://localhost:3000]

## ☁️ 3. Deploy na Nuvem (Render.com)
Para colocar o projeto online 24/7:

Crie um Web Service no Render conectado ao seu repositório.

Use as seguintes configurações de Build:

Runtime: Rust

Root Directory: dashboard (⚠️ Importante: o código não está na raiz)

Build Command: cargo build --release

Start Command: ./target/release/dashboard_iot

Adicione a Variável de Ambiente:

PORT = 3000

## 🧪 4. Simulando Sensores (Testes)
Para ver o dashboard atualizar (seja local ou no Render), você deve enviar dados para o Broker Público no tópico exclusivo do projeto.

Parâmetros Obrigatórios:

Broker: test.mosquitto.org

Tópico: sensores/rusty_weather/unb_211068459

Opção A: Linux / MacOS (Terminal)
O Bash lida bem com JSON simples.

```bash
mosquitto_pub -h test.mosquitto.org -t sensores/rusty_weather/unb_211068459 -m '{"temperatura": 24.5, "umidade": 55.0, "pressao": 1013.0}'
```
Opção B: Windows (PowerShell) ⚠️
O PowerShell quebra o formato JSON se não usar a sintaxe especial --%. Execute na pasta de instalação do Mosquitto:

```powershell
./mosquitto_pub.exe --% -h test.mosquitto.org -t sensores/rusty_weather/unb_211068459 -m "{\"temperatura\": 24.5, \"umidade\": 55.0, \"pressao\": 1013.0}"
```
Alternativa: Use o Prompt de Comando (CMD) se o PowerShell falhar.

Opção C: Interface Gráfica (Recomendada)
Utilize o [MQTT Explorer](http://mqtt-explorer.com/):

Conecte em test.mosquitto.org.

Publique no tópico acima.

Payload (JSON): {"temperatura": 25.0, "umidade": 60.0, "pressao": 1013.0}.
