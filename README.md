# Análise de Prazos no Processo de Recuperação Judicial

### Uma abordagem de jurimetria para compreender a duração das etapas e os desfechos processuais

## 1. Apresentação

Quanto tempo leva uma recuperação judicial? Quanto tempo decorre entre o deferimento do processamento, a apresentação do plano, a assembleia de credores, a concessão e o encerramento da recuperação? Com que frequência os processos analisados terminam em convolação em falência?

Este projeto aplica técnicas de **análise exploratória de dados e jurimetria** para investigar essas questões a partir de registros processuais do Tribunal de Justiça do Estado de São Paulo (TJSP).

A proposta é transformar movimentações judiciais em informações quantitativas que permitam compreender melhor a duração das etapas, identificar padrões de tramitação e distinguir trajetórias processuais com características jurídicas diferentes.

O trabalho tem natureza **exploratória e descritiva, não preditiva**. Seu propósito é oferecer uma leitura estruturada dos dados, com potencial de apoiar estudos jurídicos, análises gerenciais e futuras investigações sobre a efetividade temporal da recuperação judicial.

## 2. Objetivos da análise

O estudo foi desenvolvido em torno de duas questões principais:

- **Duração das etapas processuais:** verificar se os intervalos observados entre marcos processuais selecionados superam referências temporais previstas na Lei nº 11.101/2005.
- **Desfechos da recuperação judicial:** examinar a participação da convolação em falência entre os processos com desfecho identificável nos registros analisados.

Para operacionalizar a investigação, foram formuladas duas hipóteses:

- **H1:** uma parcela expressiva dos processos apresenta intervalos entre marcos temporais superiores aos respectivos prazos legais de referência.
- **H2:** a convolação da recuperação judicial em falência representa parcela expressiva dos desfechos identificáveis.

Adotou-se o percentual de **75%** como referência quantitativa para avaliar a expressão "parcela expressiva".

## 3. Base de dados e abrangência

A análise utiliza o arquivo `v3_eda_marcos_M0_M7_ME_MD_validas.parquet`, disponibilizado neste repositório.

A base resulta da coleta e do processamento de movimentações de **909 processos de recuperação judicial** do TJSP, com distribuição a partir de 09/06/2005, data de início da vigência da Lei nº 11.101/2005.

A coleta de 910 processos foi realizada entre 13/10/2026 e 03/11/2026. Um dos processos obtidos não apresentava movimentações processuais e foi excluído da análise, resultando em 909 processos com dados disponíveis para o estudo.

**Fontes e materiais:**

