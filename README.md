# 🌌 Velaris Connect API

![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-FFD1DC?style=for-the-badge&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%20Core-E0BBE4?style=for-the-badge&logo=dotnet&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-FFCCF9?style=for-the-badge&logo=angular&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-D4F0F0?style=for-the-badge&logo=swagger&logoColor=444)

> "Para as estrelas que ouvem e os sonhos que são atendidos." 

**Velaris Connect** é um projeto fullstack de estudo que simula um sistema de gerenciamento de acervo literário e registros da Corte Noturna. O objetivo principal é demonstrar a integração **Contract-First** entre um backend em .NET e um frontend em Angular utilizando o ecossistema OpenAPI/Swagger.

---

## 🚀 O Conceito Técnico

A proposta central deste repositório é a **automação de ponta a ponta**. Em vez de escrever manualmente as interfaces e serviços no Angular, o projeto utiliza o `swagger.json` gerado pelo .NET para criar toda a camada de comunicação do frontend automaticamente.

### Principais Funcionalidades:
*   **API Design-First:** Documentação automática com Swagger.
*   **Auto-Generation:** Uso do `@openapitools/openapi-generator-cli` para gerar serviços TypeScript.
*   **Type Safety:** Sincronização rigorosa entre os modelos do C# e as interfaces do Angular.

---

## 🛠️ Tecnologias e Ferramentas

### Backend
*   **.NET Core 8+** (Web API)
*   **Entity Framework Core** (Persistência de dados)
*   **Swashbuckle** (Geração de Swagger/OpenAPI)

### Frontend
*   **Angular** (Interface e SPA)
*   **RxJS** (Programação reativa para consumo da API)
*   **OpenAPI Generator** (Conversão do contrato para código)
