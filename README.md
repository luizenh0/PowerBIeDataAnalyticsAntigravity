# Dashboard de Marketing Analytics com Integração de IA Multi-Provedor

## 🎯 Objetivo
Este projeto consiste em um dashboard de Marketing Digital avançado e totalmente customizado, desenvolvido de ponta a ponta nativamente dentro do Power BI. O ecossistema elimina intermediários ao realizar a modelagem e agregação de dados no back-end, renderizar uma interface web exclusiva (*Dark/Light Mode*) via front-end integrado e processar insights de negócios em tempo real consumindo APIs de grandes modelos de linguagem (**Gemini, OpenAI e Claude**).

---

## 🖼️ Interface do Projeto
![Demonstração do Dashboard de Marketing Analytics](assets/dark.png)

---

## 🛠️ Stack Tecnológico
* **Power BI & DAX Avançado:** Engenharia de dados e modelagem dimensional estruturada em *Star Schema*. Utilização de DAX avançado para agregação de métricas e serialização dinâmica do modelo de dados para o formato JSON estruturado, atuando como uma API interna de dados.
* **Antigravity:** Biblioteca/Extensão utilizada para manipulação avançada de elementos visuais na camada do front-end, garantindo efeitos de renderização fluidos e otimização do comportamento dos containers customizados.
* **Model Context Protocol (MCP) / Manage MCP Servers:** Infraestrutura de orquestração de contexto para gerenciamento de servidores MCP, permitindo que os provedores de Inteligência Artificial se conectem e compreendam a estrutura de dados e as ferramentas customizadas de forma segura e padronizada.
* **HTML5 & CSS3:** Arquitetura visual do painel construída nativamente dentro de uma medida do Power BI, contando com animações fluidas, design baseado em variáveis globais e suporte a troca de temas em tempo real.
* **JavaScript (ES6) & Chart.js v4:** Criação de lógica assíncrona para manipulação de dados, plotagem de gráficos de alta performance (linhas, barras e rosca) e controle dinâmico de elementos do DOM.
* **APIs de IA (Gemini v1, GPT-4o-mini e Claude 3):** Integração direta e multi-provedor via requisições HTTP estruturadas para contextualização de dados e geração automatizada de insights estratégicos acionáveis.

---

## 🚀 Os 4 Processos Core do Projeto

### 1. Serialização e Extração de Dados (DAX)
Os dados brutos passam por um processo de consolidação onde métricas vitais de marketing (Receita, Custo, Leads, Vendas, Cliques e Impressões) são agregadas dinamicamente via DAX através da medida `JSON Dashboard`. A fórmula cruza contextos temporais e de mídia, empacotando os resultados estritamente em um formato de array JSON pronto para o consumo imediato do front-end.

### 2. Interface Visual Adaptativa (HTML5 / CSS3)
A camada visual utiliza um layout adaptativo híbrido (Block/Flexbox) injetado diretamente no componente de renderização do Power BI. O contêiner de IA (`.ai`) foi projetado de forma dinâmica com o suporte do Antigravity: inicia com o botão de disparo posicionado perfeitamente no canto inferior direito e, ao receber a análise, altera sua estrutura de layout para o modo Coluna, expandindo-se verticalmente para garantir uma leitura fluida e sem cortes de textos longos.

### 3. Conexão Inteligente Multi-IA e Servidores MCP
O motor lógico do painel identifica automaticamente a origem da chave inserida pelo usuário (detectando padrões de chaves do Google, OpenAI ou Anthropic) e direciona os dados para o endpoint correto por meio da orquestração de contexto dos servidores MCP. O script faz o tratamento completo de caracteres especiais para evitar quebras de renderização no navegador e realiza a varredura e unificação de respostas fragmentadas da API do Gemini (`parts.map`), garantindo a integridade dos insights recebidos.

### 4. Sincronização e Renderização Automática na Nuvem
Para contornar as restrições de isolamento de *Iframe Sandbox* impostas pelo servidor web do Power BI Service (que costumam congelar elementos gráficos dinâmicos no carregamento inicial), o projeto implementa um mecanismo de **Carregamento em Cascata (Staggered Polling)**. O script executa atualizações automáticas em múltiplos estágios de milissegundos logo após a abertura da página, garantindo que os gráficos identifiquem a dimensão real do painel na nuvem e se autodesenhem sozinhos, eliminando a necessidade de interações manuais.

---

## 📂 Como Utilizar
1. Acesse o painel interativo diretamente na nuvem pelo **[Link do Dashboard Publicado](https://app.powerbi.com/view?r=eyJrIjoiNDA2NTJlMzYtMmU3MS00ZjJhLTljOTYtM2JkNThhZTI5YTQ3IiwidCI6IjBkNjMzMGFiLWRiZTktNDhjMC05NjhiLTU4NTlhNDI5ZGQwOCJ9)** ou abra o arquivo `projeto_pbi_ant.pbix` no Power BI Desktop.
2. No campo indicado no módulo de IA, insira a sua chave de API de preferência (**OpenAI, Gemini ou Claude**).
3. Altere as datas ou selecione os canais nos filtros nativos; os gráficos e KPIs se recalcularão instantaneamente e o painel de IA gerará recomendações estratégicas exclusivas para o contexto selecionado.

---

## 🎖️ Reconhecimentos e Referências
* Conceito visual e estrutura de layout inspirados no painel de Antonio Bennati.
* Documentação base de conexões assíncronas adaptada a partir de [Materiais de Referências](https://www.thebilab.com.br/).

## 👨‍💻 Autor / Contato

Desenvolvido por **Luiz Henrique Lopes** — *Profissional de Análise de Dados e Business Intelligence*

Se você deseja saber mais sobre a arquitetura deste projeto, tem alguma dúvida ou quer conversar sobre soluções avançadas de Data Intelligence, entre em contato:

* **LinkedIn:** [Luiz Henrique Lopes](http://linkedin.com/in/luiz-henrique-0a2b7a183)
* **E-mail:** [henrique1525.hl@gmail.com](mailto:henrique1525.hl@gmail.com)