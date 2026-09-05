# CodeFactory Solutions — Projeto DevOps

## Sobre o projeto

A **CodeFactory Solutions** é uma empresa fictícia de desenvolvimento de sistemas web que, devido ao seu crescimento, passou a enfrentar problemas relacionados à organização, padronização, integração entre desenvolvedores, documentação, configuração de ambientes e entrega de novas funcionalidades.

Como proposta de melhoria, atuamos como uma **consultoria de tecnologia**, utilizando o projeto **DevOps API** como referência prática para demonstrar a aplicação da Cultura DevOps.

O DevOps API é uma **API REST desenvolvida em Python com Flask para gerenciamento de equipamentos**, criada para demonstrar como práticas de desenvolvimento, versionamento, automação e conteinerização podem contribuir para um processo mais organizado e confiável.

## Objetivo

O objetivo do projeto é demonstrar, na prática, uma forma mais organizada de desenvolver, testar, versionar e disponibilizar aplicações.

A solução busca contribuir para os principais problemas identificados na CodeFactory Solutions:

* Falta de padronização dos projetos;
* Dificuldade de integração entre desenvolvedores;
* Problemas relacionados ao versionamento;
* Erros após alterações no sistema;
* Dificuldade na configuração do ambiente;
* Falta de documentação;
* Processos manuais de validação e entrega.

## Tecnologias utilizadas

* Python
* Flask
* SQLAlchemy
* Pytest
* MySQL
* Docker
* Docker Compose
* Git
* GitHub
* GitHub Actions
* Swagger

## Práticas DevOps

O projeto utiliza diferentes práticas para demonstrar a adoção da Cultura DevOps:

* **Git:** controle e histórico das alterações realizadas no código;
* **GitHub:** hospedagem do projeto e colaboração entre os desenvolvedores;
* **Branches:** separação das etapas de desenvolvimento;
* **Pull Requests:** integração e revisão das alterações;
* **Docker:** padronização e conteinerização do ambiente da aplicação;
* **Docker Compose:** configuração dos serviços necessários para execução do projeto;
* **GitHub Actions:** automação da Integração Contínua;
* **Pytest:** realização de testes automatizados;
* **Swagger:** documentação e facilitação da utilização dos endpoints;
* **README:** centralização das informações e instruções do projeto.

## Organização do desenvolvimento

O desenvolvimento foi organizado utilizando diferentes branches para separar as responsabilidades de cada etapa.

A branch `main` representa a versão final e integrada do projeto.

A branch `desenvolvimento` foi utilizada para organização e documentação.

A branch `feature/ci` foi utilizada para implementação das práticas relacionadas à Integração Contínua, Docker e configuração do ambiente.

Esse modelo permite separar as alterações e posteriormente integrá-las de forma controlada.

## Integração Contínua

A pipeline de **GitHub Actions** foi implementada para automatizar etapas de validação do projeto.

O processo permite verificar automaticamente alterações realizadas no código, incluindo testes e validações relacionadas ao ambiente Docker.

Dessa forma, a solução demonstra como a automação pode reduzir erros manuais e aumentar a confiabilidade das alterações antes de sua integração.

## Conteinerização

O projeto utiliza **Docker** para criar um ambiente padronizado para execução da aplicação.

O **Dockerfile** contém as configurações necessárias para criação da imagem da aplicação, enquanto o **Docker Compose** permite configurar e executar os serviços utilizados pelo projeto, incluindo o banco de dados MySQL.

Essa abordagem facilita a configuração do ambiente e reduz problemas enfrentados por novos desenvolvedores ao iniciar o projeto.

## Documentação

A documentação do projeto está organizada principalmente no **README.md** e na documentação dos endpoints por meio do **Swagger**.

O README apresenta informações sobre:

* Objetivo do projeto;
* Tecnologias utilizadas;
* Estrutura dos diretórios;
* Instalação;
* Configuração;
* Execução da aplicação.

A documentação contribui para reduzir a dependência do conhecimento individual dos desenvolvedores e facilita a entrada de novos integrantes na equipe.

## Resultado

O projeto demonstra, de forma prática, como a adoção de práticas DevOps pode contribuir para solucionar problemas existentes na CodeFactory Solutions.

A utilização conjunta de **Git, GitHub, branches, Pull Requests, testes, Docker, GitHub Actions e documentação** proporciona um fluxo de desenvolvimento mais organizado, padronizado e automatizado.

A proposta serve como uma referência para que a CodeFactory Solutions possa aplicar práticas semelhantes em seus futuros projetos.
