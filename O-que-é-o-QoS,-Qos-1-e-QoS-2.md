__**MQTT QoS (Qualidade de Serviço):**__

**QoS 0:** Entrega "no máximo uma vez", sem garantia de recebimento. Mais rápido, menos confiável.
Exemplo: Leitura de sensores onde a perda de uma leitura não afeta o sistema.

**QoS 1:** Entrega "pelo menos uma vez", com possível duplicação. Balanceia desempenho e confiabilidade.
Exemplo: Enviar comandos para um dispositivo, como ligar/desligar uma luz, onde duplicação não é crítica.

**QoS 2:** Entrega "exatamente uma vez", sem perda ou duplicação. Mais confiável, porém mais lento.
Exemplo: Transações críticas, como controle de portas ou transações financeiras, onde duplicação é inaceitável.