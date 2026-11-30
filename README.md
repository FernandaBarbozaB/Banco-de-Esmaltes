# Banco de Esmaltes

Sistema desktop desenvolvido em **Python** para gerenciamento e catalogação de uma coleção de esmaltes, utilizando interface gráfica com **Tkinter** e persistência de dados local com **SQLite**.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3**
* **SQLite3** (banco de dados relacional embutido — arquivo `esmaltes.db`)
* **Tkinter / ttk** (interface gráfica nativa do Python)

---

## 🗄️ Estrutura do Banco de Dados

O sistema armazena as informações localmente no arquivo **`esmaltes.db`**

### Tabela: `esmaltes`
Responsável por registrar os itens da coleção.

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | `INTEGER` | Identificador único do registro (Chave Primária / Auto-incremento) |
| `nome` | `TEXT` | Nome comercial do esmalte (ex: *Pitaya*) |
| `cor` | `TEXT` | Tonalidade ou cor predominante |
| `marca` | `TEXT` | Fabricante ou marca do produto |

*(Nota: Caso existam colunas extras na sua tabela, como acabamento ou quantidade, basta adicioná-las na tabela acima.)*

### Funcionamento da Integração
A comunicação com o banco é feita diretamente pela biblioteca `sqlite3`:
1. **Conexão:** Realizada via `sqlite3.connect("esmaltes.db")`.
2. **Inserção de Dados:** Utiliza queries parametrizadas (`INSERT INTO esmaltes (nome, cor, marca) VALUES (?, ?, ?)`) para garantir a integridade e evitar falhas na gravação.
3. **Atualização em Tempo Real:** A interface gráfica consulta o banco e atualiza automaticamente a tabela visual (`ttk.Treeview`) sempre que um novo esmalte é cadastrado, editado ou removido.

---

## 📂 Estrutura do Projeto

* `esmaltes.db` — Arquivo do banco de dados SQLite.
* `interface.py` — Aplicação principal com interface gráfica em Tkinter (paleta personalizada em tons de rosa).
* `banco.py` — Script de conexão e inserção direta de registros no banco via terminal.
* `cadastrar.py` / `interacao.py` / `programa.py` / `teste.py` — Módulos auxiliares e testes de lógica/interação do sistema.

---

## 🖼️ Demonstração do Sistema

### 1. Interface Inicial
Tela principal do sistema de gerenciamento de esmaltes.
![Interface Inicial](./interface)

### 2. Teste de Cadastro
Preenchimento dos campos para inclusão de um novo item no banco de dados.
![Teste de Cadastro](./teste%20de%20cadastro)

### 3. Teste de Registro ("Pitaya")
Exemplo prático de inserção e validação do esmalte *Pitaya* no sistema.
![Teste Pitaya](./teste%20pitaya)

### 4. Interface Completa
Visualização do sistema em funcionamento com os dados devidamente listados e atualizados na tabela.
![Interface Completa](./interface%20completa)

---
