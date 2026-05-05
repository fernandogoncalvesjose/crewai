# Crewai

Este projeto reúne pesquisas e protótipos em duas frentes principais: análise de mercado e planejamento de viagem.

## Estrutura do projeto

- `mercado/`
    - `analise_mercado.ipynb` - notebook com análise de mercado.
    - `artigo.md` / `artigo.html` - relatório completo sobre o setor de tecnologia em 2024.
    - `requirements.txt` - dependências utilizadas no notebook de mercado.
- `planejador-de-viagem/`
    - `agent.ipynb` - notebook com agente/planner para planejar viagens.
    - `requirements.txt` - dependências do planejador de viagem.
- `OpenAI.txt` - arquivo local com chaves ou anotações relacionadas ao uso do OpenAI (não deve ser versionado).

## O que é este projeto

O repositório serve como um espaço de trabalho para pesquisa e desenvolvimento de soluções baseadas em análise de dados e inteligência artificial. A pasta `mercado` contém um relatório de mercado com foco em tecnologia, enquanto `planejador-de-viagem` traz um protótipo de agente ou fluxo para auxiliar no planejamento de viagens.

## Tecnologias utilizadas

- Python
- Jupyter Notebook
- Markdown / HTML para relatórios
- Possível uso de bibliotecas de ciência de dados e APIs de IA (consultar os arquivos `requirements.txt` em cada pasta)

## Exemplo de análise de mercado

O arquivo `mercado/artigo.md` apresenta um relatório completo sobre o setor tecnológico em 2024, incluindo:

- resumo executivo e visão do setor;
- tendências de inteligência artificial, nuvem, IoT, cibersegurança e 5G;
- análise competitiva com grandes players e startups;
- oportunidades, ameaças e recomendações estratégicas.

## Como usar

1. Abra o notebook correspondente no Jupyter ou VS Code.
2. Instale as dependências com:

```bash
pip install -r mercado/requirements.txt
pip install -r planejador-de-viagem/requirements.txt
```

3. Execute os notebooks para explorar a análise de mercado e o planejador de viagem.

## Observações

- Adicione chaves e segredos em arquivos de ambiente (`.env`) e mantenha-os fora do controle de versão.
- Ajuste o conteúdo conforme for evoluindo o projeto.
