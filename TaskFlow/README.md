# TaskFlow

Sistema de gerenciamento de tarefas desenvolvido para a **TechFlow Solutions**, uma empresa fictícia do setor de logística.

O projeto foi desenvolvido como parte da disciplina de **[nome da disciplina]**, com o objetivo de aplicar conceitos de Engenharia de Software, desenvolvimento web, metodologia ágil, controle de versão e testes automatizados.

## 📋 Sobre o projeto

O **TaskFlow** permite que uma equipe organize e acompanhe suas tarefas de forma simples, centralizando informações como título, descrição, prioridade e status.

A aplicação possui uma interface web desenvolvida com **Flask e Python**, com persistência dos dados em arquivo JSON.

### Funcionalidades

- Criar novas tarefas;
- Visualizar tarefas cadastradas;
- Editar tarefas;
- Excluir tarefas;
- Alterar o status das tarefas;
- Definir prioridade;
- Filtrar tarefas por status;
- Filtrar tarefas por prioridade;
- Armazenar os dados das tarefas em arquivo JSON.

## 🛠️ Tecnologias utilizadas

- **Python**
- **Flask**
- **HTML/CSS**
- **JSON**
- **Pytest**
- **Git e GitHub**
- **GitHub Actions**
- **GitHub Projects**

## 📁 Estrutura do projeto

```text
TaskFlow/
├── src/
│   └── app.py
├── tests/
│   └── test_app.py
├── templates/
│   └── index.html
├── docs/
│   └── diagramas/
├── .github/
│   └── workflows/
│       └── main.yml
├── requirements.txt
└── README.md
```

## ▶️ Como executar

### 1. Clonar o repositório

```bash
git clone [URL_DO_REPOSITÓRIO]
cd TaskFlow
```

### 2. Criar e ativar o ambiente virtual

No Windows:

```bash
python -m venv .venv
```

```bash
.\.venv\Scripts\Activate.ps1
```

No Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 4. Executar a aplicação

```bash
python src/app.py
```

Depois, acessar no navegador:

```text
http://127.0.0.1:5000
```

## 🧪 Testes automatizados

O projeto utiliza **Pytest** para realização dos testes automatizados.

Para executar:

```bash
python -m pytest -v
```

Os testes estão localizados em:

```text
tests/test_app.py
```

## ⚙️ Integração Contínua

O projeto utiliza **GitHub Actions** para automatizar a execução dos testes.

A cada atualização do repositório, o workflow instala as dependências e executa a suíte de testes, permitindo verificar se as alterações mantiveram o funcionamento esperado da aplicação.

O workflow está localizado em:

```text
.github/workflows/main.yml
```

## 📌 Metodologia Ágil

O desenvolvimento foi organizado utilizando **Kanban**, por meio do GitHub Projects.

As atividades foram distribuídas entre os estados:

- **To Do** — atividades planejadas;
- **In Progress** — atividades em desenvolvimento;
- **Done** — atividades concluídas.

O quadro permitiu acompanhar o progresso das tarefas e organizar as etapas de desenvolvimento.

## 📐 Modelagem do sistema

Antes e durante o desenvolvimento, foram utilizados diagramas UML para representar a estrutura e o funcionamento do sistema.

### Diagrama de Caso de Uso

O diagrama representa as principais interações do usuário com o TaskFlow, incluindo criação, consulta, edição, exclusão, alteração de status e filtragem de tarefas.

![Diagrama de Caso de Uso](docs/diagrama-caso-de-uso.png)

### Diagrama de Classes

O diagrama representa a organização estrutural do sistema, incluindo as classes responsáveis pelas tarefas, persistência dos dados e gerenciamento da aplicação.

![Diagrama de Classes](docs/diagrama-classes.png)

## 🔄 Mudança de escopo

Durante o desenvolvimento, o escopo inicial do projeto foi ampliado com a inclusão de **filtros por status e prioridade**.

A alteração foi realizada para facilitar a localização e organização das tarefas, permitindo que o usuário visualize apenas as tarefas que correspondem aos critérios selecionados.

A mudança foi incorporada ao sistema mantendo as funcionalidades originalmente previstas.

## 📊 Controle de versão

O desenvolvimento foi realizado utilizando **Git e GitHub**, permitindo acompanhar a evolução do projeto por meio do histórico de commits.

O repositório também concentra o código-fonte, documentação, testes e configurações de integração contínua.

## 📂 Documentação

Os diagramas utilizados na modelagem do sistema estão disponíveis na pasta:

```text
docs/
```

O relatório teórico apresenta o detalhamento do projeto, metodologia utilizada, modelagem, mudança de escopo, testes e processo de desenvolvimento.

## 🚀 Possíveis melhorias futuras

Como possíveis evoluções para o TaskFlow, podem ser consideradas:

- utilização de banco de dados em substituição ao arquivo JSON;
- sistema de autenticação de usuários;
- atribuição de tarefas a diferentes membros da equipe;
- histórico de alterações;
- melhorias na interface;
- diferentes níveis de permissão para usuários.

## 👩‍💻 Projeto acadêmico

Projeto desenvolvido para fins acadêmicos como aplicação prática de conceitos de desenvolvimento de software, metodologia ágil, modelagem UML, testes automatizados, integração contínua e controle de versão.

**TaskFlow — organização de tarefas de forma simples e eficiente.**
