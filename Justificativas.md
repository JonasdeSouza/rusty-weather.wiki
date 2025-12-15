# Justificativas Técnicas e Decisões de Arquitetura

Este documento detalha as decisões de engenharia adotadas no desenvolvimento do projeto **Rusty Weather**, fundamentando a escolha da stack tecnológica, os padrões de arquitetura e as metodologias de desenvolvimento em comparação com alternativas tradicionais de mercado.

---

## 1. Justificativas por Domínio de Avaliação

### 1.1. Arquitetura de Software
**Decisão:** Arquitetura Orientada a Eventos (Event-Driven) com Estado Compartilhado.

**Justificativa:**
O sistema foi projetado com baixo acoplamento, dividindo-se em dois componentes autônomos: o Produtor (ESP32) e o Consumidor (Backend Rust).

* **Protocolo MQTT:** A adoção do protocolo MQTT elimina a dependência temporal direta entre o hardware e o servidor. O sensor mantém a capacidade de publicar dados independentemente do estado momentâneo do servidor, assegurando resiliência na comunicação.
* **Gestão de Estado (Shared State):** Implementou-se o padrão de memória compartilhada com proteção de acesso (`Arc<Mutex>`). Esta abordagem permite que o Servidor Web acesse o estado mais recente da aplicação para responder a requisições HTTP sem bloquear a *thread* responsável pelo processamento de novos dados recebidos via MQTT.

### 1.2. Boas Práticas de Codificação
**Decisão:** Adoção estrita de *Rust Idioms* e Tipagem Estática Forte.

**Justificativa:**
O desenvolvimento priorizou a segurança, a previsibilidade e a manutenibilidade do código.

* **Tratamento de Erros:** Eliminou-se o uso de exceções não tratadas e valores nulos. O sistema utiliza os tipos `Result<T, E>` e `Option<T>` nativos do Rust, o que obriga o tratamento explícito de falhas (como JSON inválido) em tempo de compilação.
* **Imutabilidade:** Seguindo o paradigma da linguagem, as variáveis são imutáveis por padrão, reduzindo significativamente a ocorrência de efeitos colaterais indesejados.
* **Análise Estática:** O código foi submetido à auditoria via `cargo clippy`, garantindo conformidade com os padrões de performance e estilo da comunidade Rust.

### 1.3. Ferramentas e Infraestrutura (DevOps)
**Decisão:** Automação via Cargo e CI/CD na plataforma Render.

**Justificativa:**

* **Build System Unificado:** A utilização do **Cargo** centraliza a gestão de dependências, compilação e testes, eliminando a complexidade de *Makefiles* e a gestão manual de bibliotecas externas, comum em ambientes C/C++.
* **Deploy Contínuo:** A integração com a plataforma **Render** automatiza o ciclo de vida da aplicação. O pipeline configurado dispara a compilação otimizada (`--release`) e a substituição do container em produção a cada atualização na branch principal, mitigando erros humanos no processo de implantação.

### 1.4. Interface e Experiência (UX)
**Decisão:** Server-Side Rendering (SSR) via framework Axum.

**Justificativa:**
Para um dashboard IoT focado na visualização ágil de métricas, o SSR demonstrou-se mais eficiente que *Single Page Applications* (SPA).

* **Performance:** A renderização do HTML ocorre no backend, reduzindo a carga de processamento no navegador do cliente.
* **Responsividade:** A interface utiliza CSS Flexbox para adaptação fluida a diferentes resoluções de tela (Desktop e Mobile).
* **Feedback de Status:** A exibição do *Timestamp* da última leitura permite ao usuário verificar a integridade da conexão com o sensor em tempo real.

### 1.5. Testes e Validação
**Decisão:** Validação em Tempo de Compilação e Simulação de Integração.

**Justificativa:**

* **Segurança de Tipos:** O compilador do Rust atua como a primeira camada de verificação, impedindo erros de tipagem (ex: operações inválidas entre tipos numéricos e textuais) antes da execução.
* **Testes de Integração:** A robustez do backend foi validada através da injeção de falhas e dados extremos via CLI (`mosquitto_pub`), simulando cenários de desconexão de rede e payloads corrompidos antes da integração com o hardware físico.

### 1.6. Desempenho e Recursos
**Decisão:** Runtime Assíncrono (`Tokio`) e Otimização de Binário.

**Justificativa:**

* **Modelo Assíncrono:** Diferente de servidores que instanciam uma *Thread* de SO por requisição (elevando o consumo de RAM), o modelo assíncrono do Rust permite gerenciar milhares de conexões simultâneas (MQTT/HTTP) utilizando *Green Threads*. Isso é ideal para ambientes de nuvem com recursos limitados.
* **Compilação Release:** O binário final é gerado com otimizações de nível de montagem (LLVM), removendo símbolos de debug e aplicando *inlining* de funções para maximizar a performance.

---

## 2. Comparativo Técnico: Rust vs. C

Embora ambas sejam linguagens de sistema de baixo nível, a escolha do Rust visa mitigar falhas históricas de segurança presentes na linguagem C, críticas em sistemas conectados à internet.

| Critério | Linguagem C (Tradicional) | Linguagem Rust (Adotada) | Impacto no Projeto |
| :--- | :--- | :--- | :--- |
| **Gestão de Memória** | **Manual:** Requer alocação e liberação explícita. Propenso a vazamentos de memória e erros de segmentação. | **Automática (Ownership):** O compilador gerencia o tempo de vida da memória sem necessidade de Garbage Collector. | Elimina a possibilidade de travamento do servidor por vazamento de memória a longo prazo. |
| **Concorrência** | **Complexa:** Condições de corrida (*Data Races*) são falhas comuns e difíceis de diagnosticar. | **Segura (Fearless Concurrency):** O compilador impede o compartilhamento inseguro de dados entre threads. | Essencial para a execução simultânea dos loops MQTT e HTTP sem corrupção de dados. |
| **Abstrações** | **Baixo Nível:** Estruturas de dados complexas exigem implementação manual. | **Custo Zero:** Oferece abstrações de alto nível (Iteradores, Async) com a mesma performance de código baixo nível. | Aumento da produtividade e redução de *bugs* lógicos no backend. |
| **Segurança** | **Baixa:** Vulnerável a *Buffer Overflows* e ataques de injeção de memória. | **Alta:** *Memory Safety* garantida matematicamente pelo compilador. | Proteção robusta contra dados malformados ou maliciosos recebidos via rede. |
| **Ecossistema** | **Fragmentado:** Dependência de bibliotecas do sistema e *Makefiles*. | **Centralizado:** O gerenciador `Cargo` unifica dependências, build e documentação. | Facilidade na integração de bibliotecas modernas (JSON, Async, MQTT). |

### Exemplo Prático de Segurança

**C (Vulnerável):**
```c
char buffer[10];
// Risco crítico: Se a entrada exceder 10 bytes, haverá corrupção de memória (Buffer Overflow).
gets(buffer);
```

**Rust (Seguro):**
```rust
let mut buffer = String::new();
// A memória é realocada dinamicamente conforme a necessidade, eliminando o risco de overflow.
std::io::stdin().read_line(&mut buffer).expect("Erro tratado");
```
## 3. Conclusão
A escolha da linguagem Rust proporciona a performance necessária para sistemas de tempo real, aliada às garantias de segurança de memória exigidas por aplicações modernas. Esta decisão assegura que o Rusty Weather opere como um sistema robusto, capaz de manter alta disponibilidade sem apresentar os erros de segmentação comuns em C ou as pausas de Garbage Collection presentes em linguagens interpretadas.


