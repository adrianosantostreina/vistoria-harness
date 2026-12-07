# Constitution — Sistema de Vistorias

Regras inquebráveis de todos os projetos do sistema de vistorias. Esta é a
fonte única: os projetos não copiam estes artigos, apontam para cá. Cada
artigo tem código estável, citável em commits, revisões e regras, e um escopo.

## Arquitetura (AR)

AR-01  Regra de negócio não mora na interface — nem em componente, nem em
       tela. Escopo: todos.

AR-02  A interface não acessa a fonte de dados diretamente. Cada projeto
       projeta esta regra no próprio RULES.md (no web, componente não chama
       API; no app, tela não monta SQL). Escopo: todos.

AR-03  Web e app nunca duplicam regra de negócio. Regra pura, que vale nos
       dois, vive no pacote vistoria-dominio. Escopo: todos.

AR-04  Datas trafegam e são guardadas como string ISO em UTC, nunca como
       objeto Date. O app em campo roda em fusos diferentes, e Date
       serializa com o fuso local, causando divergência de um dia na
       sincronização. Escopo: todos.

AR-05  Todo dado nasce local primeiro. Nenhuma tela espera resposta de rede
       para funcionar — o aparelho pode ficar sem sinal a vistoria inteira.
       Escopo: app de campo.

## Qualidade (QC)

QC-01  Toda feature e toda regra de domínio têm teste antes de serem
       consideradas prontas. Escopo: todos.

QC-02  Nenhuma função ultrapassa 40 linhas sem justificativa registrada no
       DECISIONS.md do projeto. Escopo: todos.

## Domínio (DM)

DM-01  Vistoria finalizada é imutável. Nenhuma operação altera vistoria com
       status 'finalizada'.

DM-02  Item obrigatório sem foto impede a finalização. Validar antes de
       permitir a ação, não depois.

DM-03  Data de conclusão é sempre a do dispositivo em campo, capturada no
       momento da finalização. O vistoriador pode ficar horas sem sinal; a
       data do servidor registraria o momento do sync, não o do trabalho.
