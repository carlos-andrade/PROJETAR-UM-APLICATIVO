# Governação do Projeto

**Versão:** 1.0.0  
**Data:** 2026-12-02

## 1. Repositório oficial

Repositório: https://github.com/carlos-andrade/PROJETAR-UM-APLICATIVO  
Branch principal: `main`

A branch `main` é a referência oficial do projeto. Alterações devem ser pequenas, coerentes e rastreáveis. Não criar branches de trabalho sem necessidade ou autorização explícita quando o fluxo acordado exigir trabalho diretamente na principal.

## 2. Registo das conversas

O utilizador determinou que as respostas e o trabalho deste projeto sejam armazenados neste repositório.

Aplicação prática:
- Registar requisitos, decisões, hipóteses, especificações, planos, resultados de testes e entregáveis relevantes.
- Atualizar o documento de contexto da conversa após decisões ou blocos de trabalho relevantes.
- Não substituir um registo anterior sem preservar o histórico necessário.
- Identificar claramente o que está aprovado, pendente, proposto ou rejeitado.
- Não declarar sincronização automática ou integral de mensagens quando ela não ocorreu.

O repositório não recebe automaticamente cada mensagem da interface do chat. O assistente deve efetuar commits documentais explícitos sempre que as ferramentas e permissões disponíveis permitirem. Caso uma gravação falhe, deve informar o utilizador e fornecer o conteúdo ou indicar precisamente o que não foi guardado.

## 3. Qualidade documental

Cada documento técnico deve indicar, quando aplicável:
- Objetivo e escopo.
- Estado (proposto, aprovado, implementado, validado ou obsoleto).
- Versão e data.
- Pressupostos e dependências.
- Critérios de aceitação.
- Referências a requisitos e decisões relacionadas.

## 4. Código e alterações

- Preferir alterações pequenas e verificáveis.
- Não introduzir dependências sem justificar necessidade, manutenção e licença.
- Não guardar segredos, tokens, credenciais, chaves privadas ou dados pessoais reais.
- Usar ficheiros de exemplo e variáveis de ambiente documentadas.
- Exigir testes compatíveis com o impacto da alteração.
- Atualizar documentação quando o comportamento ou a arquitetura mudar.

## 5. Segurança e privacidade

- Aplicar princípio do menor privilégio.
- Minimizar dados pessoais recolhidos.
- Definir retenção, eliminação, exportação e controlo de acesso quando existir tratamento de dados.
- Proteger dados em trânsito e em repouso conforme o risco.
- Separar ambientes de desenvolvimento, teste e produção.
- Tratar logs como potencial fonte de exposição de dados.

## 6. Definition of Done

Uma tarefa só está concluída quando:
1. O resultado corresponde aos critérios de aceitação.
2. Testes adequados foram executados e o resultado está registado.
3. Não existem erros conhecidos relevantes omitidos.
4. Documentação afetada foi atualizada.
5. Alterações foram gravadas no repositório e o commit foi confirmado.

## 7. Gestão de decisões

Decisões que afetem arquitetura, dados, segurança, fornecedores ou experiência central do utilizador devem ser registadas em `DECISIONS.md`, com contexto, opções consideradas e consequências.
