## Conectando o Hardware (ESP32)

Se você for gravar o firmware em um microcontrolador, utilize estritamente estes parâmetros para garantir que o backend receba os dados.

**Dados de Conexão MQTT:**
* **Servidor (Broker):** `test.mosquitto.org`
* **Porta:** `1883` (TCP Padrão)
* **Tópico:** `sensores/rusty_weather/unb_211068459`
* **QoS:** 0 ou 1
* **User/Pass:** Deixar em branco (Broker Público).

**Exemplo de Payload Válido:**
O sistema espera um JSON com chaves exatas (case-sensitive).
```json
{
  "temperatura": 24.5,
  "pressao": 1015.2
}
** Era pra ter umidade mas queimamos o sensor. **