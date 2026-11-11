# Laboratórios Portáteis Universais (Edição IntelliJ IDEA no Windows para Java + SQLite 3)

Kits modulares e universais para aulas práticas de **Desenvolvimento Web** (PHP 8.5) e **Programação Orientada a Objetos** (Java 25 Adoptium e Python 3.13), integrados com **SQLite 3** e configurados para utilizar o **IntelliJ IDEA Community** portátil no Windows para o Kit Java, e o **Visual Studio Code** no Linux e nas demais disciplinas.

Projetados para rodar a partir do **mesmo pendrive** tanto em computadores com **Windows 11 x64** quanto com **Linux Mint 21/22 x64**, sem necessidade de reiniciar a máquina e sem transferências manuais de arquivos:
* 🟢 **Zero Configuração & Zero Admin:** Funciona sem privilégios de administrador.
* 🟢 **IntelliJ IDEA Community Embutido:** No Windows, o kit Java abre diretamente o ambiente profissional IntelliJ IDEA Community portátil, com JDK 25 e projeto já indexados.
* 🟢 **VS Code da Máquina:** Para Desenvolvimento Web, Python e no Linux Mint, utiliza o VS Code com extensões pedagógicas portáteis.
* 🟢 **Zero Conflito de Portas:** O SQLite 3 elimina 100% dos erros de portas de rede ocupadas (`3306`/`3307`).
* 🟢 **Pendrive Limpo e Organizado:** Gravação automática em subpastas dedicadas (`kit-web`, `kit-poo-java`, `kit-poo-python`).
* 🟢 **100% Offline:** Sem dependência de internet, Docker ou WSL.

---

## 🧭 Mapa de Branches do Repositório

Este repositório está organizado em branches modulares para atender a diferentes necessidades pedagógicas:

| Branch | Editor / IDE | Banco de Dados | Linguagens | Perfil de Uso |
| :--- | :--- | :---: | :--- | :--- |
| **`main`** | VS Code da Máquina | *Nenhum* | PHP 8.5, Java 25 | **Edição Leve Oficial:** Sem banco de dados, ultra leve, foco em lógica e POO pura |
| **`feature/vscode-sem-banco`** | VS Code da Máquina | *Nenhum* | PHP 8.5, Java 25 | Espelho da `main` para referência |
| **`feature/vscode-da-maquina`** | VS Code da Máquina | SQLite 3 | PHP 8.5, Python 3.13, Java 25 | VS Code do sistema com SQLite 3 integrado |
| **`feature/intellij-java-windows`** *(atual)* | IntelliJ (Win) / VS Code (Lin) | SQLite 3 | PHP 8.5, Python 3.13, Java 25 | Para turmas de POO Java que exigem a IDE IntelliJ IDEA Community no Windows |
| **`feature/vscode-portatil`** | VS Code Embutido no Pendrive | SQLite 3 | PHP 8.5, Python 3.13, Java 25 | Ambiente 100% independente (não exige VS Code instalado na máquina) |

---

## 1. Kits Universais Disponíveis nesta Branch

Cada kit é especializado por disciplina e contém os binários de **ambos os sistemas operacionais** compartilhando uma única pasta `projetos/` e o mesmo `banco.db`:

| Kit Universal | Ferramentas Integradas (Win + Linux) | Foco Pedagógico | Tamanho Extraído | Tamanho do Pacote (.zip) |
| :--- | :--- | :--- | :---: | :---: |
| **`kit-web`** | PHP 8.5 (Win) / FrankenPHP (Lin), Composer, SQLite 3, Git, VS Code + SQLite Viewer | Aulas de Web, páginas dinâmicas e persistência com PDO SQLite | ~2,1 GB | ~850 MB |
| **`kit-poo-java`** | **IntelliJ IDEA Community** (Win) + Adoptium JDK 25 + JDBC SQLite + VS Code (Lin) | Aulas de POO em Java em IDE profissional IntelliJ | ~4,2 GB | ~1,7 GB |
| **`kit-poo-python`** | CPython 3.13, pip, SQLite nativo, Git, VS Code + Pylance + SQLite Viewer | Aulas de POO em Python e persistência com `sqlite3` | ~2,2 GB | ~890 MB |

> [!NOTE]
> * **IntelliJ IDEA Portátil (Windows):** Localizado em `tools/windows-x64/intellij-idea/`, o executável é iniciado automaticamente ao executar `iniciar-windows.cmd` na pasta `kit-poo-java\`.
> * **Ambiente Focado e Sem Distrações:** Assistentes de IA vêm **desabilitados por padrão**, preservando a autonomia no aprendizado do código.

---

## 2. Como Usar o Kit (Aluno)

Consulte o [Guia Completo do Aluno](GUIA-DO-ALUNO.md) para orientações detalhadas.

1. Conecte o pendrive no computador e abra a pasta do kit da sua disciplina:
   * **Java:** Abra a pasta `kit-poo-java\`
   * **Web:** Abra a pasta `kit-web\`
   * **Python:** Abra a pasta `kit-poo-python\`
2. Dê duplo clique no inicializador correspondente ao sistema:
   * **No Windows:** Abra `iniciar-windows.cmd`
     *(No kit Java, isso iniciará diretamente o **IntelliJ IDEA Community**)*
   * **No Linux Mint:** Abra `laboratorio.desktop` *(ou abra o terminal na pasta e execute `./iniciar-linux.sh`)*

### Banco de Dados (SQLite Integrado)
* O banco de dados é um arquivo único chamado **`banco.db`** dentro da pasta do projeto.
* Já vem com tabela `alunos` e registros de teste para consultas imediatas.

---

## 3. Gerar os Pacotes Universais (Professor)

O script [`preparar.py`](file:///Users/adalberto/ambiente_de_desenvolvimento_portatil/preparar.py) automatiza a montagem dos kits:

```sh
# Montar e compactar os kits em dist/
python3 preparar.py tudo
```

---

## 4. Gravar o Kit Diretamente no Pendrive

O utilitário [`gravar_pendrive.py`](file:///Users/adalberto/ambiente_de_desenvolvimento_portatil/gravar_pendrive.py) grava os pacotes em alta velocidade:

```sh
# Modo interativo com barra de progresso
python3 gravar_pendrive.py
```

* **Barra de Progresso Visual:** Em tempo real com blocos Unicode `█░`.
* **Gravação em Subpasta:** Grava em pasta dedicada (`E:\kit-poo-java\`, etc.) e gera `LEIA-ME.txt` na raiz.
* **Formatação exFAT 128 KB:** Diagnóstico e formatação rápida de alta velocidade com confirmação segura (`FORMATAR`).

---

## 5. Validação e Testes Automatizados

```sh
./testar.sh   # No Linux ou macOS
testar.cmd    # No Windows
```
