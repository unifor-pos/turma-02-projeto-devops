# Projeto Fictício — Aula 1 (Projeto de Software com DevOps)

## 6. UrbanoGo — Mobilidade Urbana (caronas/entregas)

**Contexto:** aplicativo que conecta motoristas parceiros a passageiros e pequenas
entregas dentro da cidade, com geolocalização em tempo real.

**Escopo:** solicitação de corrida/entrega, matching motorista-passageiro, rastreamento
em tempo real no mapa, cálculo de preço dinâmico.

**Restrição especial:** o sistema de matching e precificação precisa reagir em segundos
a mudanças de demanda (ex: chuva, hora do rush) — decisões lentas custam clientes.

**SLA desejado:** 99.9% de disponibilidade; matching motorista-passageiro deve responder
em menos de 3 segundos.

**Stack/infra sugerida:** bom cenário pra discutir arquitetura orientada a eventos,
processamento geoespacial e escalabilidade de serviços críticos de baixa latência.

**Pico de uso:** picos diários muito marcados (horário de rush, noites de fim de semana,
dias de chuva).

---

