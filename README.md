# Bolso Virtual | Aluga Mais

Sistema web para gerenciamento de operações imobiliárias, desenvolvido como projeto acadêmico da disciplina **Eletiva - Programação WEB**, do curso de **Análise e Desenvolvimento de Sistemas**, da **Fatec Araraquara**.

A aplicação permite gerenciar corretores, clientes, vendas, locações, negócios e comissões em um único ambiente.

## 👥 Autores

- Luigi Hisatsuga
- Pedro Alves

## 🚀 Funcionalidades

- **Autenticação:** acesso ao sistema por e-mail e senha.
- **Controle de usuários:** perfis de Administrador, Corretor e Corretor de Locação.
- **Comissões:** consulta e gerenciamento de comissões.
- **Corretores:** cadastro e gerenciamento de corretores.
- **Vendas:** registro e acompanhamento de vendas imobiliárias.
- **Locações:** registro e acompanhamento de locações.
- **Negócios:** gerenciamento de operações de consórcio e captação.
- **Busca e filtros:** localização e consulta de registros.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| PHP | Processamento e lógica do sistema |
| MySQL | Banco de dados |
| HTML5 | Estrutura das páginas |
| CSS3 | Estilização |
| JavaScript | Interatividade e modais |
| Tailwind CSS | Interface visual |
| Font Awesome | Ícones |

## 📁 Estrutura do projeto

```text
SITECOMISSIONAMENTO/
├── bd/
│   └── scriptDB_BolsoVirtual.sql
├── includes/
│   ├── banco.php
│   ├── funcoes.php
│   ├── login.php
│   └── sidebar.php
├── pages/
│   ├── busca.php
│   ├── comissoes.php
│   ├── gerenciar_corretores.php
│   ├── locacoes.php
│   ├── negocios.php
│   └── vendas.php
├── index.php
├── login_form.php
├── login.php
├── logout.php
├── novousuario.php
├── novavenda.php
├── novalocacao.php
├── novonegocio.php
├── editar*.php
├── excluir*.php
├── modal*.js
└── style.css
```

## 🗄️ Banco de dados

O banco de dados MySQL possui seis tabelas principais:

| Tabela | Descrição |
|---|---|
| Usuarios | Cadastro e autenticação dos usuários |
| Cliente | Cadastro de clientes |
| Comissoes | Controle de comissões |
| Vendas | Registro de vendas |
| Locacoes | Registro de locações |
| Negocios | Registro de consórcios e captações |

O script de criação está disponível em `bd/scriptDB_BolsoVirtual.sql`.

## ⚙️ Instalação e configuração

### Pré-requisitos

- PHP;
- MySQL ou MariaDB;
- Apache ou servidor web equivalente;
- Navegador atualizado.

Recomenda-se utilizar o XAMPP para configurar o ambiente local.

### 1. Clonar o repositório

```bash
git clone https://github.com/Luigi-kreator/Eletiva---Prog.-WEB.git
```

### 2. Configurar o banco de dados

1. Inicie o Apache e o MySQL.
2. Acesse o phpMyAdmin.
3. Crie um banco de dados para o projeto.
4. Importe o arquivo `bd/scriptDB_BolsoVirtual.sql`.

### 3. Configurar a conexão

Abra o arquivo:

```text
includes/banco.php
```

Configure os dados de conexão do MySQL para seu ambiente local.

Exemplo:

```php
$banco = new mysqli(
    "localhost",
    "SEU_USUARIO",
    "SUA_SENHA",
    "NOME_DO_BANCO"
);
```

**Importante:** utilize credenciais próprias e nunca publique senhas ou dados de acesso ao banco no GitHub.

### 4. Executar o projeto

Coloque a pasta do projeto no diretório `htdocs` do XAMPP.

Acesse pelo navegador:

```text
http://localhost/SITECOMISSIONAMENTO/login_form.php
```

### 5. Acessar o sistema

Utilize uma conta cadastrada na tabela `Usuarios`.

O script SQL possui um registro administrativo inicial para demonstração. Altere a credencial inicial antes de qualquer publicação ou utilização real.

## 🔐 Segurança

Antes de utilizar o sistema em produção, recomenda-se:

- Armazenar senhas utilizando `password_hash()` e validá-las com `password_verify()`.
- Utilizar consultas preparadas para evitar SQL Injection.
- Proteger as credenciais de conexão.
- Utilizar HTTPS em ambientes publicados.
- Alterar as credenciais iniciais de demonstração.

## 🎓 Informações acadêmicas

- **Instituição:** Fatec Araraquara
- **Curso:** Análise e Desenvolvimento de Sistemas
- **Disciplina:** Eletiva - Programação WEB
- **Cidade:** Araraquara - SP
- **Ano:** 2026

---

Desenvolvido por **Luigi Hisatsuga e Pedro Alves**.
