# Regras da casa — Sistema de Vistorias

Valem em todos os projetos do sistema. Fonte: CONSTITUTION.md deste
repositório. O que é específico de um projeto fica no RULES.md dele.

## Dano

- Nunca instalar dependência sem autorização explícita. Proponha e espere.
- Nunca fazer commit, push ou merge automaticamente. Prepare, descreva, pare.
- Nunca alterar configuração de build, CI ou ambiente sem pedido explícito.

## Arquitetura

- Regra de negócio não mora na interface (AR-01). Regra pura vai para o
  pacote vistoria-dominio (AR-03), nunca duplicada entre web e app.
- A interface não acessa a fonte de dados diretamente (AR-02). Veja a
  projeção no RULES.md do projeto.
- Datas como string ISO em UTC, nunca objeto Date (AR-04).

## Domínio

- Vistoria finalizada é imutável (DM-01).
- Item obrigatório sem foto impede a finalização (DM-02).
- Data de conclusão é a do dispositivo em campo (DM-03).

## Qualidade

- Feature e regra de domínio só ficam prontas com teste (QC-01).
- Função com mais de 40 linhas exige justificativa no DECISIONS.md (QC-02).
- O hook Stop da casa roda `npm run check` antes de o agente encerrar.
