# Arthur Gon

**Cientista de Dados | Machine Learning, IA Generativa, Analytics e Engenharia de Dados**

Na InstaCarro, cuido, de ponta a ponta, de mais de 7 produtos de dados e IA. Alguns já existiam e eu evoluí, outros criei do zero.

No dia a dia, faço engenharia de dados, análise, modelagem, deploy, testes A/B e monitoramento. Colocar no ar é o começo do ciclo: comparo com a versão atual, analiso onde a nova ganhou e onde perdeu e uso isso para decidir o próximo teste.

Fiz Estatística na UFSCar, onde aprendi modelagem, inferência, machine learning, experimentação, programação e engenharia de dados.

## O que eu faço

Trabalho com Python, SQL e R.

| Área | O que faço | Ferramentas |
|---|---|---|
| **Ciência de dados** | Estatística aplicada, da amostragem ao machine learning: modelos para prever, explicar e segmentar, testes A/B e outros experimentos, inferência causal e estimativas com margem de erro | scikit-learn, XGBoost, LightGBM, PyTorch |
| **Análise de dados e BI** | Definição de indicadores, análise de funil, investigação de quedas e altas, e dashboards para decisões de produto | Power BI, Tableau, Looker, Metabase, Excel |
| **IA generativa e automação** | Agentes que consultam bancos de dados e usam ferramentas, aplicações com LLMs e RAG, avaliação de qualidade e custo e automação de processos | LangChain, LangGraph, n8n |
| **Engenharia de dados** | Pipelines de ETL, orquestração, processamento distribuído, modelagem e qualidade de dados | Databricks, PySpark, Airflow, Redshift, PostgreSQL |
| **MLOps e nuvem** | Deploy de modelos por API, CI/CD, retreino automático e monitoramento diário | MLflow, FastAPI, Docker, Kubernetes, AWS, Google Cloud, Azure |

## Projetos

