Projeto de Modelagem de Dados - Escola Virtual de Governo (EVG)

Este repositório contém a implementação de um modelo de dados Star Schema desenvolvido para a disciplina de Business Intelligence II. O objetivo do projeto é transformar uma tabela desnormalizada (One Big Table) de matrículas e cursos da EVG em uma estrutura otimizada para análise.

1. Objetivo da AtividadeO projeto consiste na carga, tratamento e modelagem física e lógica de dados públicos, utilizando as seguintes ferramentas:Power BI / Power Query: Para extração, transformação e carregamento (ETL) e modelagem física.Git / GitHub: Para controle de versão e documentação do projeto.DrawDB: Para o desenho dos modelos conceitual e lógico.
2. Modelagem de DadosModelo Conceitual e LógicoAbaixo estão representadas as estruturas de dados planejadas para suportar a análise das métricas de matrículas. O modelo separa os atributos em Tabelas Dimensão e os eventos quantitativos na Tabela Fato.
3. Estrutura do Modelo (Star Schema)Conforme as boas práticas de modelagem multidimensional aplicadas:Tabela Fato (Fato_Matriculas): Contém as métricas do evento de matrícula e as chaves substitutas (Surrogate Keys) que vinculam aos eixos de análise.Tabelas Dimensão:Dim_Alunos: Atributos demográficos e identificação dos alunos.Dim_Cursos: Informações detalhadas sobre os cursos ofertados.Dim_Turmas: Dados referentes às turmas vinculadas aos cursos.
4. Perguntas de NegócioO modelo foi construído para responder às seguintes questões estratégicas: Qual o volume total de matrículas por categoria de curso? Qual o perfil geográfico ou demográfico predominante dos alunos matriculados? Qual a taxa de ocupação ou desempenho das turmas ao longo do tempo?
5. Processo de ETL e ImplementaçãoCarga e Exploração: Identificação da granularidade dos dados originais.Modelagem Física: Criação de chaves substitutas e remoção de chaves naturais da tabela fato para otimização de performance.Tipagem: Ajuste rigoroso dos tipos de dados, eliminando o tipo "Qualquer" e formatando IDs corretamente.Relacionamentos: Configuração de vínculos 1:N (Um para Muitos) com direção de filtro única (Dimensão para Fato).

├── data/                  # Diretório para armazenamento do dataset (ignorado no git)
├── imagens/              # Imagens exportadas do DrawDB
│   └── drawdbimagem.png
├── projeto.pbip          # Projeto do Power BI
├── README.md             # Documentação do projeto
└── .gitignore            # Arquivos e extensões ignoradas

![Modelo Conceitual e Logico](fMatriculas_2026-04-13T17_26_40.521Z.svg)