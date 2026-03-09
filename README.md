# 📚 Conectando Leitores — Testes de API

Projeto de testes funcionais de API desenvolvido em equipe durante o voluntariado na **Qa.Coders Academy**, cobrindo os principais fluxos da plataforma **Conectando Leitores** — uma biblioteca comunitária digital de livros.

> ⚠️ **Este projeto foi desenvolvido única e exclusivamente para a Qa.Coders Academy**, como parte das atividades práticas do programa de voluntariado. A plataforma Conectando Leitores é um sistema interno da academia utilizado para fins de treinamento e capacitação de QA Testers.

---

## 🧪 Sobre o Projeto

### O Produto

A **Biblioteca Comunitária Digital — Conectando Leitores** é uma plataforma online que permite a usuários e administradores gerenciar um acervo de livros digitais de forma colaborativa. Seu objetivo é democratizar o acesso à leitura, oferecendo funcionalidades de cadastro de usuários, inclusão de obras e leitura diretamente na plataforma, sem necessidade de download ou prazos de devolução.

**Principais funcionalidades testadas:**

- **Administrador:** cadastro, gerenciamento de usuários, gerenciamento de obras (aprovar, editar, excluir) e gerenciamento de categorias
- **Usuário:** cadastro e login, inserção de obras no acervo, listagem com filtros por categoria, leitura online e denúncia de conteúdo impróprio

**Requisitos não funcionais cobertos nos testes:**
- Segurança: validação de regras de formato de senha e controle de autenticação
- Usabilidade: consistência das mensagens de erro retornadas pela API
- Controle de acesso: separação de permissões entre perfis Admin e User

### A Suíte de Testes

Construída no **Postman**, cobre os módulos de Usuário, Autenticação, Administração e Livros. Os testes validam regras de negócio, status codes, mensagens de erro e comportamentos esperados tanto nos fluxos de sucesso (Happy Path) quanto nos fluxos de falha (Sad Path).

---

## 🗂️ Estrutura da Collection

```
Conectando_Leitores
├── 00_User
│   ├── Login
│   │   └── login_Admin
│   ├── Happy Path
│   │   ├── user_Register ✅
│   │   ├── list_All_User ✅
│   │   └── delete_User ✅
│   └── Sad Path
│       ├── Name (7 cenários)
│       ├── Surname (7 cenários)
│       ├── Mail (7 cenários)
│       ├── BirthDate (2 cenários)
│       ├── Password (10 cenários)
│       └── Confirm-Password (8 cenários)
├── 01_Auth
│   ├── login_Admin
│   ├── login_User
│   ├── validateToken
│   └── logout
├── 02_Notification
│   └── notification (GET)
├── 03_Admin
│   ├── Login
│   ├── Happy Path (admin_Register, user_Register, list, delete)
│   └── Sad Path (Name, Surname, Mail, BirthDate, Password, Confirm-Password)
└── 04_Books
    ├── Admin (list_Books, uploadBook)
    └── User
        ├── Happy Path (login_User, list_Books, uploadBook)
        └── Sad Path (author, category, description, title, token — 10 cenários)
```

---

## ✅ O que foi testado

### Módulo de Usuário — Registro (`POST /user/register`)

**Happy Path**
- Cadastro com dados válidos gerados dinamicamente → `201 Created`

**Sad Path — firstName / lastName**
| Cenário | Resultado esperado |
|---|---|
| Nome com 1 caractere | Erro de tamanho mínimo |
| Nome vazio | Campo obrigatório |
| Nome com números | Validação de formato |
| Nome com 51 caracteres | Erro de tamanho máximo |
| Nome com caracteres especiais | Validação de formato |
| Nome em letras minúsculas | Validação de capitalização |
| Nome apenas com números | Validação de formato |

**Sad Path — E-mail**
| Cenário | Status esperado |
|---|---|
| E-mail já cadastrado | `409 Conflict` |
| Domínio inválido | `400 Bad Request` |
| E-mail vazio | `400 Bad Request` |
| Sem ponto no domínio | `400 Bad Request` |
| Sem arroba | `400 Bad Request` |
| E-mail com 65+ caracteres | `400 Bad Request` |

