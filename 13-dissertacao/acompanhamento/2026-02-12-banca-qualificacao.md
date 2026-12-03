# Comentários João LIma

Síntese:
- Técnicas de avaliação de sistema rag
- tecnologia avançando rápido
- parlamento é a casa da fala
- protocolo avaliativo: diminuir métricas
- avaliação de geração de 5 dimensões
- geração
- hipótese
- teste viabilidade

FALTA DETALHAMENTO NO TESTE DE VIABILIDADE. EXEMPLO DO CIRO NOGUEIRA

Mérito:
- relevante e atual
- verificabilidade no 
- revisão da literatura
- erros possíveis
- hipóteses
- rag resolve um problema

INCLUIR UMA NOTA QUE RAG NÃO VEIO SUBSTITUIR A PESQUISA TRADICIONAL

- avaliação do rag se torna importante

Metodologia:
- adequada ao problema

DETALHES DE REDAÇÃO: OBJETIVO GERAL: ORGANIZAR É TAREFA X PROTOCOLO
SUGESTÃO: SISTEMATIZAR UM PROTOCOLO PARA OU PROPOR 
	ORGANIZAR É O MEIO

PÁG. 11: GERAÇÃO É CONDICIONADA AOS DOCUMENTOS RECUPERADOS --> A GERAÇÃO É INFORMADA OU FUNDAMENTADA

Pergunta de pesquisa: o objeto é o protocolo, o sistema é um caso

NÃO HÁ COMO O PROTOCOLO É AVALIADO. CRITÉRIOS DE AVALIAÇÃO DO PROTOCOLO

Problemas:

- Granularidade da pergunta x pergunta pontual e da indexação vetorial
- Fatiamento cego com sobreposição. um vetor do discurso inteiro. não segmentar pela quantidade de palavras.
- Chunks: aparte.
- boa partes dos discursos cabem na janela do contexto

INCLUIR VETOR SÓ DO RESUMO. TER VÁRIOS VETORES DO MESMO CONTEÚDO É BOM.

- pergunta difícil ficam fora do alcance do RAG: quantas vezes o tema X 

CITAR EXCLUSÃO DE PERGUNTAS DIFÍCEIS.

Pergunta:

1. qual a contribuição central esperado? com que critérios o protocolo vai ser avaliado?
2. como você imagina que o sistema avaliará perguntas amplas, atuais e todos os casos?
3. MISTURA DE AUTORES SERÁ TRATADA COMO FALHA DO SISTEMA?
4. Juiz independente é diferente?
5. Avaliação humana? Quantas respostas serão avaliadas por humanos? Conhecia com nuggets?

Teste de viabilidade: risco de mistura de autores. erro grave.
AUTORIA NÃO CONSTA NA RUBRICA. INCLUIR A AUTORIA COMO DIMENSÃO PRÓPRIA.

Avaliação das respostas e das hipóteses:

Avaliação por nuggets, abordagem em que a informação em que uma boa resposta deve conter em fatos atômicos (fatorando a resposta esperada)

AVALIAR ARTIGO QUE TRATA DE AVALIAÇÃO

SIMPLIFICAÇÃO DO DESENHO NÃO ATRAPALHA O RESULTADO
AGRUPAR AS CATEGORIAS

USAR APENAS AS MÉTRICAS: HIT, RECALL e MRR. SE ADOTAR OS NUGGETS AS MÉTRICAS SERÃO REDUZIDAS.

DEIXAR A ANÁLISE EXPLORATÓRIA 

ARTIGO QUE FALA DE AVALIAÇÃO POR NUGGETS

MAIS DADOS DO EXPERIMENTO DE VIABILIDADE


UM DISPATCH PARA IDENTIFICA A NATUREZA DA PERGUNTA

Referências sugeridas:

PRADEEP, R. et al. The Great Nugget Recall: Automating Fact Extraction and RAG Evaluation with Large Language Models. In: SIGIR 2025. ACM, 2025. arXiv:2504.15068.
 
PRADEEP, R. et al. Initial Nugget Evaluation Results for the TREC 2024 RAG Track with the AutoNuggetizer Framework. arXiv:2411.09607, 2024.
 
THAKUR, N. et al. Support Evaluation for the TREC 2024 RAG Track: Comparing Human versus LLM Judges. In: SIGIR 2025. ACM, 2025. arXiv:2504.15205.
 
