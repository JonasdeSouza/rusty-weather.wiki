# 🦀 Rusty Weather Station

Bem-vindo à Wiki oficial do **Rusty Weather**, um sistema de monitoramento IoT de alta performance desenvolvido em **Rust**.

## 🎯 O Problema
Sistemas de monitoramento IoT tradicionais em linguagens interpretadas sofrem com latência e alto consumo de memória. O **Rusty Weather** propõe resolver isso utilizando a segurança de memória e a concorrência "sem custo" (zero-cost abstractions) do Rust.

## 💡 A Solução
Um backend híbrido que atua simultaneamente como:
1.  **Consumidor MQTT:** Processa leituras de sensores (Temperatura, Umidade, Pressão) em tempo real.
2.  **Servidor Web:** Exibe um Dashboard atualizado via HTTP.
3.  **Gerenciador de Estado:** Utiliza primitivas de sincronização (`Arc<Mutex>`) para garantir consistência de dados entre threads.

## 🚀 Funcionalidades Principais
* **Monitoramento em Tempo Real:** Atualização instantânea via protocolo MQTT.
* **Concorrência Segura:** Uso de `Tokio` para tarefas assíncronas.
* **Dashboard Visual:** Interface web limpa e responsiva.
* **Simulação Integrada:** Ferramentas para simular sensores ESP32 via CLI.

---
### Navegação
* [[Arquitetura e Design]] - Entenda como o sistema funciona por dentro.
* [[Manual de Instalação e Uso]] - Como rodar o projeto na sua máquina.
* [[Guia de Desenvolvimento]] - Documentação técnica para contribuidores.
* [[Conexão do Hardware (ESP32)]] - Como conectar usando o Protocolo MQTT na plaquinha.