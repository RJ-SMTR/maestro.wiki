## 0. Datasets e tabelas com dados "brutos"

Toda nomeação deve seguir a ontologia do [Base dos Dados](https://basedosdados.github.io/mais/style_data/#nomea%C3%A7%C3%A3o-de-bases-e-tabelas)

## 1. Tabelas com tratamentos básicos 

- Definição: `<nome_original>_tratada`
- Manter no dataset original e nomear a tabela com o nome da tabela original + `tratada`

Exemplos:
- `registros_tratada`

### 1.1 Tabelas com agregações básicas. 

São tabelas com informações potencialmente usadas por muitos usuários. Como o número de veículos por hora de uma linha.
Essas tabelas normalmente derivam da `<nome_original>_tratada`

- Definição: `<nome_original>_agg_<unidades_agregadas>`
- Manter no dataset original

Exemplos:
- `registros_agg_linha_hora`
- `registro_agg_veiculo_dia`

## 2. Tabelas com filtros temporais devem ter o filtro no nome. 

### 2.1 Para intervalos de algum ponto até hoje, usar o quantidade + unidade.

- Definição: `<nome_tabela>_<qtdade>_<unidade>`
  - `<qtdade>` é um inteiro
  - `<unidade>` é um valor temporal:
    - minutos
    - horas
    - dias
    - meses
    - anos

Exemplos de sufixo:
- `registros_tratada_7_dias`
- `registros_tratada_12_horas`
- `registros_tratada_15_minutos`

### 2.2 Tabelas com intervalos fixos. 

- Definição: `<%Y %m %d %H %M %S>`
  - Quando há uma omissão da unidade, se assume que todo o intervalo omitido é contemplado.

Exemplos de sufixo:
- `_2021_01_10` &#8594; Registros do dia 2021-01-10
- `_2021_01_10_10` &#8594; Registros intre 10:00 e 10:59

## 3. Tabelas com tratamentos intermediários que não serão usadas por usuários.

Algumas tabelas são resultados intermediários para chegar em na tabela final. Por exemplo, para 
calcular a velocidade dos veículos é necessário criar uma tabela intermediária para chegar na
tabela tratada final.

- Definição: `inter_<nome_original>_<descricao>

Exemplos: 
- `inter_registros_velocidade`

## 4. Datasets e Tabelas de projetos e dashboards

No caso de dashboards, algumas visões serão necessárias exclusivamente para o dashboard. Por exemplo, os últimos 8 dias
de registros de gps. Essa é uma tabela com pouco uso fora desse caso específico.

No caso de projetos, tabelas podem ser criadas dentro de um contexto específico. Por exemplo, a aplicação para gerar a 
matriz OD terá várias tabelas que vem agregações, consultas e procedimentos. Nesse caso, todas específicas desse projeto

- Definicão:
`dashboard_<nome_dashboard>`
`projeto_<nome_projeto>`

Exemplos:
- `dashboard_monitoramento_brt`
- `projeto_matrix_od`


