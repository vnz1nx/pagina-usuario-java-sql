# Sistema Web de Gestão de Usuários e Atividades

Aplicação web em **Java (Servlets/JSP)** integrada a banco relacional **H2** via **JDBC**, com autenticação, operações CRUD, busca filtrada e registro de histórico de atividades vinculado por chave estrangeira (`ON DELETE CASCADE`).

## Funcionalidades
- Autenticação de usuários (`LoginServlet`, `AutenticadoServlet`)
- Cadastro, listagem, edição, atualização e exclusão de usuários (`ListUsersServlet`, `EditUserServlet`, `UpdateUserServlet`, `DeleteUserServlet`)
- Busca filtrada de usuários (`SearchUsersServlet`)
- Consulta do histórico de atividades por usuário (`ShowActivitiesServlet`)

## Stack
- **Java** (Servlets, JSP, JSTL `1.2`)
- **JDBC** + **H2 Database** (`2.2.224`)
- **SQL** (`SQL.txt` com tabelas `usuario` e `atividades`)

## Estrutura do Projeto
```text
src/main/java/
├── Conexao/           # ConnectionFactory e UsuarioRepositorio (JDBC)
├── InsercaoServlet/   # Servlets de autenticação, CRUD, busca e atividades
└── Usuario/           # Modelos Usuario e Atividade
SQL.txt                # DDL das tabelas usuario e atividades
```

## Schema SQL (`SQL.txt`)
- `usuario (ID, nome, email, senha)`
- `atividades (id, usuario_id, acao, data_hora)` com `FOREIGN KEY (usuario_id) REFERENCES usuario(id) ON DELETE CASCADE`
