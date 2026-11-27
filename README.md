# Docker Todo-List

Projeto desenvolvido para praticar conteinerização de aplicações full-stack e orquestração de serviços utilizando **Docker** e **Docker Compose**.

## Sobre o Projeto

O projeto consiste na configuração de containers isolados para os serviços de front-end, back-end e testes de uma aplicação de lista de tarefas (Todo-List), garantindo portabilidade, isolamento de ambiente e comunicação entre serviços.

### Principais Recursos Implementados

- **Dockerfiles dedicados**: Criação de imagens customizadas para as aplicações front-end e back-end com definição de diretórios de trabalho, instalação de dependências e exposição de portas.
- **Orquestração com Docker Compose**: Gerenciamento integrado dos containers, redes internas, variáveis de ambiente e ordem de inicialização (depends_on).
- **Comandos e automação**: Scripts para construção de imagens, execução de containers e gerenciamento do ciclo de vida da aplicação.

## Tecnologias Utilizadas

- **Docker**
- **Docker Compose**
- **Node.js**
- **JavaScript (ES6+)**

## Como Executar Localmente

1. Clone este repositório:
   ``bash
   git clone [https://github.com/Nadi0301/project-docker-todo-list.git](https://github.com/Nadi0301/project-docker-todo-list.git)
   ``

2. Acesse a pasta do projeto:
   ``bash
   cd project-docker-todo-list
   ``

3. Suba os containers com Docker Compose:
   ``bash
   docker-compose up -d --build
   ``

---

Desenvolvido por **Nadijane Souza** — [GitHub](https://github.com/Nadi0301)
