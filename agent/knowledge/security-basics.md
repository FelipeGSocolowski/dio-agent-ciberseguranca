# Fundamentos de Segurança (security-basics)

## Conceitos Essenciais
- **Vulnerabilidade:** fraqueza em código, configuração, processo ou infraestrutura que pode ser explorada.
- **Ameaça:** qualquer agente, evento ou circunstância capaz de explorar uma vulnerabilidade e causar dano.
- **Risco:** combinação entre a **probabilidade** de uma ameaça explorar uma vulnerabilidade e o **impacto** que isso causaria.

## Tríade CIA
- **Confidencialidade:** garantir que informações sejam acessadas apenas por quem tem autorização.
- **Integridade:** garantir que dados e sistemas não sejam alterados ou corrompidos de forma indevida.
- **Disponibilidade:** garantir que serviços e dados estejam acessíveis quando necessário.

## Boas Práticas Mínimas
- **Consultas parametrizadas (Prepared Statements):** nunca concatenar entrada de usuário diretamente em comandos SQL.
- **Validação de entrada:** tratar todo dado vindo do usuário ou da rede como não confiável.
- **Menor privilégio:** conceder apenas as permissões estritamente necessárias a usuários, serviços e contas.
- **Isolamento de laboratório:** realizar testes e validações apenas em ambientes próprios, controlados e sem dados reais de terceiros.