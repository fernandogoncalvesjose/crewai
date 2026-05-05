# CrewAI

Projeto de pesquisa e desenvolvimento centrado no uso de CrewAI: criação de agents, tasks e crew, incluindo suporte a múltiplos agentes colaborando em um mesmo fluxo de trabalho.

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

O repositório serve como um espaço de trabalho para exploração de CrewAI e automação com agents. O foco principal é:

- criação e coordenação de agents;
- definição de tasks para cada agent;
- montagem de crews e fluxos de multi-agent;
- validação de resultados em relatórios e protótipos.

A pasta `mercado` traz um relatório estratégico que demonstra o resultado da aplicação de pesquisa de mercado e análise de tendências. A pasta `planejador-de-viagem` mostra um protótipo de agent com uso prático em planejamento.

## Tecnologias utilizadas

- Python
- Jupyter Notebook
- CrewAI / multi-agent orchestration
- Markdown e HTML para relatórios
- Bibliotecas de ciência de dados e integração com APIs de IA (ver `requirements.txt` em cada pasta)

## Resultado do projeto de mercado

O arquivo `mercado/artigo.md` contém o resultado completo da análise de mercado, incluindo:

- resumo executivo e visão do setor tecnológico em 2024;
- principais tendências em inteligência artificial, computação em nuvem, IoT, cibersegurança e 5G;
- análise competitiva entre grandes players, startups e concorrentes regionais;
- oportunidades de mercado, ameaças e recomendações estratégicas.

Esse resultado mostra como a pesquisa pode ser usada para apoiar decisões estratégicas e validar propostas de valor para o mercado.

## Como usar

### 1. Instalação

Instale as dependências de cada módulo:

```bash
pip install -r mercado/requirements.txt
pip install -r planejador-de-viagem/requirements.txt
```

### 2. Execução

Abra os notebooks no Jupyter ou no VS Code e execute as células para explorar:

- `mercado/analise_mercado.ipynb` para a análise de mercado e o relatório do setor.
- `planejador-de-viagem/agent.ipynb` para o protótipo de agent e fluxo de planejamento.

### 3. Exemplo de fluxo multi-agent

O projeto foca em CrewAI e na orquestração de múltiplos agentes. Um fluxo típico inclui:

1. Definir um `crew` com agentes especializados em tarefas específicas.
2. Criar `tasks` para cada agent, como pesquisa de mercado, análise de dados e geração de relatórios.
3. Executar o workflow onde os agents compartilham resultados e colaboram para concluir o objetivo.

Isso permite validar como agentes independentes podem trabalhar juntos em um mesmo projeto, conectando análise de mercado e execução operacional.

## Observações

- Mantenha chaves e segredos em arquivos de ambiente (`.env`) e fora do controle de versão.
- Use `.gitignore` para evitar versionar dados sensíveis e artefatos temporários.
- Ajuste e expanda o projeto conforme forem evoluindo os casos de uso de CrewAI.

## Exemplo aberto do relatório

O `mercado/artigo.md` está disponível como exemplo aberto para leitura. Ele pode ser visualizado diretamente em Markdown ou convertido para HTML como `mercado/artigo.html`.

- O arquivo apresenta uma análise estruturada do mercado de tecnologia em 2024.
- Ele funciona como um exemplo prático do resultado esperado para relatórios gerados dentro deste projeto.
- Para ver o conteúdo, abra `mercado/artigo.md` no editor ou abra `mercado/artigo.html` no navegador.
