# Plano de Qualidade

**Estado:** Baseline inicial

## 1. Estratégia de testes

A estratégia final dependerá da stack selecionada. O plano deverá incluir:

- Testes unitários da lógica de domínio.
- Testes de integração de persistência e APIs.
- Testes de interface dos fluxos críticos.
- Testes de compatibilidade em versões e dispositivos suportados.
- Testes de acessibilidade.
- Testes de segurança e privacidade proporcionais ao risco.
- Testes de desempenho, consumo de bateria e rede.
- Testes de instalação, atualização e recuperação de falhas.

## 2. Matriz de plataformas

Nenhum fluxo crítico será considerado validado apenas por ter sido executado numa plataforma. Android e iOS devem possuir evidência própria de validação.

## 3. Evidências

Cada ciclo de validação deve registar:
- Versão/build testada.
- Plataforma, versão do sistema e dispositivo.
- Casos executados.
- Resultado e evidência.
- Defeitos encontrados.
- Riscos residuais e decisão de release.

## 4. Critério de qualidade para release

- Critérios de aceitação cumpridos.
- Testes críticos aprovados em Android e iOS.
- Defeitos conhecidos classificados e aceites explicitamente.
- Privacidade e segurança revistas.
- Processo de rollback/suporte documentado.
