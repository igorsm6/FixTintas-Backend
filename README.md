# FixTintas – Back-end

E-commerce de tintas com loja, painel administrativo e API REST para o aplicativo Android. Projeto acadêmico em equipe do curso de Análise e Desenvolvimento de Sistemas da UNIP (PIM IV, 2026).

**Minha parte no projeto:** back-end e API REST.

## Tecnologias

- C# e .NET 9
- ASP.NET Core (Web API e MVC com Razor)
- SQL Server, Entity Framework Core e Dapper
- Autenticação com JWT
- OpenAPI com Scalar
- Microsoft Azure

## O que o sistema faz

- **Loja:** catálogo com busca e filtros, carrinho, cupons, desconto por volume e pedidos
- **Aplicativo:** cores favoritas, calculadora de tinta e simulador de cores na parede
- **Painel da equipe:** produtos, estoque, pedidos, cupons e funcionários, com permissões por perfil

## Arquitetura

```
Navegador   ──> FixTintas.Web ──┐
                                ├──> Negocio ──> Repositorio ──> SQL Server
App Flutter ──> FixTintas.Api ──┘
```

| Projeto | Responsabilidade |
|---|---|
| `FixTintas.Api` | API REST usada pelo aplicativo |
| `FixTintas.Web` | Loja e painel em Razor |
| `FixTintas.Negocio` | Regras de negócio, compartilhadas pelo site e pela API |
| `FixTintas.Repositorio` | Acesso ao banco com EF Core e Dapper |
| `FixTintas.Modelos` | Entidades e DTOs |

O site e a API usam a mesma camada de negócio, então preço, desconto e estoque seguem as mesmas regras nos dois.

## Destaques do back-end

- 65 endpoints, documentados com OpenAPI e Scalar
- Login com JWT e três perfis: cliente, funcionário e gerente
- Senhas guardadas com hash PBKDF2 e sal individual
- Limite de tentativas por IP nas rotas de login e cadastro
- Erros padronizados em JSON, com o código HTTP adequado
- 3 triggers e 3 stored procedures, incluindo baixa de estoque e cancelamento de pedido

## Telas

<!-- Crie a pasta docs/img, coloque os prints com estes nomes e apague esta linha e a de baixo.
![Documentação da API no Scalar](docs/img/scalar.png)
![Página inicial da loja](docs/img/loja.png)
![Painel administrativo](docs/img/painel.png)
-->

## Como rodar

Você precisa do [.NET 9 SDK](https://dotnet.microsoft.com/download) e do SQL Server. O projeto já vem configurado para o LocalDB, instalado com o Visual Studio. Para usar outro servidor, altere a connection string `Padrao` no `appsettings.json` da Api e no da Web.

1. Clone o repositório:

   ```bash
   git clone https://github.com/igorsm6/FixTintas-Backend.git
   cd FixTintas-Backend
   ```

2. Crie o banco de dados:

   ```bash
   dotnet tool install --global dotnet-ef
   dotnet ef database update --project FixTintas.Repositorio --startup-project FixTintas.Api
   ```

3. Inicie a API e, em outro terminal, o site:

   ```bash
   dotnet run --project FixTintas.Api --launch-profile http
   dotnet run --project FixTintas.Web
   ```

4. Acesse a documentação da API em `http://localhost:5000/scalar`. O endereço do site aparece no terminal.

Na primeira execução, o banco recebe um catálogo de exemplo e um usuário gerente. O login inicial fica em `GerenteInicial`, no `appsettings.json`, e a senha precisa ser trocada no primeiro acesso.

> As chaves e senhas deste repositório servem apenas para desenvolvimento local. Troque todas antes de publicar.

## Principais rotas

| Método | Rota | Acesso |
|---|---|---|
| POST | `/api/auth/registrar` | Público |
| POST | `/api/auth/login` | Público |
| GET | `/api/produtos` | Público |
| POST | `/api/calculos/tinta` | Público |
| POST | `/api/pedidos` | Cliente |
| GET, PUT, DELETE | `/api/favoritos` | Cliente |
| Várias | `/api/admin/produtos`, `/api/admin/pedidos` | Funcionário e gerente |
| Várias | `/api/admin/cupons`, `/api/admin/funcionarios` | Gerente |

A lista completa está no Scalar. Detalhes de configuração e solução de problemas estão no [MANUAL.md](MANUAL.md).

## Autor

Igor Souza Moreira: [GitHub](https://github.com/igorsm6) | [LinkedIn](https://www.linkedin.com/in/igormoreira-987151255)