- Base utilizada neste MVP: [v3_eda_marcos_M0_M7_ME_MD_validas.parquet](https://github.com/JoaoFrossardPestana/MVP_Analise_de_Dados_e_Boas_Praticas_PUCRIO-/blob/main/v3_eda_marcos_M0_M7_ME_MD_validas.parquet)
- Dados brutos da coleta: [Hugging Face — FrossardPestana/bundle_bronze](https://huggingface.co/datasets/FrossardPestana/bundle_bronze)
- Projeto anterior de engenharia de dados: [MVP — Engenharia de Dados — PUC-Rio](https://github.com/JoaoFrossardPestana/MVP-Engenharia_de_Dados_PUCRIO)

## 4. Marcos processuais examinados

A análise identifica datas associadas a eventos relevantes da trajetória processual:

| Marco  | Evento processual                                    |
| :----: | ---------------------------------------------------- |
| **M0** | Distribuição do processo                             |
| **M1** | Deferimento do processamento da recuperação judicial |
| **M2** | Apresentação do plano de recuperação judicial        |
| **M3** | Realização da assembleia geral de credores           |
| **M4** | Concessão da recuperação judicial                    |
| **M5** | Encerramento da recuperação judicial                 |
| **M6** | Convolação da recuperação judicial em falência       |
| **M7** | Baixa ou arquivamento definitivo do processo         |
| **ME** | Decisão judicial de extinção do processo             |

Os marcos foram identificados nos textos das movimentações processuais por meio de expressões regulares (REGEX).

A partir das datas identificadas, foram calculados os intervalos entre etapas e o tempo decorrido desde a distribuição, permitindo examinar a evolução temporal dos processos.

## 5. Principais resultados

Após o diagnóstico e o saneamento cronológico, a base analítica passou a conter **906 processos**, com retenção de 99,67% dos registros originais.

### 5.1 Afinal, quanto tempo leva uma recuperação judicial?

A resposta depende do caminho percorrido pelo processo. Os dados analisados mostram que a recuperação judicial pode alcançar a concessão do plano em aproximadamente **1,4 ano**, mas, quando se considera a trajetória até o encerramento regular, o horizonte temporal estimado chega a aproximadamente **6,65 anos**.

A Figura 3 do notebook sintetiza cinco trajetórias processuais, utilizando a soma das medianas globais dos intervalos entre os respectivos marcos:

| Trajetória processual                                                                  | Duração estimada | Equivalência aproximada |
| -------------------------------------------------------------------------------------- | ---------------: | ----------------------: |
| Extinção antes do processamento (`M0 → ME`)                                            |         108 dias |               3,6 meses |
| Distribuição até a concessão da recuperação (`M0 → M1 → M2 → M3 → M4`)                 |         510 dias |                 1,4 ano |
| Convolação em falência antes da concessão (`M0 → M1 → M2 → M3 → M6`)                   |       2.002 dias |                5,5 anos |
| Convolação em falência após a concessão (`M0 → M1 → M2 → M3 → M4 → M6`)                |       2.386 dias |                6,5 anos |
| Distribuição até o encerramento regular da recuperação (`M0 → M1 → M2 → M3 → M4 → M5`) |       2.428 dias |               6,65 anos |

**O principal achado é que a concessão da recuperação judicial não representa o fim do percurso: representa, em muitos casos, apenas a transição para sua etapa mais longa.**

Na trajetória que culmina no encerramento regular, aproximadamente **79% do tempo estimado — 1.918 dias, ou 5,25 anos — transcorrem entre a concessão da recuperação judicial e seu encerramento**. É justamente nessa fase que se concentra a maior parcela da duração do procedimento, associada ao cumprimento do plano e à fiscalização judicial.

A comparação também revela que a trajetória de convolação em falência após a concessão apresenta duração estimada muito próxima à do encerramento regular: 2.386 dias, contra 2.428 dias. Em outras palavras, na amostra examinada, o tempo transcorrido até o desfecho falimentar posterior à concessão pode ser tão extenso quanto o necessário para o encerramento regular da recuperação.

**Resposta gerencial:** para uma empresa que efetivamente percorre as etapas até a concessão e o encerramento regular da recuperação judicial, a referência sintética encontrada neste estudo é de aproximadamente **seis anos e oito meses**, dos quais mais de cinco anos se concentram no período posterior à concessão.

Essa estimativa não deve ser confundida com um prazo legal, uma previsão individual ou a mediana empírica da duração total dos processos. Trata-se de uma composição das medianas observadas em cada etapa, utilizada para representar, em ordem de grandeza, trajetórias processuais típicas identificadas na base.

A interpretação deve considerar, ainda, que a análise se restringe aos processos do TJSP incluídos na base e aos marcos reconhecidos pela extração automatizada por REGEX. A ausência de um marco pode decorrer tanto da não ocorrência do evento quanto de limitações de captura.

Do ponto de vista jurídico e gerencial, o resultado chama a atenção para uma questão relevante: **o tempo necessário para chegar à concessão do plano é apenas parte da história. A etapa posterior à concessão, na qual se desenvolvem o cumprimento das obrigações e a fiscalização judicial, pode representar a maior parcela da duração de uma recuperação judicial.**

### 5.2 Duração das etapas e referências legais

Os intervalos foram calculados individualmente para cada processo, considerando apenas pares de marcos válidos e cronologicamente consistentes. A mediana foi utilizada como medida central, acompanhada dos quartis, em razão da assimetria das distribuições e da presença de valores extremos.

Os resultados mais relevantes foram:

| Intervalo analisado                   | Processos válidos |    Mediana |     Acima da referência |
| ------------------------------------- | ----------------: | ---------: | ----------------------: |
| Apresentação do plano (M2 − M1)       |               242 |   116 dias |  78,9% acima de 60 dias |
| Assembleia de credores (M3 − M1)      |               139 |   357 dias | 89,9% acima de 180 dias |
| Concessão da recuperação (M4 − M1)    |               337 |   471 dias | 91,7% acima de 180 dias |
| Encerramento da recuperação (M5 − M4) |               174 | 1.918 dias | 96,0% acima de 730 dias |

Os resultados indicam intervalos expressivos entre os marcos examinados. Na apresentação do plano, por exemplo, a mediana foi de 116 dias, e 78,9% dos intervalos válidos superaram a referência de 60 dias.

Na etapa posterior à concessão, a mediana entre M4 e M5 foi de 1.918 dias, aproximadamente 5,25 anos. Em 96,0% dos casos com ambos os marcos identificados, o intervalo superou a referência de dois anos.

**Leitura jurídico-gerencial:** os resultados sugerem que a duração das etapas posteriores ao processamento da recuperação merece atenção especial. A análise permite dimensionar o tempo transcorrido entre eventos processuais relevantes e oferece subsídios para investigações sobre a duração dos procedimentos e seus possíveis fatores explicativos.

É importante observar que os intervalos calculados são aproximações temporais construídas a partir dos registros processuais. Não equivalem necessariamente à duração jurídica efetiva do _stay period_ ou de cada período legal de fiscalização. As referências normativas são utilizadas como parâmetros de comparação, e não como prova individual de descumprimento da legislação.

### 5.3 Desfechos processuais e convolação em falência

Entre os 906 processos da base saneada, foram identificados 304 processos com desfecho jurídico captado pelos marcos considerados.

A distribuição foi a seguinte:

| Desfecho identificado                     | Processos | Participação |
| ----------------------------------------- | --------: | -----------: |
| Encerramento da recuperação judicial (M5) |       175 |        57,6% |
| Extinção do processo (ME)                 |        92 |        30,3% |
| Convolação em falência (M6)               |        37 |        12,2% |
| **Total**                                 |   **304** |   **100,0%** |

A convolação em falência representou 12,2% dos desfechos identificáveis, percentual bastante inferior ao patamar de 75% definido para a hipótese H2.

Mesmo quando considerados apenas os desfechos de mérito posteriores à admissibilidade, comparando encerramento da recuperação e convolação em falência, esta última correspondeu a 17,5% dos casos.

**Leitura jurídico-gerencial:** na amostra examinada, o encerramento da recuperação judicial foi o resultado mais frequente entre os desfechos identificáveis. A convolação em falência, embora juridicamente relevante, não predominou nesse conjunto de processos.

A interpretação deve considerar que 602 processos (66,4% da base saneada) não apresentavam desfecho jurídico captado. Esse grupo pode reunir processos ainda em tramitação, registros sem evento terminal reconhecido ou limitações da extração automatizada.

### 5.4 A importância de distinguir as trajetórias processuais

Um dos principais cuidados metodológicos do projeto foi evitar que eventos administrativos semelhantes fossem tratados como se representassem trajetórias jurídicas equivalentes.

A baixa ou o arquivamento definitivo (M7), por exemplo, pode ocorrer após uma extinção inicial, depois do encerramento da recuperação judicial ou em uma trajetória que envolva convolação em falência.

A análise estratificou esses grupos, identificando diferenças relevantes entre suas durações. A mediana do intervalo entre a distribuição e a baixa/arquivamento foi de:

- **290 dias** nos processos classificados como `M7 | ME - arquivamento após a extinção do processo`;
- **3.318,5 dias** nos processos classificados como `M7 | M5 - arquivamento após o encerramento da recuperação`;
- **4.636 dias** nos processos classificados como `M7 | (M6 ^ ~M4) - arquivamento após a convolação em falência nos casos que a recuperação não foi concedida`.

Essa distinção evita que uma estatística agregada esconda trajetórias processuais muito diferentes e reforça a importância de interpretar os indicadores à luz do contexto jurídico de cada evento.

## 6. Metodologia e boas práticas de análise

O notebook documenta as etapas de diagnóstico, transformação e análise, com preservação da base original e registro das decisões metodológicas.

Entre os procedimentos adotados, destacam-se:

- **Diagnóstico da qualidade:** verificação de dimensões, tipos de dados, ausências, duplicidades, datas extremas e inconsistências cronológicas.
- **Preservação da origem:** manutenção de `df_raw` como referência original, sem alterações.
- **Saneamento cronológico:** exclusão de três registros com inversão entre distribuição e deferimento do processamento e anulação pontual de marcos inconsistentes nos demais casos.
- **Estratificação de desfechos:** separação de trajetórias processuais distintas envolvendo M6 e M7.
- **Cálculo pareado de intervalos:** apuração das durações dentro de cada processo, evitando subtrair estatísticas calculadas sobre grupos diferentes.
- **Estatística descritiva:** utilização de mediana, quartis e intervalo interquartil (IIQ), além da análise de valores extremos.
- **Visualização:** elaboração de gráficos comparativos para apoiar a interpretação dos intervalos e dos desfechos.

O tratamento dos dados resultou em uma base saneada com 906 processos e nenhuma inconsistência cronológica remanescente segundo os critérios definidos no notebook.

## 7. Conclusões

Os resultados permitem destacar três conclusões principais:

1. **Os intervalos entre marcos processuais são expressivos.** Nas comparações realizadas, parcela superior a 75% dos processos superou algumas das referências temporais legais examinadas, especialmente na apresentação do plano, na comparação com o _stay period_ inicial e no intervalo entre concessão e encerramento.

2. **A convolação em falência não foi o desfecho predominante.** Entre os processos com desfecho identificável, representou 12,2%, percentual distante do patamar definido na hipótese H2.

3. **A duração depende da trajetória processual.** A estratificação dos eventos demonstrou que a agregação indiscriminada pode ocultar diferenças importantes entre processos encerrados, extintos ou convolados em falência.

Em conjunto, os achados mostram como a análise estruturada de movimentações judiciais pode contribuir para uma compreensão mais objetiva da duração dos processos de recuperação judicial.

## 8. Limitações e possibilidades de evolução

Os resultados devem ser interpretados considerando as seguintes limitações:

- **Extração por REGEX:** a identificação dos marcos depende de padrões textuais e está sujeita a omissões e classificações incorretas, especialmente em eventos sem redação padronizada ou que exigem interpretação contextual.
- **Ausência de marcos:** uma data não identificada pode representar a não ocorrência do evento, a continuidade da tramitação ou uma falha de captura.
- **Processos sem desfecho captado:** 66,4% dos processos não apresentavam desfecho jurídico identificável na base analisada, o que recomenda cautela na interpretação das frequências.
- **Abrangência territorial:** os dados são provenientes exclusivamente do TJSP e não permitem generalização automática para outros tribunais.
- **Mudanças legislativas:** o período estudado atravessa a vigência da Lei nº 11.101/2005 e a reforma promovida pela Lei nº 14.112/2020. Uma análise mais aprofundada deve considerar os diferentes regimes normativos.

Como evolução do trabalho, destacam-se a auditoria qualitativa de amostras dos processos, a separação entre processos efetivamente ativos e casos sem captura de desfecho, a análise por coortes de distribuição e a aplicação futura de técnicas de análise de sobrevivência.

## 9. Como executar o projeto

O projeto foi desenvolvido no **Google Colab**, utilizando Python e bibliotecas de análise de dados.

### Execução recomendada

A execução deve partir do notebook disponibilizado neste repositório GitHub:

1. Acesse o repositório do projeto:  
   https://github.com/JoaoFrossardPestana/MVP_Analise_de_Dados_e_Boas_Praticas_PUCRIO-

2. Localize o arquivo `EDA_MVP_Analise_de_dados_e_boas_praticas.ipynb`.

3. Abra o notebook do arquivo acima e escolha a opção **Open in Colab**. Se necessário, faça o download do arquivo e utilize a opção **Arquivo → Fazer upload de notebook** no Colab.

4. No ambiente do Colab, execute as células em sequência, preferencialmente utilizando **Ambiente de execução → Executar tudo**.

### Carregamento dos dados

O notebook carrega automaticamente o arquivo Parquet diretamente da URL pública do GitHub, por meio de `pandas.read_parquet()`.

Assim, **não é necessário montar o Google Drive nem alterar caminhos locais para carregar a base original**. O endereço do Google Colab disponibilizado no cabeçalho do notebook constitui uma alternativa de acesso, mas a versão mantida no GitHub é a referência do projeto.

O notebook verifica e apresenta as versões das principais bibliotecas utilizadas, entre elas:

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- PyArrow
- scikit-learn

As tabelas e bases intermediárias geradas durante a execução são salvas no ambiente de execução do Colab.

**Observação:** a execução requer conexão à internet para acessar o arquivo Parquet hospedado no GitHub.

## 10. Tecnologias utilizadas

- **Python:** linguagem utilizada no processamento e na análise.
- **Pandas:** manipulação, saneamento e análise das bases tabulares.
- **NumPy:** operações numéricas e estatísticas.
- **Matplotlib e Seaborn:** elaboração das visualizações.
- **PyArrow:** suporte à leitura e gravação de arquivos Parquet.
- **Google Colab:** ambiente de desenvolvimento e execução do notebook.
- **GitHub:** versionamento e disponibilização pública do notebook e da base utilizada.

## 11. Referências jurídicas e fontes de dados

- **BRASIL.** Lei nº 11.101, de 9 de fevereiro de 2005. Regula a recuperação judicial, a extrajudicial e a falência do empresário e da sociedade empresária.
- **BRASIL.** Lei nº 14.112, de 24 de dezembro de 2020. Altera a Lei nº 11.101/2005.
- **Conselho Nacional de Justiça (CNJ).** API Pública DataJud: https://www.cnj.jus.br/sistemas/datajud/
- **Tribunal de Justiça do Estado de São Paulo (TJSP).** Dados processuais e movimentações judiciais: https://www.tjsp.jus.br/
- **Associação Brasileira de Jurimetria (ABJ).** Projetos e ferramentas de jurimetria: https://abj.org.br/
- **CourtsBR.** Repositórios públicos relacionados à coleta e ao tratamento de dados judiciais: https://github.com/courtsbr

---

**Natureza do trabalho:** MVP acadêmico de análise exploratória de dados e jurimetria, desenvolvido no âmbito da pós-graduação em Ciência de Dados e Analytics da PUC-Rio.

**Responsável:** João Luiz Frossard Pestana da Silva  
**Versão:** 1.0 — 16/12/2026

_Este estudo possui finalidade acadêmica e exploratória. Seus resultados não constituem parecer jurídico, auditoria de processos individuais ou avaliação conclusiva do cumprimento de prazos legais._
