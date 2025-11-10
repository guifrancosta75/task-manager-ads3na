# task-manager-ads3na
# TaskFlow - Gerenciador de Tarefas

Sistema simples de gerenciamento de tarefas desenvolvido para a disciplina **Software Engineering**, turma **ADS-3NA**.

O objetivo do projeto é permitir que o usuário crie, visualize, edite e exclua tarefas através de uma interface web simples e funcional.

---

## 👤 Autor
- **Nome:** Francisco Guilherme  
- **RA:** 128984  
- **Turma:** ADS-3NA  
- **Disciplina:** Software Engineering  

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia  | Descrição |
|------------|-----------|
| Python     | Linguagem principal do projeto |
| Flask      | Framework web para criação do servidor |
| SQLite     | Banco de dados local |
| SQLAlchemy | ORM para gerenciar as tabelas e consultas |
| Git + GitHub | Versionamento e armazenamento do código |
| GitHub Projects | Organização das tarefas usando Kanban |

---

## 🎯 Funcionalidades

✅ Criar nova tarefa  
✅ Listar tarefas  
✅ Editar tarefa existente  
✅ Excluir tarefa  
✅ Organização por prioridade e status  
✅ Interface simples e direta  

---

## 📦 Estrutura do Projeto
taskflow/
│
├── src/
│ ├── app.py # Arquivo principal da aplicação Flask
│ ├── models.py # Modelo da tabela Task (Banco de dados)
│ ├── forms.py # Formulário para criação/edição
│ ├── templates/ # HTML da interface
│ └── static/ # CSS / JS (se necessário)
│
├── requirements.txt # Bibliotecas necessárias
└── README.md # Documentação do projeto
## ▶️ Como Executar o Projeto

### 1. Criar ambiente virtual
```bash
python -m venv .venv
2. Ativar o ambiente virtual
Windows:

bash
Copiar código
.venv\Scripts\activate
3. Instalar dependências
bash
Copiar código
pip install -r requirements.txt
pip install Flask-SQLAlchemy
pip install Werkzeug==2.3.7
4. Rodar o servidor
bash
Copiar código
cd src
python app.py
5. Acessar no navegador:
cpp
Copiar código
http://127.0.0.1:5000
🗂️ Kanban do Projeto
Gestão visual do progresso disponível em:

🔗 https://github.com/guifrancosta75/taskflow/projects

