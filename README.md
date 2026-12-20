# Atividade usando o DIO Agent

Conforme os requisitos da atividade, o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) é transformado para analisar vulnerabilidades: coletando contexto antes de agir, avaliando impacto, probabilidade e severidade, e orientando correção e validação.

## Especialização do agente

Neste projeto, especializei o agente base da DIO para análise defensiva de vulnerabilidades para limitar respostas genéricas, que costumam pular direto para comandos ou correções sem checar o ambiente, a exposição ou os dados envolvidos.

Com a especialização, o agente segue um raciocínio estruturado:

1. Pergunta o contexto;

2. Avalia impacto, probabilidade e severidade;

3. Mapeia a falha e propõe correção com validação.

## Arquivos criados e alterados

| Arquivo | Ação | Finalidade | 
| ----- | ----- | ----- | 
| `skills/vulnerability-analysis/SKILL.md` | Criado | Roteiro com `name`, `description`, coleta de contexto, classificação de risco e regras defensivas. | 
| `agent/knowledge/security-basics.md` | Criado | Base conceitual com vulnerabilidade, ameaça, risco, tríade CIA e boas práticas. | 
| `agent/persona.md` | Alterado | Trecho adicionando postura de mentor de cibersegurança. | 
| `AGENTS.md` | Alterado | Nova linha na tabela de skills para rotear pedidos de análise de vulnerabilidade para `vulnerability-analysis`. | 

## Melhoria escolhida

Adotei a padronização do formato de análise na skill `vulnerability-analysis`: toda avaliação retorna sempre os mesmos campos (Contexto → Impacto → Probabilidade → Severidade → Referência/Técnica → Correção sugerida → Validação). Isso permite comparar casos distintos, como um `app.py` com SQL Injection e um servidor Ubuntu de laboratório exposto, com critérios consistentes.

## Como rodar o agente no Hermes

1. Clone o repositório e entre na pasta raiz:

   ```
   git clone https://github.com/FelipeGSocolowski/dio-agent-ciberseguranca.git
   cd dio-agent-ciberseguranca
   ```

2. Com o **Hermes** instalado, execute no terminal **dentro da pasta do projeto**:

   ```
   hermes
   ```