# Comentários Roberta

Conselho: dissertação boa é dissertação defendida

Trabalho atual e relevante. Avaliar qualidade de sistema.

Mundo científico e metodológico

Fortalecer a contribuição científica e metodológica do trabalho

Todas as técnicas tem limitações

Protocolo: coleta de dados até a geração
	- métrica de proporção de erro?
	- com que frequência uma recuperação adequada leva a uma geração inadequada?
	- quais tipos de erros o juiz automatizado identifica?
	- quais categorias de perguntas há mais divergência 

Referencial teórico:

- O que cada um contribuir para a escolha metodológica?
- qual é o gap científico para as escolhas metodológicas?
- justificar cada técnica escolhida

- fortalecer a avaliação empírica

REESCREVER AS TRÊS HIPÓTESES

- H1: INVESTIGAR A RELAÇÃO ENTRE A RECUPERAÇÃO E GERAÇÃO
- H2: DIVIDIR EM DUAS PARTES:
	EFEITO DA COMPLEXIDADE DA PERGUNTA
	RECONHECER A AUSÊNCIA DA INFORMAÇÃO POR AUSÊNCIA DOCUMENTAL
- H3: EM 2 STEPS
	MEDIR A CONCORDÂNCIA DA AVALIAÇÃO DOS HUMANOS
	COMPARAR A AVALIAÇÃO AUTOMATIZADA COM A HUMANA
	CORRELAÇÃO NÃO É CONDORDÂNCIA

OBJETIVO:

QUAIS SITUAÇÃO A AVALIAÇÃO É CONFIÁVEL E EM QUAL SITUAÇÃO PRECISA SER 

EXPLORAR MAIS A CARACTERÍSTICAS DA BASE.

TRANSPARÊNCIA E REPRODUTIBILIDADE DA PESQUISA. 

PERGUNTAS DE CALIBRAÇÃO X PERGUNTAS DE TESTES

QUANTIFICAR OS ERROS EFETIVAMENTO

O avaliador penaliza os erros

Generalização?

Prezado Fabrício e Prof. Marcelo, boa noite!

Gostaria de agradecer novamente pelo convite para participar da banca de qualificação de hoje e parabenizá-los pelo trabalho desenvolvido.

Conforme conversamos durante a banca, considero o tema bastante atual e relevante, com potencial de contribuição científica e aplicada, especialmente por concentrar a investigação nas técnicas de avaliação de sistemas RAG e na confiabilidade dos resultados produzidos.

Procurei consolidar abaixo as principais sugestões para que possam avaliá-las com mais tranquilidade na continuidade do trabalho.

1. Contribuição científica e metodológica

Sugiro fortalecer a explicitação da contribuição científica da dissertação, buscando demonstrar empiricamente em quais situações as diferentes técnicas de avaliação são complementares, quais são suas limitações e quais tipos de erro conseguem ou não identificar.

Também seria interessante distinguir os elementos do protocolo de avaliação específicos do contexto parlamentar daqueles que poderiam ser utilizados na avaliação de sistemas RAG aplicados a outros acervos institucionais.

2. Referencial teórico e reformulação das hipóteses

Sugiro estabelecer uma conexão mais explícita entre o referencial teórico e as escolhas metodológicas, evidenciando como a literatura fundamenta a seleção das técnicas e a construção do protocolo de avaliação.

Em relação às hipóteses, considero que estão alinhadas ao problema de pesquisa, mas acredito que algumas reformulações possam favorecer sua avaliação empírica. Nesse sentido, apresento as seguintes sugestões de redação:

H1: A recuperação de evidências pertinentes está associada a uma maior proporção de respostas verificáveis, embora não garanta sua verificabilidade.

Essa formulação permitiria investigar sistematicamente a relação entre a qualidade da recuperação e a verificabilidade das respostas, dimensionando a frequência das diferentes situações de sucesso e falha.

Para a segunda hipótese, sugiro distinguir a complexidade das perguntas da capacidade do sistema de reconhecer a insuficiência de evidências documentais, eventualmente desdobrando-a em duas hipóteses:

H2a: Entre as perguntas respondíveis, o desempenho do sistema tende a ser inferior naquelas que exigem integração de múltiplas evidências ou raciocínio em etapas, comparativamente às perguntas factuais simples.

