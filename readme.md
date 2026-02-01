<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/API-JSONPlaceholder-orange?style=for-the-badge" alt="JSONPlaceholder" />
</p>

**Lorem Blog** é uma aplicação web dinâmica que simula um blog moderno com funcionalidades avançadas de navegação e busca. O projeto utiliza a API pública do JSONPlaceholder para obter dados de posts, oferecendo uma experiência fluida através de scroll infinito e pesquisa em tempo real.

### Destaques

- Scroll infinito inteligente com carregamento progressivo.
- Sistema de busca instantânea por título e descrição.
- Manipulação dinâmica do DOM com JavaScript puro.
- Interface responsiva e moderna.
- Feedback visual durante requisições à API.

## Demonstração

<p align="center">
  <img src="./public/demo.png" alt="Demonstração do Projeto" />
</p>

> Interface do blog

## Tecnologias

Este projeto foi construído com as seguintes tecnologias:

- **[HTML5](https://developer.mozilla.org/pt-BR/docs/Web/HTML)** - Estruturação semântica da interface
- **[CSS3](https://developer.mozilla.org/pt-BR/docs/Web/CSS)** - Estilização responsiva e moderna
- **[JavaScript (ES6+)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)** - Lógica de aplicação e manipulação do DOM
- **[JSONPlaceholder](https://jsonplaceholder.typicode.com/)** - API REST pública para dados simulados

## Funcionalidades

### Scroll Infinito

Carrega automaticamente novos posts à medida que o usuário rola a página para baixo:

- **Event Listeners**: Detecta quando o usuário atinge o final da página.
- **Requisições Assíncronas**: Busca novos dados da API de forma não-bloqueante.
- **Carregamento Progressivo**: Adiciona posts incrementalmente para melhor performance.

### Pesquisa Dinâmica

Sistema de busca em tempo real que permite filtrar artigos:

- **Busca por Título**: Filtragem instantânea baseada no título dos posts.
- **Busca por Descrição**: Pesquisa também no conteúdo/descrição dos artigos.
- **Input em Tempo Real**: Resultados atualizados conforme o usuário digita.
- **Manipulação de Arrays**: Filtragem eficiente dos dados em memória.

### Criação Dinâmica de Elementos

Renderização eficiente de conteúdo no DOM:

- **`document.createElement()`**: Criação programática de elementos HTML.
- **Renderização Otimizada**: Adiciona elementos apenas quando necessário.
- **DOM Manipulation**: Controle completo sobre a estrutura da página.

### Interface & UX

Experiência do usuário aprimorada:

- **Design Responsivo**: Adaptável a dispositivos móveis, tablets e desktops.
- **CSS Puro**: Estilização sem dependências de frameworks.
- **Spinner de Carregamento**: Indicador visual durante requisições à API.
- **Feedback Instantâneo**: Interface sempre responsiva às ações do usuário.

### Integração com API

Comunicação eficiente com serviços externos:

- **Fetch API**: Requisições HTTP modernas e assíncronas.
- **Tratamento de Erros**: Gerenciamento de falhas na comunicação.
- **Dados Simulados**: Utiliza JSONPlaceholder para ambiente de demonstração.

## Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](./LICENSE) para mais detalhes.
