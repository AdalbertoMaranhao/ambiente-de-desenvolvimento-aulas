# Laboratórios Portáteis Universais (Edição VS Code da Máquina com SQLite 3)

Kits modulares e universais para aulas práticas de **Desenvolvimento Web** (PHP 8.5) e **Programação Orientada a Objetos** (Python 3.13 e Java 25 Adoptium), integrados com **SQLite 3**, Git e o **Visual Studio Code** da máquina hospedeira com extensões e SQLite Viewer offline portáteis no pendrive.

Projetados para rodar a partir do **mesmo pendrive** tanto em computadores com **Windows 11 x64** quanto com **Linux Mint 21/22 x64**, sem necessidade de reiniciar a máquina e sem transferências manuais de arquivos:
* 🟢 **Zero Configuração & Zero Admin:** Funciona sem privilégios de administrador.
* 🟢 **VS Code da Máquina com Extensões Portáteis:** Utiliza o executável do Visual Studio Code instalado no computador hospedeiro, isolando configurações e extensões no pendrive (`tools/extensions`).
* 🟢 **Zero Conflito de Portas:** O SQLite elimina 100% dos erros de serviços e portas de rede ocupadas (`3306`/`3307`).
* 🟢 **Interoperabilidade Total:** Modificações no banco de dados (`banco.db`) feitas no Windows são lidas instantaneamente no Linux e vice-versa.
* 🟢 **Pendrive Limpo e Organizado:** Gravação automática em subpastas dedicadas (`kit-web`, `kit-poo-python`, `kit-poo-java`).
* 🟢 **100% Offline:** Sem dependência de internet, Docker ou WSL.

---

## 🧭 Mapa de Branches do Repositório

Este repositório está organizado em branches modulares para atender a diferentes necessidades pedagógicas:

| Branch | Editor / IDE | Banco de Dados | Linguagens | Perfil de Uso |
| :--- | :--- | :---: | :--- | :--- |
| **`main`** | VS Code da Máquina | *Nenhum* | PHP 8.5, Java 25 | **Edição Leve Oficial:** Sem banco de dados, ultra leve, foco em lógica e POO pura |
| **`feature/vscode-sem-banco`** | VS Code da Máquina | *Nenhum* | PHP 8.5, Java 25 | Espelho da `main` para referência |
| **`feature/vscode-da-maquina`** *(atual)* | VS Code da Máquina | SQLite 3 | PHP 8.5, Python 3.13, Java 25 | Para aulas práticas com persistência SQL via SQLite sem servidor externo |
| **`feature/intellij-java-windows`** | IntelliJ (Win) / VS Code (Lin) | SQLite 3 | PHP 8.5, Java 25 | Para turmas que utilizam a IDE IntelliJ IDEA Community no Windows |
| **`feature/vscode-portatil`** | VS Code Embutido no Pendrive | SQLite 3 | PHP 8.5, Python 3.13, Java 25 | Ambiente 100% independente (não exige VS Code instalado na máquina) |

---

## 1. Kits Universais Disponíveis nesta Branch

Cada kit é especializado por disciplina e contém os binários de **ambos os sistemas operacionais** compartilhando uma única pasta `projetos/` e o mesmo `banco.db`:

| Kit Universal | Ferramentas Integradas (Win + Linux) | Foco Pedagógico | Tamanho Extraído | Tamanho do Pacote (.zip) |
| :--- | :--- | :--- | :---: | :---: |
| **`kit-web`** | PHP 8.5 (Win) / FrankenPHP (Lin), Composer, SQLite 3, Git, Extensões Pedagógicas + SQLite Viewer | Aulas de Web, páginas dinâmicas e persistência com PDO SQLite | ~2,1 GB | ~850 MB |
| **`kit-poo-python`** | CPython 3.13, pip, SQLite nativo, Git, Pylance + Debugpy + Extensões Pedagógicas + SQLite Viewer | Aulas de POO em Python e persistência com `sqlite3` | ~2,2 GB | ~890 MB |
| **`kit-poo-java`** | Adoptium JDK 25 Hotspot, driver SQLite JDBC, Git, Java Extension Pack + Extensões Pedagógicas + SQLite Viewer | Aulas de POO em Java e conexão JDBC com SQLite | ~2,5 GB | ~1,1 GB |

