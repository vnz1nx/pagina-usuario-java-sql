# Sistema Web de Gestão de Usuários e Atividades (Java + SQL)

![Preview de pagina-usuario-java-sql](./docs/preview.png)

| Listagem CRUD & Busca Filtrada | Histórico de Atividades & Schema SQL |
| :---: | :---: |
| ![Listagem CRUD & Busca Filtrada](./docs/preview-2.png) | ![Histórico de Atividades & Schema SQL](./docs/preview-3.png) |


Aplicação web em **Java (Servlets/JSP)** integrada ao banco relacional **H2** via **JDBC**, com autenticação, operações CRUD completas, busca filtrada e trilha de histórico de atividades por usuário.

## O que é

Um sistema web MVC tradicional em Java para cadastro e administração de contas de usuários, mantendo o registro de ações executadas em uma tabela relacional vinculada por chave estrangeira com integridade referencial (`ON DELETE CASCADE`).

## Qual necessidade atende

Desenvolvido como projeto acadêmico focado em fundamentos sólidos de **back-end Java e banco de dados relacional**, o projeto resolve o desafio de construir um fluxo web completo **sem frameworks pesados**, aplicando diretamente Servlets, JSP/JSTL, conexão JDBC pura, controle de sessão e modelagem SQL com relacionamento pai-filho.

## O que oferece

- **Autenticação de usuários:** login e verificação de sessão (`LoginServlet`, `AutenticadoServlet`).
- **CRUD completo de usuários:** cadastro (`ServetMain`), listagem (`ListUsersServlet`), edição (`EditUserServlet`, `UpdateUserServlet`) e exclusão (`DeleteUserServlet`).
- **Busca filtrada:** pesquisa dinâmica de usuários cadastrados (`SearchUsersServlet`).
- **Histórico de atividades por usuário (`ShowActivitiesServlet`):** consulta de ações registradas com timestamp automático (`DEFAULT CURRENT_TIMESTAMP`) e exclusão em cascata ao remover o usuário (`ON DELETE CASCADE`).
- **Interface responsiva:** páginas JSP estilizadas com Bootstrap.

## Como usar

### Requisitos
- **Java JDK 11+** (ou JDK 17)
- **Apache Tomcat 9** (compatível com `javax.servlet` / JSTL 1.2)
- IDE Java (Eclipse IDE for Enterprise Java / IntelliJ IDEA) ou deploy manual em WAR

### Passo 1 — Criar as tabelas no banco H2
A classe `Conexao/ConnectionFactory.java` conecta em:
- **URL JDBC:** `jdbc:h2:~/test`
- **Usuário:** `sa` | **Senha:** `sa`

Execute o script [`SQL.txt`](./SQL.txt) no console do H2 para criar as tabelas:
```sql
CREATE TABLE usuario (
    ID INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(255),
    email VARCHAR(255),
    senha VARCHAR(30)
);
CREATE TABLE atividades (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT,
    acao VARCHAR(255),
    data_hora TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (usuario_id) REFERENCES usuario(id) ON DELETE CASCADE
);
```

### Passo 2 — Clonar e executar no Tomcat
1. Clone o repositório:
   ```bash
   git clone https://github.com/vnz1nx/pagina-usuario-java-sql.git
   ```
2. Importe o projeto como **Dynamic Web Project** na sua IDE (as bibliotecas `h2-2.2.224.jar`, `jstl-1.2.jar` e `jstl-api-1.2.jar` já estão em `src/main/webapp/WEB-INF/lib/`).
3. Associe o projeto a um servidor **Apache Tomcat 9** e inicie o servidor.
4. Acesse no navegador `http://localhost:8080/<contexto-do-projeto>/login.jsp` (ou `index.jsp`).

### Estrutura do projeto
```text
src/main/java/
├── Conexao/           # ConnectionFactory e UsuarioRepositorio (JDBC)
├── InsercaoServlet/   # Servlets de login, CRUD, busca e histórico
└── Usuario/           # Entidades Usuario e Atividade
src/main/webapp/       # Páginas JSP, Bootstrap, web.xml e libs JAR
SQL.txt                # Script DDL das tabelas usuario e atividades
```

## Decisões Técnicas & Aprendizados

- **Integridade referencial no banco (`ON DELETE CASCADE`):** delegar a exclusão em cascata do histórico de atividades à chave estrangeira no banco relacional garante consistência mesmo fora da camada de aplicação.
- **JDBC puro com separação MVC (`Conexao/`, `InsercaoServlet/`, `Usuario/`):** construir o fluxo sem ORM/frameworks permitiu dominar o ciclo real de requisições HTTP em Servlets, gerenciamento de conexões e consultas SQL parametrizadas.
- **Higiene de repositório Java:** pasta `build/` (`.class` compilados) removida do versionamento e protegida via `.gitignore`.
