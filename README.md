<div align="center">

# 🔧 Sistema de Oficina Mecânica

**Aplicação web para clientes agendarem serviços e a oficina administrar agendamentos e funcionários**

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Jakarta EE](https://img.shields.io/badge/JSP_%26_Servlets-Jakarta_EE-1B6AC6?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Tomcat](https://img.shields.io/badge/Tomcat-11-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

[Sobre](#-sobre) • [Funcionalidades](#-funcionalidades) • [Como executar](#-como-executar) • [Banco de dados](#-banco-de-dados) • [English](#-english)

</div>

---

## 📖 Sobre

Projeto de um sistema para oficina mecânica (**Oficina Top Gear**), desenvolvido no **NetBeans** com **Java, JSP, Servlets e MySQL**. O cliente agenda um serviço sem precisar de conta, e a equipe da oficina entra no painel administrativo para acompanhar os agendamentos e cuidar do cadastro de funcionários.

## ✨ Funcionalidades

**👤 Cliente**
- Agendar um serviço informando nome, e-mail, veículo, data e horário
- Escolher entre troca de óleo, alinhamento, revisão geral e troca de pneus
- Receber a tela de confirmação do agendamento

**🛠️ Administração**
- Cadastro de usuário, login e logout
- Listar, editar e excluir agendamentos
- Cadastrar, editar e excluir funcionários (função, admissão, salário, carga horária e benefícios)
- Gráfico de barras com o total de funcionários e a soma dos salários

## 🧭 Como funciona

```mermaid
flowchart LR
    I([Página inicial]) --> A[Agendar serviço]
    I --> L[Login / Cadastro]
    A --> DB[(MySQL)]
    L --> P[Painel administrativo]
    P --> AG[Agendamentos]
    P --> F[Funcionários]
    AG <--> DB
    F <--> DB
```

## 🧰 Tecnologias

| Camada | Tecnologia |
|--------|------------|
| Interface | JSP, HTML, CSS, JavaScript e [Chart.js](https://www.chartjs.org/) |
| Back-end | Java 17 e Servlets (Jakarta EE) |
| Banco de dados | MySQL com JDBC (Connector/J 9.3.0) |
| Servidor | Apache Tomcat 11 |
| Build e IDE | Maven e NetBeans |

## 🚀 Como executar

**Pré-requisitos:** JDK 17 ou superior, MySQL, Apache Tomcat 11 e NetBeans (ou Maven).

**1. Clone o repositório**

```bash
git clone https://github.com/felipeantoniofox/Site-para-Oficina-Mec-nica-utilizando-Java-MySQL-HTML-NETBEANS-JSP..git oficina
cd oficina
```

**2. Crie o banco de dados**

Abra o arquivo `OFICINA.sql` no MySQL Workbench e execute. Ele cria o banco `oficina` e as tabelas.

**3. Extraia o projeto**

Extraia `OficinaMecanica (site).zip`. O arquivo `mysql-connector-j-9.3.0 e apache-tomcat-11.0.7.zip` traz o Tomcat e o driver usados no projeto.

**4. Configure a conexão**

Em `src/main/java/com/mycompany/oficinamecanica/Conexao.java`, informe o usuário e a senha do **seu** MySQL.

**5. Execute**

- **NetBeans:** abra a pasta `OficinaMecanica`, adicione o servidor Tomcat 11 e clique em **Run**.
- **Maven:** rode `mvn clean package`, copie o `.war` de `target/` para a pasta `webapps` do Tomcat com o nome `OficinaMecanica.war` e inicie o servidor.

Acesse `http://localhost:8080/OficinaMecanica/`. No primeiro uso, clique em **Cadastro** para criar o seu usuário.

## 💾 Banco de dados

| Tabela | Campos |
|--------|--------|
| `usuarios` | id, usuario, senha |
| `funcionarios` | id, nome, funcao, data_admissao, salario, carga_horaria_semanal, beneficios |
| `agendamentos` | id, cliente_nome, cliente_email, veiculo, servico, data_agendada, horario_agendado, status |

## 📂 Estrutura do projeto

```text
OficinaMecanica/
├── src/main/java/
│   ├── br/com/oficina/servlets/       # Login, agendamentos e funcionários
│   └── com/mycompany/oficinamecanica/ # Conexão com o banco
├── src/main/webapp/
│   ├── *.jsp / index.html             # Telas
│   ├── css/ · js/ · images/           # Estilos, scripts e imagens
│   └── WEB-INF/
└── pom.xml
```

## 🔭 Próximos passos

- [ ] Exigir login em todas as telas e ações administrativas
- [ ] Guardar as senhas com hash
- [ ] Ler as credenciais do banco fora do código
- [ ] Usar o campo `status` para acompanhar cada agendamento
- [ ] Impedir dois agendamentos no mesmo horário
- [ ] Adicionar capturas de tela a este README

## 🌎 English

<details>
<summary><b>Read in English</b></summary>

<br>

**Auto repair shop system** built with Java, JSP, Servlets and MySQL in NetBeans. Customers book a service without an account; the shop staff log in to manage appointments and employees.

**Features**

- Service booking with date and time
- User registration, login and logout
- List, edit and delete appointments
- Create, edit and delete employees
- Bar chart with employee count and total salaries

**Run it** (JDK 17+, MySQL, Tomcat 11): run `OFICINA.sql`, extract `OficinaMecanica (site).zip`, set your MySQL credentials in `Conexao.java`, then run the project from NetBeans and open `http://localhost:8080/OficinaMecanica/`.

</details>

---

<div align="center">

Publicado por [@felipeantoniofox](https://github.com/felipeantoniofox)

</div>
