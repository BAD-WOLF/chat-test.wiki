# Bem-vindo ao chat-test Wiki!

## Instruções para Configurar o Projeto CHAT-TEST

1. **Clone o Projeto:**
   Clone o repositório do projeto para a sua máquina.

2. **Instale as Dependências:**
   Execute o seguinte comando na pasta raiz do projeto para instalar o composer e baixar as dependências usando o Composer:
```shell
sudo apt install composer -y
composer install
```

3. **SGBD mysql:**
   Certifique-se de que o SGBD esteja configurado corretamente em sua máquina antes de executar os `scripts SQL`, caso não estiver instalado:
```shell
sudo apt install mariadb-server -y
```

4. **Configuração do Banco de Dados:**
Navegue até a pasta [methods/sqls](https://github.com/BAD-WOLF/chat-test/tree/master/methods/sqls) no repositório do projeto. Você encontrará dois arquivos SQL:

- [table_login_chat.sql](https://github.com/BAD-WOLF/chat-test/blob/feature/websockets/methods/sqls/table_login_chat.sql): Este arquivo contém a estrutura SQL da tabela de login.
- [table_msg.sql](https://github.com/BAD-WOLF/chat-test/blob/feature/websockets/methods/sqls/table_msg.sql): Este arquivo contém a estrutura SQL da tabela de mensagens.

5. **Configurando o Banco de Dados:**
Como ainda não há funcionalidade para aplicar o SQL automaticamente, você pode escolher uma das seguintes opções:

- Copiar o conteúdo de cada arquivo SQL e colá-lo em um Sistema de Gerenciamento de Banco de Dados (SGBD) no terminal.
- Utilizar uma extensão do Visual Studio Code, como [formulahendry.vscode-mysql](https://marketplace.visualstudio.com/items?itemName=formulahendry.vscode-mysql).

6. **Usando a Extensão no Visual Studio Code (opcional):**
- Instale a extensão [formulahendry.vscode-mysql](https://marketplace.visualstudio.com/items?itemName=formulahendry.vscode-mysql).
- Abra os arquivos SQL ([table_login_chat.sql](https://github.com/BAD-WOLF/chat-test/blob/feature/websockets/methods/sqls/table_login_chat.sql) e [table_msg.sql](https://github.com/BAD-WOLF/chat-test/blob/feature/websockets/methods/sqls/table_msg.sql)) no Visual Studio Code.
- Clique com o botão direito do mouse em cada código SQL e escolha a opção para executar os scripts SQL no banco de dados.

Com essas etapas, você deverá configurar o banco de dados necessário para o projeto.