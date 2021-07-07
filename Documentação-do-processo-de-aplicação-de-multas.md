Capturas:

Os dados geoespaciais, tanto do SPPO quanto do BRT, são capturados a cada 1 minuto usando as _pipelines_ `br_rj_riodejaneiro_onibus_gps` e `br_rj_riodejaneiro_brt_gps`, cujo código está disponível dentro de `repositories/capturas/` nos arquivos `registros.py`.

Descrição das pipelines:

* Os dados são capturados das respectivas API's usando `requests`. Para cada requisição, definimos um _timeout_ de 60s. Chamamos este passo de `get_raw`. Além de fazer uma requisição para a API, o _get_raw_ gera uma _timestamp_ no momento da requisição que será utilizada nos passos posteriores.

* Após salvar localmente os dados requisitados (`save_raw_local`), um pré tratamento é realizado nos dados. Nesse passo, adicionamos um campo novo à tabela de registros chamado `timestamp_captura`, cujo valor é a _timestamp_ gerada ao baixar os dados em _get_raw_.

* Os dados são salvos localmente na máquina virtual, é feito o upload para o _BigQuery_, no projeto `rj-smtr`, numa tabela chamada `registros`, dentro do respectivo _dataset_ (br_rj_riodejaneiro_<onibus / brt>_gps).

Tratamento dos dados após a captura:

* Após criar a tabela de registros, o tratamento posterior é feito usando _Standard SQL_ disponível ao _BigQuery_. O primeiro passo desse tratamento é retirar os registros de veículos que estejam parados nas garagens e de pontos _outliers_ que estejam fora dos limites do município do Rio de Janeiro. O resultado desse tratamento é salvo na tabela `registros_tratada`

* Usando a registros_tratada como base, fazemos uma agregação contando o número de veículos (identificados por `ordem` para SPPO ou `codigo` para o BRT, na tabela de registros) que estão operantes e cujos dados estamos captando, por linha, data e hora. Essa é a tabela `registros_agg_data_hora_linha`.

* A partir dessa agregação, calculamos a frota operante média para um dado período de tempo, usando uma média simples da contagem de veículos  por período especificado, por exemplo, nos chamados picos da manhã (5:00 às 8:00) e pico da noite (16:00 às 19:00), e cruzamos essas informações com as fornecidas pelo SIGMOB sobre a frota planejada para cada período. Temos campos que representam uma frota medida abaixo de 100% e abaixo de 80% do planejado.

Monitoramento de _uptime_ das API's:
* A _timestamp_ gerada ao baixar os dados, também é utilizada para subir uma tabela chamada `registros_logs` dentro do mesmo _dataset_ que a tabela de registros original. Essa tabela monitora, para cada requisição feita, se a mesma foi bem sucedida ou se ocorreu algum erro. Na tabela, o campo `sucesso` assume valores booleanos e `erro` é nulo para caso de sucesso na requisição.


