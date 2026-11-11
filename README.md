# Laboratórios Portáteis Universais (Edição Completa com VS Code Portátil Embutido + SQLite 3)

Kits modulares e universais para aulas práticas de **Desenvolvimento Web** (PHP 8.5) e **Programação Orientada a Objetos** (Python 3.13 e Java 25 Adoptium), integrados com **SQLite 3**, Git e **Visual Studio Code 100% Portátil Embutido** dentro do pendrive.

Projetados para rodar a partir do **mesmo pendrive** tanto em computadores com **Windows 11 x64** quanto com **Linux Mint 21/22 x64**, sem necessidade de reiniciar a máquina e sem transferências manuais de arquivos:
* 🟢 **100% Autônomo:** O Visual Studio Code está embutido no pendrive (`tools/windows-x64/vscode/`). **Não requer que o computador do laboratório tenha o VS Code instalado.**
* 🟢 **Zero Configuração & Zero Admin:** Funciona sem privilégios de administrador.
* 🟢 **Zero Conflito de Portas:** O SQLite 3 elimina 100% dos erros de serviços e portas de rede ocupadas (`3306`/`3307`).
* 🟢 **Interoperabilidade Total:** Modificações no banco de dados (`banco.db`), arquivos e extensões feitas no Windows são lidas instantaneamente no Linux e vice-versa.
* 🟢 **Pendrive Limpo e Organizado:** Gravação automática em subpastas dedicadas (`kit-web`, `kit-poo-python`, `kit-poo-java`).
* 🟢 **100% Offline:** Sem dependência de internet, Docker ou WSL.

---

## 🧭 Mapa de Branches do Repositório

Este repositório está organizado em branches modulares para atender a diferentes necessidades pedagógicas:

| Branch | Editor / IDE | Banco de Dados | Linguagens | Perfil de Uso |
| :--- | :--- | :---: | :--- | :--- |
| **`main`** | VS Code da Máquina | *Nenhum* | PHP 8.5, Java 25 | **Edição Leve Oficial:** Sem banco de dados, ultra leve, foco em lógica e POO pura |
| **`feature/vscode-sem-banco`** | VS Code da Máquina | *Nenhum* | PHP 8.5, Java 25 | Espelho da `main` para referência |
| **`feature/vscode-da-maquina`** | VS Code da Máquina | SQLite 3 | PHP 8.5, Python 3.13, Java 25 | VS Code do sistema com SQLite 3 integrado |
| **`feature/intellij-java-windows`** | IntelliJ (Win) / VS Code (Lin) | SQLite 3 | PHP 8.5, Python 3.13, Java 25 | IntelliJ IDEA Community portátil no Windows para Java + SQLite 3 |
| **`feature/vscode-portatil`** *(atual)* | VS Code Embutido no Pendrive | SQLite 3 | PHP 8.5, Python 3.13, Java 25 | **Autonomia Total:** Não exige VS Code instalado no computador hospedeiro |

---

## 1. Kits Universais Disponíveis nesta Branch

Cada kit é especializado por disciplina e contém os binários de **ambos os sistemas operacionais** compartilhando uma única pasta `projetos/` e o mesmo `banco.db`:

| Kit Universal | Ferramentas Integradas (Win + Linux) | Foco Pedagógico | Tamanho Extraído | Tamanho do Pacote (.zip) |
| :--- | :--- | :--- | :---: | :---: |
| **`kit-web`** | VS Code Portátil + PHP 8.5 (Win) / FrankenPHP (Lin), Composer, SQLite 3, Git, SQLite Viewer | Aulas de Web, páginas dinâmicas e persistência com PDO SQLite | ~3,4 GB | ~1,2 GB |
| **`kit-poo-python`** | VS Code Portátil + CPython 3.13, pip, SQLite nativo, Git, Pylance + Debugpy + SQLite Viewer | Aulas de POO em Python e persistência com `sqlite3` | ~3,4 GB | ~1,2 GB |
| **`kit-poo-java`** | VS Code Portátil + Adoptium JDK 25 Hotspot, driver SQLite JDBC, Git, Java Extension Pack + SQLite Viewer | Aulas de POO em Java e conexão JDBC | ~3,8 GB | ~1,5 GB |

> [!NOTE]
> * **VS Code Embutido:** O executável portátil do VS Code fica em `tools/windows-x64/vscode/`. Ao iniciar `iniciar-windows.cmd`, o editor abre com perfil de dados e extensões 100% isolados no pendrive.
> * **Extensões Pedagógicas Incluídas:** *Error Lens*, *Indent Rainbow*, *Better Comments*, *Path Intellisense*, *Auto Rename Tag*, *SQLite Viewer* e *Language Pack em Português*.
> * **Ambiente Focado e Sem Distrações:** Assistentes de IA vêm **desabilitados por padrão** (`chat.disableAIFeatures: true`), preservando a autonomia no aprendizado do código.
> * Cada kit universal extraído deixa mais de **4 GB livres** em qualquer pendrive padrão de 8 GB.

---

## 2. Como Usar o Kit (Aluno)

Consulte o [Guia Completo do Aluno](GUIA-DO-ALUNO.md) para imprimir ou compartilhar no portal de aulas.

1. Conecte o pendrive no computador e abra a pasta do kit da sua disciplina (`kit-web\`, `kit-poo-python\` ou `kit-poo-java\`).
2. Dê duplo clique no inicializador correspondente ao sistema:
   * **No Windows:** Abra `iniciar-windows.cmd` *(inicia o VS Code portátil embutido)*
   * **No Linux Mint:** Abra `laboratorio.desktop` *(ou abra o terminal na pasta e execute `./iniciar-linux.sh`)*
3. O VS Code abrirá imediatamente em Português, com o projeto da disciplina carregado, extensões prontas e banco de dados acessível.

### Banco de Dados (SQLite Integrado)
* O banco de dados é um arquivo único chamado **`banco.db`** dentro da pasta do projeto.
* Basta clicar no arquivo **`banco.db`** na barra lateral para abrir o **SQLite Viewer** integrado.

### Testando Códigos de Exemplo
* **Web (PHP):** Pressione `Ctrl+Shift+B` e escolha **"🌐 Iniciar Servidor Web PHP"**. Acesse `http://127.0.0.1:8080/ola-mundo.php`.
* **Python:** Abra `projetos/ola-mundo.py` e execute com `F5` ou pelo botão Play.
* **Java:** Abra `projetos/OlaMundo.java` e clique no botão `Run` acima de `main`.

---

## 3. Gerar os Pacotes Universais (Professor)

O script [`preparar.py`](file:///Users/adalberto/ambiente_de_desenvolvimento_portatil/preparar.py) automatiza a montagem dos kits universais:

```sh
# Montar e compactar os kits em dist/
python3 preparar.py tudo
```

---

## 4. Gravar o Kit Diretamente no Pendrive

O utilitário [`gravar_pendrive.py`](file:///Users/adalberto/ambiente_de_desenvolvimento_portatil/gravar_pendrive.py) grava os pacotes em alta velocidade:

```sh
# Modo interativo (detecta pendrives, exibe opções e barra de progresso)
python3 gravar_pendrive.py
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