H2b: O sistema apresenta limitações na capacidade de reconhecer situações em que não existem evidências documentais suficientes para responder às perguntas.

Essa distinção é importante porque reconhecer a insuficiência de informações pode representar justamente o comportamento correto do sistema.

H3: A concordância entre a avaliação automatizada, baseada em LLM-as-a-judge, e a avaliação humana varia conforme a dimensão de qualidade avaliada e o tipo de pergunta.

Para essa hipótese, além do kappa ponderado já previsto, sugiro investigar eventuais tendências sistemáticas de superestimação ou subestimação da qualidade das respostas pelo avaliador automatizado, bem como sua capacidade de identificar diferentes tipos de erro.

Naturalmente, a eventual reformulação das hipóteses deverá ser acompanhada da revisão dos respectivos critérios de avaliação empírica.

3. Arquitetura RAG e base de dados

Sugiro explorar as implicações das características do acervo documental sobre o desempenho do sistema, particularmente a disponibilidade de textos integrais ou apenas resumos, a completude dos metadados e a presença de documentos duplicados.

Seria bom distinguir as falhas decorrentes de limitações da própria base documental daquelas relacionadas aos mecanismos de recuperação e geração.

Também reforço a importância de avaliar, dentro das possibilidades do trabalho, as diferentes configurações de segmentação dos documentos e de documentar os parâmetros, prompts e versões dos componentes utilizados, favorecendo a reprodutibilidade dos experimentos.

4. Metodologia e desenho experimental

Destaco as seguintes recomendações:

4.1 Considerar uma estratégia de pooling para complementar o conjunto de referência, submetendo à validação humana independente os trechos recuperados pelas diferentes estratégias que não estejam contemplados na referência inicial. (Se tiver tempo).

4.2 Separar as perguntas utilizadas no desenvolvimento e na calibração do sistema daquelas destinadas à avaliação final.

4.3 Manter os demais componentes constantes na comparação entre BM25, recuperação vetorial e recuperação híbrida.

4.4 Avaliar, como exercício complementar, o desempenho do modelo sem recuperação documental, com recuperação documental e com o fornecimento direto das evidências validadas, buscando distinguir as limitações da recuperação das limitações da geração

4.5 Complementar a pontuação global da rubrica com a identificação de falhas críticas, especialmente os erros de atribuição de autoria.

4.6 Mensurar a concordância entre os avaliadores humanos antes da conciliação das avaliações e, posteriormente, comparar a avaliação humana consolidada com a avaliação automatizada.

4.7Considerar, se possível, um modelo avaliador de família diferente daquele utilizado na geração das respostas.

4.8 Explorar a natureza pareada das comparações entre as estratégias, inclusive na construção dos intervalos de confiança por bootstrap, preservando os resultados das diferentes estratégias para cada pergunta durante a reamostragem.

4.9 Justificar o dimensionamento da bateria de perguntas e reconhecer as limitações de representatividade decorrentes de sua composição intencional.

5. Resultados preliminares

Importante  explorar a coexistência de uma pontuação média de aproximadamente 9,1 com a identificação de risco de mistura de autores em 28 das 32 perguntas do piloto.

Sugiro quantificar os erros de autoria efetivamente confirmados, distinguindo-os das situações em que a recuperação de discursos de diferentes parlamentares é adequada à pergunta.

A partir dessa análise, dá para investigar em que medida o avaliador automatizado consegue identificar esses erros e penalizá-los adequadamente. Essa investigação poderá contribuir para demonstrar empiricamente as limitações de avaliações baseadas exclusivamente em pontuações agregadas.

Por fim, como falei antes, a contribuição científica da dissertação não depende necessariamente da obtenção de um sistema com desempenho elevado. Identificar as limitações dos sistemas RAG e, principalmente, das próprias técnicas utilizadas para avaliá-los pode constituir um resultado igualmente relevante (ou até mais interessante).

As sugestões apresentadas buscam fortalecer o rigor metodológico e a capacidade de interpretação dos resultados, e não necessariamente ampliar o escopo da dissertação. Naturalmente, poderão ser avaliadas e priorizadas considerando a viabilidade e o prazo disponível para a conclusão do trabalho.

Parabéns novamente pelo trabalho desenvolvido até aqui!

Um abraço,

Profa. Roberta