> [!NOTE]
> * **Extensões Pedagógicas Incluídas:** *Error Lens* (diagnóstico inline imediato), *Indent Rainbow* (identação visual colorida), *Better Comments* (categorização visual de anotações), *Path Intellisense* (autocompletar caminhos de arquivos), *Auto Rename Tag* (fechamento automático de tags HTML/XML), *SQLite Viewer* (inspeção visual de tabelas) e *Language Pack em Português (Brasil)*.
> * **Ambiente Focado e Sem Distrações:** Assistentes de IA (Copilot, Chat IA e sugestões inline automáticas) vêm **desabilitados por padrão** (`chat.disableAIFeatures: true`), preservando a autonomia de aprendizado dos alunos.
> * Cada kit universal extraído deixa mais de **5 GB livres** em qualquer pendrive padrão de 8 GB.

---

## 2. Como Usar o Kit (Aluno)

Consulte o [Guia Completo do Aluno](GUIA-DO-ALUNO.md) para imprimir ou compartilhar no portal de aulas.

1. Conecte o pendrive no computador e abra a pasta do kit desejado (`kit-web\`, `kit-poo-python\` ou `kit-poo-java\`).
2. Dê duplo clique no inicializador correspondente ao sistema:
   * **No Windows:** Abra `iniciar-windows.cmd`
   * **No Linux Mint:** Abra `laboratorio.desktop` *(ou abra o terminal na pasta e execute `./iniciar-linux.sh`)*
3. O VS Code da máquina abrirá automaticamente já em Português, com o projeto da disciplina carregado, as extensões prontas e o banco de dados acessível.

### Banco de Dados (SQLite Integrado)
* O banco de dados é um arquivo único chamado **`banco.db`** dentro da pasta do projeto.
* Já vem com tabela `alunos` e registros de teste.
* No VS Code, basta clicar no arquivo **`banco.db`** na barra lateral para abrir o **SQLite Viewer** integrado e visualizar tabelas e consultas SQL sem instalar nada.

### Testando Códigos de Exemplo
* **Web (PHP):** Pressione `Ctrl+Shift+B` (ou `Terminal -> Run Task`) e escolha **"🌐 Iniciar Servidor Web PHP"**. Acesse `http://127.0.0.1:8080/ola-mundo.php`.
* **Python:** Abra `projetos/ola-mundo.py` e execute com `F5` ou pelo botão Play.
* **Java:** Abra `projetos/OlaMundo.java` e clique no botão `Run` acima de `main`.

---

## 3. Gerar os Pacotes Universais (Professor)

O script [`preparar.py`](file:///Users/adalberto/ambiente_de_desenvolvimento_portatil/preparar.py) automatiza a montagem dos kits universais:

```sh
# Montar e compactar os kits em dist/
python3 preparar.py tudo

# Ou por etapas:
python3 preparar.py montar
python3 preparar.py zip
```

---

## 4. Gravar o Kit Diretamente no Pendrive

O utilitário [`gravar_pendrive.py`](file:///Users/adalberto/ambiente_de_desenvolvimento_portatil/gravar_pendrive.py) (ou atalhos [`Gravar-Pendrive.cmd`](file:///Users/adalberto/ambiente_de_desenvolvimento_portatil/Gravar-Pendrive.cmd) e [`gravar-pendrive.sh`](file:///Users/adalberto/ambiente_de_desenvolvimento_portatil/gravar-pendrive.sh)) grava os pacotes em alta velocidade:

```sh
# Modo interativo (detecta pendrives, exibe opções e barra de progresso)
python3 gravar_pendrive.py

# Gravação direta especificando parâmetros
python3 gravar_pendrive.py --kit web --destino /Volumes/MEUPENDRIVE
# No Windows: python gravar_pendrive.py --kit web --destino E:\
```

* **Barra de Progresso Visual:** Em tempo real com blocos Unicode `█░`.
* **Gravação em Subpasta:** Grava em pasta dedicada (`E:\kit-web\`, etc.) e gera `LEIA-ME.txt` na raiz.
* **Formatação exFAT 128 KB:** Opção de formatação rápida de alta velocidade com trava de segurança (`FORMATAR`).

---

## 5. Validação e Testes Automatizados

```sh
# No Linux ou macOS:
./testar.sh

# No Windows:
testar.cmd
```
