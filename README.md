# Banco de Esmaltes

Sistema desktop desenvolvido em **Python** para gerenciamento e catalogação de uma coleção de esmaltes, utilizando interface gráfica com **Tkinter** e persistência de dados local com **SQLite**.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3**[cite: 2, 3]
* **SQLite3** (banco de dados relacional embutido — arquivo `esmaltes.db`)[cite: 1, 2, 3]
* **Tkinter / ttk** (interface gráfica nativa do Python)[cite: 3]

---

## 🗄️ Estrutura do Banco de Dados

O sistema armazena as informações localmente no arquivo **`esmaltes.db`**[cite: 1, 2, 3]. 

### Tabela: `esmaltes`
Responsável por registrar os itens da coleção[cite: 2].

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | `INTEGER` | Identificador único do registro (Chave Primária / Auto-incremento) |
| `nome` | `TEXT` | Nome comercial do esmalte (ex: *Pitaya*)[cite: 1, 2] |
| `cor` | `TEXT` | Tonalidade ou cor predominante[cite: 2] |
| `marca` | `TEXT` | Fabricante ou marca do produto[cite: 2] |

*(Nota: Caso existam colunas extras na sua tabela, como acabamento ou quantidade, basta adicioná-las na tabela acima.)*

### Funcionamento da Integração
A comunicação com o banco é feita diretamente pela biblioteca `sqlite3`[cite: 2, 3]:
1. **Conexão:** Realizada via `sqlite3.connect("esmaltes.db")`[cite: 2, 3].
2. **Inserção de Dados:** Utiliza queries parametrizadas (`INSERT INTO esmaltes (nome, cor, marca) VALUES (?, ?, ?)`) para garantir a integridade e evitar falhas na gravação[cite: 2].
3. **Atualização em Tempo Real:** A interface gráfica consulta o banco e atualiza automaticamente a tabela visual (`ttk.Treeview`) sempre que um novo esmalte é cadastrado, editado ou removido[cite: 3].

---

## 📂 Estrutura do Projeto

* `esmaltes.db` — Arquivo do banco de dados SQLite[cite: 1, 2, 3].
* `interface.py` — Aplicação principal com interface gráfica em Tkinter (paleta personalizada em tons de rosa)[cite: 1, 3].
* `banco.py` — Script de conexão e inserção direta de registros no banco via terminal[cite: 1, 2].
* `cadastrar.py` / `interacao.py` / `programa.py` / `teste.py` — Módulos auxiliares e testes de lógica/interação do sistema[cite: 1].

---

## 🖼️ Demonstração do Sistema

### 1. Interface Inicial
Tela principal do sistema de gerenciamento de esmaltes[cite: 1, 3].
![Interface Inicial](./interface)

### 2. Teste de Cadastro
Preenchimento dos campos para inclusão de um novo item no banco de dados[cite: 1, 2].
![Teste de Cadastro](./teste%20de%20cadastro)

### 3. Teste de Registro ("Pitaya")
Exemplo prático de inserção e validação do esmalte *Pitaya* no sistema[cite: 1].
![Teste Pitaya](./teste%20pitaya)

### 4. Interface Completa
Visualização do sistema em funcionamento com os dados devidamente listados e atualizados na tabela[cite: 1, 3].
![Interface Completa](./interface%20completa)

---
