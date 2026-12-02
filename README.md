# TopCarros

Plataforma web completa para divulgação e compra de veículos, desenvolvida em **PHP** e **MySQL**.

## Funcionalidades
- **Autenticação de usuários:** cadastro, login, logout e controle de sessão (`auth_check.php`).
- **Gestão de veículos e marcas:** cadastro, edição e exclusão de marcas e veículos.
- **Gestão de anúncios:** criação, listagem, edição, upload de imagens e remoção de anúncios.
- **Fluxo de compra:** carrinho de compras (`Carrinho.php`), histórico e detalhes de compras.
- **Painel administrativo:** dashboard centralizado (`dashboard.php`).

## Tecnologias
- **Backend:** PHP
- **Banco de Dados:** MySQL (scripts na pasta `Banco de dados/`)
- **Frontend:** HTML5, CSS3, JavaScript

## Como executar localmente
1. Importe o script SQL localizado em `Banco de dados/` no seu servidor MySQL.
2. Configure as credenciais de conexão em `config.php`.
3. Execute o projeto em um ambiente PHP local (XAMPP, Laragon ou `php -S localhost:8000`).
