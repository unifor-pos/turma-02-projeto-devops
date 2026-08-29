# Projeto Fictício — Aula 1 (Projeto de Software com DevOps)

## 2. VidaConecta — Telemedicina

**Contexto:** plataforma que conecta pacientes a médicos por consulta em vídeo, com
histórico clínico compartilhado entre profissionais.

**Escopo:** agendamento de consulta, videochamada, prontuário eletrônico do paciente,
prescrição digital.

**Restrição especial:** dados de saúde são dado sensível (LGPD) — exige controle de acesso
rígido, criptografia em repouso e em trânsito, e consentimento explícito do paciente para
compartilhamento entre médicos.

**SLA desejado:** 99.9% de disponibilidade; videochamada não pode ter mais que 1% de taxa
de queda de conexão.

**Stack/infra sugerida:** serviço de vídeo em tempo real (WebRTC ou similar) desacoplado
do resto do sistema; storage separado e mais protegido para prontuário.

**Pico de uso:** uso distribuído ao longo do dia comercial, com picos em horários de
almoço e fim de tarde.

---