Clique em uma imagem para abrir o projeto no navegador, sem instalar nada. Todos em uma página só: **[arthurgoon.github.io](https://arthurgoon.github.io/)**

<table>
<tr>
<td colspan="6" width="100%" valign="top">
<a href="https://arthurgoon.github.io/em-dia/"><img src="imagens/em-dia.jpg" alt="De cada R$ 100 em crédito rural de pessoas, quanto está atrasado? R$ 8,75, em um código de barras com as barras atrasadas em vermelho" width="100%"></a>
<h3>Em Dia: agente de IA para dados de crédito</h3>
<p>Você pergunta em português, o agente escreve o SQL e o código valida a consulta antes de rodar, sobre 14,3 milhões de linhas do Banco Central. Um modelo barato acertou 29 de 30 perguntas difíceis; sem a base pronta, 17.</p>
<p><b><a href="https://arthurgoon.github.io/em-dia/">Trocar a pergunta</a></b> | <a href="https://github.com/ArthurGoon/em-dia">Código</a></p>
</td>
</tr>
<tr>
<td colspan="3" width="50%" valign="top">
<a href="https://arthurgoon.github.io/safra-multimodal/"><img src="imagens/safra-multimodal.jpg" alt="Lavoura vista de cima com a previsão de toneladas por hectare escrita no chão" width="100%"></a>
<h3>Previsão de safra com rede neural</h3>
<p>Rede em PyTorch que junta dados da lavoura, chuva e imagem de vegetação. Errou 20% menos que o melhor LightGBM nas 16 mil áreas da base.</p>
<p><b><a href="https://arthurgoon.github.io/safra-multimodal/">Mexer na lavoura</a></b> | <a href="https://github.com/ArthurGoon/safra-multimodal">Código</a></p>
</td>
<td colspan="3" width="50%" valign="top">
<a href="https://arthurgoon.github.io/sobrevida/"><img src="imagens/sobrevida.jpg" alt="De cada 100 internados, quantos morrem? Cem pessoas diante de um hospital e 24 mortes previstas em 28 dias, aos 72 anos" width="100%"></a>
<h3>Risco em internações respiratórias</h3>
<p>Redes neurais contra modelos clássicos em mais de 194 mil internações. Trocar de modelo mudou pouco; usar dados recentes ajudou mais.</p>
<p><b><a href="https://arthurgoon.github.io/sobrevida/">Arrastar a idade</a></b> | <a href="https://github.com/ArthurGoon/sobrevida">Código</a></p>
</td>
</tr>
<tr>
<td colspan="3" width="50%" valign="top">
<a href="https://arthurgoon.github.io/ClaimCheck/"><img src="imagens/ClaimCheck.jpg" alt="O site afirma. A fonte confirma? Uma frase marcada ligada ao trecho da Wikipedia, com o carimbo Refutada" width="100%"></a>
<h3>ClaimCheck: verificação de fatos com IA</h3>
<p>Extensão de Chrome que confere as afirmações de uma página e mostra o trecho da fonte que decide. Em 160 afirmações verdadeiras ou falsas de uma base pública, acertou 128, errou 7 e deixou 25 em aberto.</p>
<p><b><a href="https://arthurgoon.github.io/ClaimCheck/">Checar uma frase</a></b> | <a href="https://github.com/ArthurGoon/ClaimCheck">Código</a></p>
</td>
<td colspan="3" width="50%" valign="top">
<a href="https://arthurgoon.github.io/Vigil/"><img src="imagens/Vigil.jpg" alt="Marque. Durma. Acorde sabendo. À noite, um facho de luz ilumina o trecho circulado em um site: 38 lugares, R$ 60" width="100%"></a>
<h3>Vigil: alertas de mudança em sites</h3>
<p>Você marca um trecho de uma página e recebe um aviso quando ele muda. Tem servidor, agendador, banco de dados, painel e testes automatizados.</p>
<p><b><a href="https://arthurgoon.github.io/Vigil/">Testar no navegador</a></b> | <a href="https://github.com/ArthurGoon/Vigil">Código</a></p>
</td>
</tr>
<tr>
<td colspan="2" width="33%">
<a href="https://arthurgoon.github.io/preco-de-celulares/"><img src="imagens/preco-de-celulares.jpg" alt="Preço de celular: ficha técnica ou marca? Cada aparelho em uma prateleira, acima ou abaixo do preço da ficha" width="100%"></a>
</td>
<td colspan="4" width="67%">
<h3>O que define o preço de um celular</h3>
<p>Com a mesma ficha técnica, Sony e Apple custam cerca de 80% acima da média das marcas.</p>
<p><b><a href="https://arthurgoon.github.io/preco-de-celulares/">Abrir o dashboard</a></b> | <a href="https://github.com/ArthurGoon/preco-de-celulares">Código</a></p>
</td>
</tr>
<tr>
<td colspan="2" width="33%">
<a href="https://arthurgoon.github.io/chance-de-gol/"><img src="imagens/chance-de-gol.jpg" alt="Qualidade ou sorte? Os chutes de Mbappé no campo: 10 gols, 4,9 esperados" width="100%"></a>
</td>
<td colspan="4" width="67%">
<h3>Chance de gol nas Copas do Mundo</h3>
<p>Quem fez mais gols do que o esperado, e quanto disso cabe na sorte. O modelo ordena os chutes quase tão bem quanto o da StatsBomb (AUC de 0,80 contra 0,81).</p>
<p><b><a href="https://arthurgoon.github.io/chance-de-gol/">Rever os chutes</a></b> | <a href="https://github.com/ArthurGoon/chance-de-gol">Código</a></p>
</td>
</tr>
<tr>
<td colspan="2" width="33%">
<a href="https://arthurgoon.github.io/carreira-nfl/"><img src="imagens/nfl.jpg" alt="Quem está perto de deixar a NFL? No campo, um X marca 75 em cada 100 corredores do grupo de maior risco, que jogam no máximo mais uma temporada" width="100%"></a>
</td>
<td colspan="4" width="67%">
<h3>Quem está perto de deixar a NFL? (TCC)</h3>
<p>O que diferencia o risco de cada jogador. Para um corredor, cinco jogos perdidos a mais vêm com 55% mais risco de deixar a liga.</p>
<p><b><a href="https://arthurgoon.github.io/carreira-nfl/">Montar uma temporada</a></b> | <a href="https://github.com/ArthurGoon/TCC_NFL">Tese e código</a></p>
</td>
</tr>
<tr>
<td colspan="2" width="33%">
<a href="https://arthurgoon.github.io/salarios-nba/"><img src="imagens/salarios-nba.jpg" alt="Ele ganha pelo que joga? Em uma quadra marcada em milhões de dólares, a bola de Haliburton cai em 4,2 e a cesta de quem joga igual está em 25,4" width="100%"></a>
</td>
<td colspan="4" width="67%">
<h3>O que explica o salário na NBA</h3>
<p>Haliburton recebia 4,2 milhões de dólares; pelo jogo dele, o modelo estima 25,4. No primeiro contrato manda a ordem do draft.</p>
<p><b><a href="https://arthurgoon.github.io/salarios-nba/">Dar um palpite</a></b> | <a href="https://github.com/ArthurGoon/salarios-nba">Código</a></p>
</td>
</tr>
</table>

## Contato

[Site](https://arthurgoon.github.io/) | [LinkedIn](https://www.linkedin.com/in/arthurgon/) | [arthurp.gon@gmail.com](mailto:arthurp.gon@gmail.com) | São Paulo, SP

<details>
<summary>English</summary>

**Data Scientist | Machine Learning, Generative AI, Analytics and Data Engineering**

At InstaCarro, I run more than 7 data and AI products end to end. Some already existed and I improved them; others I created from scratch.

Day to day, I handle data engineering, analysis, modeling, deployment, A/B testing and monitoring. Going live is the start of the cycle: I compare it with the current version, analyze where the new one won and lost, and use that to decide the next test.

I studied Statistics at UFSCar, where I learned modeling, inference, machine learning, experimentation, programming and data engineering.

I work with Python, SQL and R.

| Area | What I do | Tools |
|---|---|---|
| **Data science** | Applied statistics, from sampling to machine learning: models to predict, explain and segment, A/B tests and other experiments, causal inference and estimates with margins of error | scikit-learn, XGBoost, LightGBM, PyTorch |
| **Data analysis and BI** | Metric definition, funnel analysis, diagnosing drops and spikes, and dashboards for product decisions | Power BI, Tableau, Looker, Metabase, Excel |
| **Generative AI and automation** | Agents that query databases and use tools, LLM and RAG applications, quality and cost evaluation, and process automation | LangChain, LangGraph, n8n |
| **Data engineering** | ETL pipelines, orchestration, distributed processing, data modeling and data quality | Databricks, PySpark, Airflow, Redshift, PostgreSQL |
| **MLOps and cloud** | Model deployment as APIs, CI/CD, automated retraining and daily monitoring | MLflow, FastAPI, Docker, Kubernetes, AWS, Google Cloud, Azure |

All projects on one page: [arthurgoon.github.io](https://arthurgoon.github.io/)

- **[Em Dia: an AI agent for credit data](https://github.com/ArthurGoon/em-dia)**: you ask in Portuguese, the agent writes the SQL and the code decides whether it can run, over 14.3 million rows from the Central Bank of Brazil. A cheap model got 29 of 30 hard questions right; without the prepared database, 17. [Interactive page](https://arthurgoon.github.io/em-dia/).
- **[Crop yield prediction with neural networks](https://github.com/ArthurGoon/safra-multimodal)**: PyTorch network that combines field data, rainfall and vegetation images to predict yield for the 16,000 plots in the dataset. Its error was 20% lower than the best LightGBM. [Interactive page](https://arthurgoon.github.io/safra-multimodal/).
- **[Risk in respiratory hospitalizations](https://github.com/ArthurGoon/sobrevida)**: neural networks against classical survival models on more than 194,000 hospital stays. Switching models changed little, and training on recent data helped more. [Interactive study](https://arthurgoon.github.io/sobrevida/).
- **[ClaimCheck: AI fact-checking](https://github.com/ArthurGoon/ClaimCheck)**: Chrome extension that checks the claims on a page. An LLM extracts the claims, and the extension searches Wikipedia and shows the source passage that decides. On 160 true-or-false claims from a public fact-checking dataset, it got 128 right, 7 wrong and left 25 undecided. [Recorded demo](https://arthurgoon.github.io/ClaimCheck/).
- **[Vigil: website change alerts](https://github.com/ArthurGoon/Vigil)**: you mark a section of a page and get an alert when it changes. Server, scheduler, database, dashboard and automated tests. [Try it in the browser](https://arthurgoon.github.io/Vigil/).
- **[What drives the price of a smartphone](https://github.com/ArthurGoon/preco-de-celulares)**: with the same specs, Sony and Apple cost about 80% more than the average brand. [Interactive dashboard](https://arthurgoon.github.io/preco-de-celulares/).
- **[Goal probability in the World Cup](https://github.com/ArthurGoon/chance-de-gol)**: trained on 2018 and tested on 2022, ranks shots almost as well as StatsBomb's commercial model (AUC of 0.80 versus 0.81). [Interactive shot map](https://arthurgoon.github.io/chance-de-gol/).
- **[Who is close to leaving the NFL? (undergraduate thesis)](https://github.com/ArthurGoon/TCC_NFL)**: what separates one player's risk from another's, across 1,151 players from 2012 to 2024. For a running back, five more missed games come with 55% more risk of leaving the league. For a receiver, what counts is being the team's target. [Interactive page](https://arthurgoon.github.io/carreira-nfl/).
- **[What explains NBA salaries](https://github.com/ArthurGoon/salarios-nba)**: the 446 salaries of 2022-23 against what each player's game suggests. On the first contract, draft order rules. After that, stats and age do. [Interactive page](https://arthurgoon.github.io/salarios-nba/).

</details>
