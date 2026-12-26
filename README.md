<h1 align="center">🎞️ Movies GraphQL API</h1>

<p align="center">
  Primeira versão da API GraphQL de catálogo de filmes, em .NET 6.
</p>

<p align="center">
  <img alt="Ano" src="https://img.shields.io/badge/ano-2024-64748B?style=for-the-badge"/>
  <img alt="Status" src="https://img.shields.io/badge/status-arquivado-6B7280?style=for-the-badge"/>
  <img alt=".NET 6" src="https://img.shields.io/badge/.NET-6-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img alt="GraphQL" src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white"/>
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-16A34A?style=for-the-badge"/>
</p>

---

> 🗄️ **Projeto de 2024, arquivado.** Este repositório foi substituído pelo [cineplus-graphql-api](https://github.com/tallesvini/cineplus-graphql-api), que tem o mesmo código e é o repositório mantido. Ele permanece aqui apenas como registro.

## 📖 Sobre

API GraphQL que expõe um catálogo de filmes e categorias em um único endpoint, com consultas e mutations de criação, atualização e exclusão.

## ✨ Funcionalidades

- 🎬 Consulta de filmes e categorias, em lista ou por id
- ✍️ Mutations de criação, atualização e exclusão
- 🧭 Endpoint único em `POST /graphql`

## 🏗️ Arquitetura

```text
FilmsCatalog.API          Schema, queries, mutations e endpoint GraphQL
FilmsCatalog.Types        Tipos GraphQL de entrada e saída
FilmsCatalog.DataAccess   Repositórios
FilmsCatalog.Database     Entidades, mapeamentos e migrations
FilmsCatalog.Utilities    Utilitários compartilhados
```

## 🛠️ Tecnologias

| Camada | Tecnologias |
|---|---|
| Linguagem e runtime | C# · .NET 6 |
| API | ASP.NET Core · GraphQL for .NET · GraphiQL |
| Persistência | Entity Framework Core · MySQL (Pomelo) |

## 📚 Documentação

A referência completa de queries e mutations, com payloads e respostas, está no repositório mantido: [docs/api-reference.md](https://github.com/tallesvini/cineplus-graphql-api/blob/main/docs/api-reference.md).

## 🚀 Como executar

```bash
git clone https://github.com/tallesvini/movies-graphql-api.git
cd movies-graphql-api
dotnet ef database update --project FilmsCatalog.Database --startup-project FilmsCatalog.API
dotnet run --project FilmsCatalog.API
```

Antes, configure a connection string `DefaultConnection` do projeto `FilmsCatalog.API`.

## 📄 Licença

Distribuído sob a licença [MIT](LICENSE).

## 👤 Autor

**Talles Vinicius** · [GitHub](https://github.com/tallesvini) · [LinkedIn](https://www.linkedin.com/in/tallesvinicius/)
