## 1. Tabelas com tratamentos básicos 

- Definição: `<nome_original>_tratada`
- Manter no dataset original e nomear a tabela com o nome da tabela original + `tratada`

Exemplos:
- `br_rj_riodejaneiro_gps_brt.registros_tratada`

### 1.1 Tabelas com agregações básicas. 

São tabelas com informações potencialmente usadas por muitos usuários. Como o número de veículos por hora de uma linha.
Essas tabelas normalmente derivam da `<nome_original>_tratada`

- Definição: `<nome_original>_agg_<unidades_agregadas>

Exemplos:
- `registros_agg_linha_hora`
- `registro_agg_veiculo_dia`

## 2. Tabelas com filtros temporais devem ter o filtro no nome. 

### 2.1 Para intervalos de algum ponto até hoje, usar o quantidade + unidade.

- Definição: `<qtdade>_<unidade>`
  - `<qtdade>` é um inteiro
  - `<unidade>` é um valor temporal:
    - minutos
    - horas
    - dias
    - meses
    - anos

Exemplos de sufixo:
- `_7_dias`
- `_12_horas`
- `_15_minutos`

### 2.2 Tabelas com intervalos fixos. 

- Definição: `<%Y %m %d %H %M %S>`
  - Quando há uma omissão da unidade, se assume que todo o intervalo omitido é contemplado.

Exemplos de sufixo:
- `_2021_01_10` &#8594; Registros do dia 2021-01-10
- `_2021_01_10_10` &#8594; Registros intre 10:00 e 10:59

## 3. Tabelas com tratamentos específicos que podem derivar de +1 dataset.

- Dashboards
- Projetos 
