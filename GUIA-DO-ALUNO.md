# 📘 Guia do Aluno: Laboratório Portátil de Programação (Edição IntelliJ IDEA)

Este guia contém tudo o que você precisa saber para utilizar seu ambiente de desenvolvimento portátil em sala de aula e em casa, funcionando tanto no **Windows 11** quanto no **Linux Mint**, diretamente do seu pendrive.

---

## 1. Preparação do Pendrive

* **Capacidade recomendada:** Pendrive de **8 GB** ou superior.
* **Formatação recomendada:** **exFAT** ou **FAT32**.
* **Rótulo do pendrive (opcional):** `AULAS`.

> [!TIP]
> Os kits ficam organizados em pastas dedicadas no pendrive (ex: `kit-poo-java`, `kit-web`, `kit-poo-python`).

---

## 2. Como Abrir o Ambiente no Laboratório

Conecte o pendrive no computador, acesse a pasta da sua disciplina (ex: `kit-poo-java\`) e dê duplo clique:

| Sistema Operacional | O que fazer |
| :--- | :--- |
| **Windows 11** | Dê duplo clique em: `iniciar-windows.cmd` <br> *(Para Java, abrirá diretamente o **IntelliJ IDEA**!)* |
| **Linux Mint** | Dê duplo clique em: `laboratorio.desktop` <br> *(ou abra o terminal na pasta e execute `./iniciar-linux.sh`)* |

---

## 3. Onde Ficam seus Códigos?

Seus trabalhos ficam sempre dentro da pasta `projetos/` da respectiva disciplina:

* **POO com Java:** `kit-poo-java/projetos/` (`.java`)
* **Desenvolvimento Web:** `kit-web/projetos/` (`.php`, `.html`, `.css`, `.js`)
* **POO com Python:** `kit-poo-python/projetos/` (`.py`)

---

## 4. Banco de Dados (SQLite Integrado)

Seu laboratório utiliza **SQLite**, o que significa que o banco de dados é um arquivo único chamado **`banco.db`** dentro da pasta do seu projeto.
* Sem servidores ou serviços externos para iniciar.
* No Windows com IntelliJ, você pode conectar o `banco.db` na aba *Database* do IntelliJ ou visualizá-lo via SQLite Viewer / CLI.

---

## 5. Como Testar seu Primeiro Programa

### ☕ Java no IntelliJ IDEA (Windows)
1. Ao abrir o IntelliJ, o projeto `projetos` já estará carregado.
2. Abra `src/OlaMundo.java` na árvore de arquivos à esquerda.
3. Clique no botão ▶ verde ao lado do método `main` ou no canto superior direito da janela.

### 🌐 Web (PHP) no VS Code
1. Pressione `Ctrl + Shift + B` e escolha **"🌐 Iniciar Servidor Web PHP"**.
2. Abra seu navegador em: `http://127.0.0.1:8080/ola-mundo.php`.

---

## 6. Regra de Ouro ao Final da Aula

1. Salve seus arquivos e feche a IDE (IntelliJ ou VS Code).
2. **Ejetar com segurança:** Use a opção *"Remover hardware com segurança"* na bandeja do sistema antes de desconectar o pendrive.
