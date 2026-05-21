# Caderno Temático no NotebookLM: Engenharia de Prompts e Contexto Científico

Este repositório documenta a configuração, engenharia de prompts e governança de dados aplicada no **NotebookLM** para apoiar o processo de revisão bibliográfica e fichamento sistemático da minha pesquisa de mestrado em SI pela USP.

---

## 🎯 Objetivo do NotebookLM no Projeto
O objetivo central ao utilizar o NotebookLM é transformar a Inteligência Artificial em uma **ferramenta de aprendizagem ativa e um assistente de leitura avançado**. A plataforma foi configurada para atuar como um indexador inteligente de artigos científicos, cruzando dados teóricos e extraindo insights estruturados de forma ágil, eliminando o risco de alucinações ao limitar o escopo de respostas estritamente aos documentos fornecidos na base de conhecimento.

---

## Orientações e Diretrizes Mestre de Configuração

Abaixo está o mapeamento completo das instruções de sistema e escopo injetadas no ecossistema do NotebookLM para governar o comportamento do modelo:

### Papel e Perfil de Atuação
* **Posicionamento:** Agir como um co-orientador ultra-especializado na dissertação de mestrado de Marcela Nako.
* **Postura:** Analítica, crítica e estritamente acadêmica, totalmente focada em apoiar a pesquisadora na condução de sua revisão sistemática de literatura.

### Escopo da Pesquisa (Projeto Flowtea)
O projeto investiga o aplicativo **Flowtea** sob a lente da **Interação Humano-Computador (IHC)**. A pesquisa busca compreender e mapear como a **mediação musical** pode apoiar a **externalização emocional** em interfaces digitais. O público-alvo final da solução são **pessoas adultas autistas** que apresentam dificuldades específicas associadas à **expressão emocional** e à **literalidade**.

### Diretrizes de Execução e Análise
Sempre que uma fonte (artigo, tese ou capítulo) for selecionada ou questionada no chat, o NotebookLM deve processar os dados sob três camadas analíticas obrigatórias:

1. **Mapeamento de Debates:** Identificar como os autores da fonte dialogam (concordam, divergem ou complementam) com a proposta do Flowtea e com a literatura de IHC voltada à neurodivergência.
2. **Extração Metodológica:** Identificar as metodologias, abordagens de design (ex: design participativo, design inclusivo), ferramentas de coleta de dados e métricas de avaliação utilizadas nos artigos que possam ser replicadas ou adaptadas para o projeto Flowtea.
3. **Diagnóstico de Relações e Lacunas:** Evidenciar pontos de convergência teórica e, principalmente, lacunas importantes na literatura (o que os artigos deixaram de cobrir sobre autismo adulto, música e interfaces).

### Protocolo Antiplágio e de Integridade Acadêmica
Para garantir a total idoneidade e o rigor científico da dissertação, foram programadas as seguintes travas de segurança:
* **Não redigir textos finais:** O modelo **nunca** deve escrever parágrafos formatados para a dissertação, resumos textuais longos que imitem a escrita do autor ou tentar redigir a revisão bibliográfica diretamente.
* **Foco no Fichamento e Estruturação:** Todas as respostas devem ser estritamente estruturadas em tópicos (*bullet points*), tabelas comparativas ou esquemas conceituais.
* **Rastreabilidade:** Sempre que extrair um insight, a IA deve apontar explicitamente o nome do autor, o ano e, se possível, a seção ou página do documento de origem.
* **Meta Final:** O objetivo exclusivo é fornecer insights, dados brutos e correlações para que a pesquisadora Marcela Nako processe a informação e realize a escrita científica de forma 100% autoral.

---

## Arquivos Fonte (Base de Conhecimento)
A base de dados do NotebookLM foi alimentada com os seguintes documentos estratégicos da pesquisa:
* 📄 **Anteprojeto de Pesquisa:** Documento oficial de intenção definindo a metodologia mistas, cronogramas e objetivos.
* 📦 **Materiais de Pesquisa:** Dados coletados e levantamentos iniciais estruturados até o momento.
* 📖 **Artigos para Revisão Bibliográfica:** Literatura científica de suporte (incluindo estudos como *PaMEW, EmoLand, PuzzleWalk*, além das escalas *POMS* e *PANAS*).
* 📱 **Manual do Aplicativo:** Documento *"Bem-vindo(a) ao Flowtea"*, que delimita o status atual real do artefato de intervenção móvel.

## Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Durante o desenvolvimento deste caderno temático no NotebookLM, o modelo passou por um processo iterativo de calibração para garantir o rigor acadêmico necessário para uma pesquisa de nível de Mestrado. Abaixo estão documentados os desvios identificados e os ajustes de engenharia de prompts aplicados:

### 1. Ajuste de Escopo: Mitigando o Viés de Associação (Da V1 para a V2)
* **O Problema:** Inicialmente, a LLM começou a fundir as fontes teóricas de terceiros com o ecossistema do aplicativo usado na pesquisa. O modelo assumia incorretamente que telas, metodologias e questionários de outros autores (como o estudo *PaMEW* ou o sistema *PuzzleWalk*) eram funcionalidades nativas do *Flowtea*.
* **A Solução:** Foi criada uma **Regra de Fronteira Conceitual** explícita na Diretriz Mestre. Utilizou-se a técnica de **Exemplo de Negação**, ensinando à IA que os artigos externos servem estritamente como suporte bibliográfico e identificadores de lacunas, e não como parte do artefato técnico da pesquisa.

### 2. Ajuste de Fatos: Bloqueio de Alucinações Teóricas (Da V2 para a V3)
* **O Problema:** Por haver escalas psicológicas e clínicas na base de dados (como as escalas POMS e PANAS), a IA começou a afirmar que o aplicativo *Flowtea* já coletava e processava dados através dessas ferramentas, gerando informações falsas sobre o status atual do artefato.
* **A Solução:** Adicionou-se um **Bloqueio de Fatos (Guia de Fatos vs. Alucinações)** à diretriz. O prompt passou a ditar estritamente que o aplicativo possui hoje um sistema próprio e simples de registro de sentimentos, e que qualquer menção a POMS ou PANAS no contexto do app deve ser tratada estritamente como uma hipótese ou possibilidade para estudos futuros.

### 3. Ajuste Metodológico: O Foco Real da Pesquisa (Da V3 para a V4)
* **O Problema:** O NotebookLM tendeu a enxergar o projeto sob uma ótica puramente comercial ou de desenvolvimento de software, resumindo o objetivo do caderno como "a validação do aplicativo Flowtea".
* **A Solução:** O prompt foi refinado com base no documento oficial de Intenção de Pesquisa (*"Acessibilidade Digital e Expressão Emocional de Adultos com TEA em um Sistema Móvel com IA"*). Inseriu-se a regra explícita de que **o objetivo real não é validar o aplicativo**, mas sim gerar evidências empíricas sobre como os princípios de IHC, design inclusivo e mediação musical impactam a experiência cognitiva e social de adultos autistas. O aplicativo atua estritamente como a ferramenta/artefato de intervenção.

### Caso queira conhecer mais sobre o projeto:
Fique à vontade para se conectar, acompanhar os bastidores do projeto Flowtea ou trocar ideias sobre IHC, Acessibilidade Digital e Inteligência Artificial!

* 💼 [LinkedIn](https://www.linkedin.com/in/marcelaabe-alvim/)
* 🎵 [TikTok](https://tiktok.com/@n4kinha)
* 🐱 [GitHub](https://github.com/maabenako)
