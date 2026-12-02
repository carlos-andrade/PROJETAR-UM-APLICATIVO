# Recomendação de Produto — Radar Portugal

**Data:** 2026-12-02  
**Estado:** Recomendação para aprovação; não é ainda uma decisão definitiva de produto.

## 1. Recomendação

Retomar e formalizar a direção anteriormente explorada de uma aplicação móvel **Radar Portugal**, para Android e iOS, centrada em informação rodoviária e alertas de condução.

A recomendação aproveita uma direção de produto já discutida anteriormente: centralizar informação sobre radares fixos, móveis e de velocidade média em Portugal, com pesquisa por estrada, mapa interativo, detalhes, favoritos, alertas e histórico.

## 2. Público-alvo inicial

- Condutores particulares em Portugal.
- Condutores profissionais e gestores de pequenas frotas.
- Escolas de condução, como segmento secundário.

## 3. Proposta de valor

Ajudar o condutor a consultar informação rodoviária relevante e a antecipar zonas de controlo de velocidade, com informação clara, contextual e atualizada.

A aplicação deve promover condução responsável e cumprimento dos limites legais. Não deve incentivar excesso de velocidade nem permitir que alertas sejam usados para contornar fiscalização.

## 4. Funcionalidades candidatas para o MVP

1. Mapa de Portugal com pontos de interesse rodoviário confirmados.
2. Fichas informativas de radares fixos e zonas de velocidade média, com fonte e data de atualização.
3. Pesquisa por estrada, localidade e área do mapa.
4. Navegação/alertas contextuais, sujeitos a validação técnica e legal.
5. Favoritos e trajetos guardados.
6. Cache offline de dados previamente sincronizados.
7. Reporte comunitário moderado, com mecanismos de validação, reputação e prevenção de abuso.

Radares móveis só devem ser apresentados quando existir uma base legal e uma fonte de informação fiável para o tipo de dado publicado. Não assumir disponibilidade de feed oficial em tempo real.

## 5. Arquitetura técnica preliminar

- **Cliente móvel:** Flutter como primeira opção a avaliar para partilha de código Android/iOS.
- **Backend:** API própria, se os requisitos de atualização, contas, sincronização e comunidade justificarem operação central.
- **Dados geográficos:** PostgreSQL com PostGIS.
- **Mapas:** selecionar fornecedor após comparação de cobertura, custos, licenças, atribuição e modo offline.
- **Notificações:** FCM/APNs, quando aplicável.
- **Infraestrutura:** Linux, com observabilidade e monitorização.

Estas são recomendações preliminares, não escolhas arquiteturais aprovadas. A decisão final deve resultar de prova de conceito e análise de requisitos.

## 6. Riscos e validações obrigatórias

- Confirmar enquadramento legal em Portugal para recolha, tratamento e divulgação de informação sobre fiscalização rodoviária.
- Confirmar direitos de utilização, redistribuição e atualização de cada fonte de dados.
- Não presumir que dados de radares móveis estão disponíveis em fonte oficial ou em tempo real.
- Avaliar privacidade e proteção de dados, especialmente se houver localização, histórico de trajetos ou reportes de utilizadores.
- Avaliar segurança durante a condução: interação mínima, áudio e ausência de estímulos visuais perigosos.
- Definir moderação e verificação de reportes comunitários.

## 7. Critérios para aprovação do produto

Antes de iniciar o desenvolvimento funcional:
1. Aprovar a proposta de valor e o público-alvo.
2. Validar fontes de dados e permissões de utilização.
3. Confirmar requisitos legais e de privacidade.
4. Definir o MVP e os critérios de aceitação.
5. Comparar Flutter com alternativas à luz dos requisitos reais.

## 8. Conclusão

Radar Portugal é a recomendação inicial por corresponder a uma direção previamente explorada e por ter um problema de utilização concreto. A recomendação deve ser aprovada ou rejeitada pelo proprietário do produto antes de ser convertida em escopo vinculativo.
