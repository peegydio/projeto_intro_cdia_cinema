## Integrantes do Grupo
* Arthur de Lima Alves
* Maria Rita dos Santos Silva
* Pedro Egydio Amorim Madruga
* Matheus Rodrigues Henrique da Silva 

## Tema do Projeto
Análise de Premiações no Cinema Mundial

## Conjunto de dados
O projeto utiliza dois conjuntos de dados em formato CSV, referentes às premiações do Oscar e do Globo de Ouro, com informações sobre filmes, indicações, categorias e vencedores. O primeiro arquivo, oscar.csv.csv, contém 1.006 registros, enquanto o segundo, globo_de_ouro.csv.csv, possui 1.180 registros. Ambos abrangem filmes lançados entre 2005 e 2025, com premiações realizadas entre 2006 e 2026. Esses dados permitem analisar o desempenho dos filmes nas duas principais premiações cinematográficas ao longo dos anos.

Os dois conjuntos de dados possuem sete colunas em comum: year_film, que representa o ano de lançamento do filme; year_award, que indica o ano em que ocorreu a premiação; ceremony, que identifica a edição da cerimônia; category, que apresenta a categoria da indicação; nominee, que identifica o indicado; film, que informa o título do filme quando disponível; e win, que indica, por meio de valores booleanos (True ou False), se o indicado venceu ou não a premiação. Essas informações possibilitam investigar diferentes aspectos, como a quantidade de indicações e vitórias por filme, as categorias com maior concorrência e a evolução dos resultados ao longo do tempo.

A utilização conjunta dessas bases permite comparar os resultados do Oscar e do Globo de Ouro, identificando possíveis relações entre as premiações e verificando se filmes reconhecidos em uma delas também apresentam destaque na outra. Além disso, os dados possibilitam explorar quais características estão associadas a um maior número de indicações e vitórias, contribuindo para uma compreensão mais ampla do reconhecimento cinematográfico.

## Coleta e organização dos dados
A coleta de dados foi realizada a partir de fontes públicas, incluindo bases disponibilizadas no Kaggle, GitHub e sites especializados em premiações cinematográficas, como CBS News, NPR, NBC e ABC News. Foram reunidas informações sobre indicados e vencedores do Oscar, Globo de Ouro e BAFTA, além de dados financeiros dos filmes, como orçamento e bilheteria nacional e internacional, e informações relacionadas ao teste de Bechdel.
A coleta de dados reuniu indicados e vencedores do Globo de Ouro e do Oscar para os filmes lançados entre 2005 e 2025, que correspondem às cerimônias realizadas de 2006 a 2026. Para o Globo de Ouro, partiu-se de uma base pública em CSV que cobria as cerimônias de 2007 a 2020, complementada com as edições de 2006 e de 2021 a 2026, obtidas em listas de indicados e vencedores publicadas por veículos de imprensa e sites especializados (como CBS News, NPR, NBC e ABC News). A base foi filtrada em 11 categorias: Melhor Filme (Drama e Comédia ou Musical), Direção, Roteiro, Ator e Atriz (Drama e Comédia ou Musical), Ator e Atriz Coadjuvantes e Filme de Animação. Para o Oscar, utilizou-se uma planilha de indicados e vencedores de 2006 a 2025, que foi limpa e reorganizada na mesma estrutura de colunas da base do Globo de Ouro (ano do filme, ano da cerimônia, número da cerimônia, categoria, indicado, filme e resultado). Nessa etapa, foram corrigidas linhas truncadas, padronizados os títulos e acrescentada a cerimônia de 2006, referente aos filmes de 2005, para que os dois períodos coincidissem. O Oscar foi mantido em 9 categorias equivalentes, já que a premiação não separa Drama de Comédia ou Musical e divide Roteiro em Original e Adaptado.

Após a compilação, foram feitas verificações de consistência: confirmou-se que cada categoria de cada ano tem exatamente um vencedor, que o número de indicados por categoria é compatível com as regras de cada edição e que os vencedores mais recentes batem com a cobertura da imprensa.

## Descrição das colunas
Os arquivos oscar.csv.csv e globo_de_ouro.csv.csv possuem a mesma estrutura, contendo sete colunas que apresentam informações sobre os filmes, as indicações e os resultados das premiações.

Os dados contemplam diferentes períodos, abrangendo filmes lançados entre 2005 e 2025 nas premiações e registros financeiros de filmes entre 1970 e 2013. Após a coleta, as bases passaram por processos de limpeza, padronização e reorganização, sendo reunidas em uma pasta no Google Drive com 3 arquivos Excel, dividido em abas para cada fonte e finalidade. Também foram realizadas traduções das categorias para o português e padronizações de títulos e informações.
A seguir, estão descritas cada uma das colunas, com exemplos retirados dos próprios arquivos CSV.
Nome da coluna	- Descrição.	Exemplo:
year_film -	Representa o ano de lançamento do filme indicado à premiação.	Ex: 2005
year_award -	Indica o ano em que a cerimônia de premiação foi realizada.	Ex: 2006
ceremony -	Identifica o número da edição da cerimônia correspondente à premiação.	Ex: 78 (Oscar) ou 63 (Globo de Ouro)
category -	Apresenta a categoria na qual o filme, artista ou profissional recebeu uma indicação.	Ex: Best Picture
nominee -	Identifica o indicado na categoria, podendo representar um filme, ator, diretor ou outro profissional.	Ex: Brokeback Mountain
film -	Informa o título do filme associado à indicação, quando essa informação está disponível.	Ex: Brokeback Mountain
win	- Indica se o indicado venceu a categoria. O valor True representa vitória e False representa ausência de vitória. Ex:True

Por fim, foram feitas verificações de consistência para identificar possíveis erros, corrigir registros incompletos e garantir a maior uniformidade possível entre as bases, facilitando as análises e comparações desenvolvidas no projeto.

## Amostra e descrição dos dados
https://drive.google.com/drive/folders/1StqmRCjLmnzs0bOXuOAb4qui1D84vTfK?usp=sharing
