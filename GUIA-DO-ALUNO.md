# 📘 Guia do Aluno: Laboratório Portátil de Programação (Edição VS Code Portátil)

Este guia contém tudo o que você precisa saber para utilizar seu ambiente de desenvolvimento portátil em sala de aula e em casa, funcionando tanto no **Windows 11** quanto no **Linux Mint**, diretamente do seu pendrive.

---

## 1. Preparação do Pendrive

* **Capacidade recomendada:** Pendrive de **8 GB** ou superior.
* **Formatação recomendada:** **exFAT** ou **FAT32**.
* **Rótulo do pendrive (opcional):** `AULAS`.

> [!TIP]
> Os kits ficam organizados em pastas dedicadas no pendrive (ex: `kit-web`, `kit-poo-python`, `kit-poo-java`).

---

## 2. Como Abrir o Ambiente no Laboratório

Conecte o pendrive no computador, abra a pasta da sua disciplina (`kit-web\`, `kit-poo-python\` ou `kit-poo-java\`) e dê duplo clique:

| Sistema Operacional | O que fazer |
| :--- | :--- |
| **Windows 11** | Dê duplo clique em: `iniciar-windows.cmd` <br> *(Inicia o VS Code portátil embutido no pendrive)* |
| **Linux Mint** | Dê duplo clique em: `laboratorio.desktop` <br> *(ou abra o terminal na pasta e execute `./iniciar-linux.sh`)* |

O **Visual Studio Code** abrirá automaticamente já em **Português (Brasil)**, com o seu projeto carregado, compilador/interpretador configurado e o banco de dados pronto para uso a partir do pendrive. Você não precisa ter o VS Code instalado no computador do laboratório!

---

## 3. Onde Ficam seus Códigos?

Seus trabalhos ficam sempre dentro da pasta `projetos/` dentro da pasta do kit:

* **Desenvolvimento Web:** `kit-web/projetos/` (`.php`, `.html`, `.css`, `.js`)
* **POO com Python:** `kit-poo-python/projetos/` (`.py`)
* **POO com Java:** `kit-poo-java/projetos/` (`.java`)

---

## 4. Banco de Dados (SQLite Integrado)

Seu laboratório utiliza **SQLite**, o que significa que o banco de dados é um arquivo único chamado **`banco.db`** dentro da pasta do seu projeto.
* Sem servidores para ligar: não precisa iniciar serviços nem se preocupar com portas ocupadas.
* No VS Code, basta clicar no arquivo **`banco.db`** na barra lateral de arquivos para abrir o **SQLite Viewer** integrado.

---

## 5. Como Testar seu Primeiro Programa

### 🌐 Web (PHP)
1. Pressione `Ctrl + Shift + B` e selecione **"🌐 Iniciar Servidor Web PHP"**.
2. Abra seu navegador em: `http://127.0.0.1:8080/ola-mundo.php`.

### 🐍 Python (POO)
1. Abra o arquivo `projetos/ola-mundo.py`.
2. Pressione `F5` ou clique no botão Play.

### ☕ Java (POO)
1. Abra o arquivo `projetos/OlaMundo.java`.
2. Clique no botão **`Run`** que aparece logo acima do método `public static void main`.

---

## 6. Regra de Ouro ao Final da Aula

1. Salve todos os seus arquivos abertos no VS Code (`Ctrl + S`).
2. Feche o VS Code normalmente.
3. **Ejetar com segurança:** No Windows, clique em *"Remover hardware com segurança"* na bandeja do sistema antes de puxar o pendrive.
