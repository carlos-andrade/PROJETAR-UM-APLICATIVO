# Registo de Decisões

Este documento contém decisões de produto, arquitetura e governação que condicionam o projeto.

## ADR-0001 — Repositório oficial

- **Estado:** Aprovado
- **Data:** 2026-12-02
- **Decisão:** Usar `carlos-andrade/PROJETAR-UM-APLICATIVO` como repositório oficial do projeto.
- **Branch principal:** `main`.
- **Motivo:** Centralizar documentação, requisitos, código, testes e histórico de evolução.

## ADR-0002 — Plataformas-alvo

- **Estado:** Aprovado
- **Data:** 2026-12-02
- **Decisão:** O produto deve ser concebido para execução em Android e iOS.
- **Consequência:** A seleção de tecnologia deve considerar ambas as plataformas desde o início.

## ADR-0003 — Política de registo das conversas

- **Estado:** Aprovado
- **Data:** 2026-12-02
- **Decisão:** Respostas e trabalho relevantes para o projeto serão consolidados em documentos versionados neste repositório.
- **Limite operacional:** Não há sincronização automática de todas as mensagens do chat. Cada atualização será gravada explicitamente e o resultado do commit será comunicado.

## ADR-0004 — Stack tecnológica

- **Estado:** Pendente
- **Decisão:** Nenhuma stack selecionada.
- **Critério:** Comparar alternativas após clarificar produto, integrações, requisitos offline, notificações, autenticação, hardware e competências de manutenção.

## ADR-0005 — Backend e persistência

- **Estado:** Pendente
- **Decisão:** Não está definido se será necessário backend próprio, BaaS ou aplicação local.
- **Critério:** Decidir com base em sincronização, colaboração, dados sensíveis, integrações, disponibilidade e custos.


## ADR-0006 — Direção de produto recomendada: Radar Portugal

- **Estado:** Proposta pendente de aprovação do utilizador
- **Data:** 2026-12-02
- **Proposta:** Retomar a direção Radar Portugal, uma aplicação móvel de informação rodoviária para Android e iOS.
- **Motivo:** É uma direção de produto previamente explorada, com público-alvo e funcionalidades candidatas identificáveis.
- **Limites:** Não autoriza ainda implementação funcional, nem confirma disponibilidade/legalidade de dados de radares móveis.
- **Referência:** [PRODUCT-RECOMMENDATION.md](PRODUCT-RECOMMENDATION.md)