**Sad Path — Senha e Confirmação de Senha**
- Senha diferente da confirmação
- Apenas letras minúsculas / maiúsculas
- Sem caractere especial
- Sem número
- Com espaço
- Com 5 ou 11 caracteres (fora do limite)
- Campos vazios

**Sad Path — Data de Nascimento**
- Data com letras no lugar do ano
- Data vazia

### Módulo de Autenticação (`/auth`)
- Login Admin e User
- Validação de token (`GET /auth/validateToken`)
- Logout

### Módulo de Livros (`/book`)
- Listagem paginada por Admin e User
- Upload de livro com capa (Admin)
- Upload sem capa (User)
- Sad Path: título, autor, categoria, descrição inválidos ou em branco
- Upload sem token de autenticação → `401 Unauthorized`

---

## ⚙️ Técnicas utilizadas

- **Geração dinâmica de dados** com scripts de pré-requisição em JavaScript (nomes, e-mails, senhas e datas aleatórios a cada execução)
- **Captura automática de token** após login via `pm.environment.set`
- **Asserções nos testes** validando `status code` e `response body`
- **Autenticação Bearer Token** com variáveis de ambiente
- **Organização por perfil** (Admin vs. User) para validar controle de acesso

---

## 🚀 Como executar

### Pré-requisitos
- [Postman](https://www.postman.com/downloads/) instalado
- Acesso à API do Conectando Leitores (ambiente de testes)

### Passos

1. Importe a collection:
   - Abra o Postman → **Import** → selecione `Conectando_Leitores.postman_collection.json`

2. Importe o environment:
   - **Import** → selecione `Oraculo.postman_environment.json`
   - Selecione o environment **Oraculo** no canto superior direito

3. Configure as variáveis de ambiente:
   | Variável | Descrição |
   |---|---|
   | `URL` | URL base da API (ex: `https://api.conectandoleitores.com/`) |
   | `tokenAdmin` | Preenchido automaticamente após o login Admin |

4. Execute a collection:
   - Clique em **Run** na collection para rodar todos os testes em sequência
   - Recomenda-se iniciar pelo `login_Admin` para capturar o token antes dos demais

---

## 🐞 Bugs encontrados

> ⚠️ Alguns cenários do Sad Path retornaram `201 Created` ao invés de erro, indicando falhas de validação na API. Exemplos:
> - Registro com `firstName` contendo apenas 1 caractere → retornou `201` (esperado: erro)
> - Registro com nome em letras minúsculas → retornou `201` (esperado: erro de formato)
> - Senha diferente da confirmação → retornou `201` (esperado: erro de validação)

---

## 📸 Evidências

> _Prints do Azure DevOps (tasks, bug reports) e telas do sistema serão adicionados aqui em breve._

---

## 🛠️ Ferramentas

| Ferramenta | Uso |
|---|---|
| Postman | Criação e execução dos testes |
| JavaScript | Scripts de pré-requisição e asserções |
| Azure DevOps | Gestão de tasks e rastreamento de bugs |
| Git / GitHub | Versionamento dos artefatos de teste |

---

## 👥 Equipe

Projeto desenvolvido em equipe de 3 QA Testers durante o voluntariado na Qa.Coders Academy.

| Integrante | Contribuição | GitHub |
|---|---|---|
| **Matheus Victor Costa Nunes** | Responsável principal pela collection `00_User`,`01_Auth`,`03_Admin` + colaboração nas demais | [@MatheusVictor01](https://github.com/MatheusVictor01) |
| **Elifas Martins Zaire Andrade** | Colaboração em todas as collections | [@ElifasMartinsZaireAndrade](https://github.com/ElifasMartinsZaireAndrade) |
| **Arthur Neres** | Colaboração em todas as collections | [@ArthuuurDev](https://github.com/ArthuuurDev) |
| **carlos Eduardo Ventura Silva** | Responsável pelo Backend e Frontend | [@cadu-ventura](https://github.com/cadu-ventura) |
