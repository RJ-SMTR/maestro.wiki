Capturas:

Os dados geoespaciais, tanto SPPO quanto BRT, são capturados a cada 1 minuto usando as pipelines `br_rj_riodejaneiro_onibus_gps` e `br_rj_riodejaneiro_brt_gps`, cujo código está disponível dentro de `repositories/capturas/` nos arquivos `registros.py`.

Descrição das pipelines:
* Os dados são capturados das respectivas API's usando `requests`. Para cada requisição, definimos um timeout de 60s. Chamamos este passo de `get_raw()`. Além de fazer uma requisição para a API, o get_raw() gera uma timestamp no momento da requisição que será utilizada nos passos posteriores.
* Após salvar localmente os dados requisitados (`save_raw_local`), um pré-tratamento é realizado nos dados. Nesse passo, adicionamos um campo novo à tabela de registros chamado `timestamp_captura`, cujo valor é a timestamp gerada ao baixar os dados em get_raw.
* Os dados são salvos localmente na máquina virtual, é feito o upload para o BigQuery, no projeto rj-smtr, numa tabela chamada `registros`, dentro do respectivo dataset (br_rj_riodejaneiro_<onibus / brt>_gps).

Tratamento dos dados após a captura:
* Após criar a tabela de registros, o tratamento posterior é feito usando Standard SQL disponível ao BigQuery. O primeiro passo desse tratamento é retirar os registros de veículos que estejam parados nas garagens e de pontos outliers que estejam fora dos limites do munícipio do Rio de Janeiro. O resultado desse tratamento é salvo na tabela `registros_tratada`



