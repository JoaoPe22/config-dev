### Para instalar o PostgreSQL no Ubuntu com uma interface gráfica (provavelmente pgAdmin), siga estes passos simples no terminal. O processo usa o repositório oficial do Ubuntu, que é seguro e atualizado.

01. Atualizar o Sistema. Execute estes comandos para atualizar os pacotes:

    * `sudo apt update`
    * `sudo apt upgrade -y`

02. Instalar PostgreSQL. Instale o servidor PostgreSQL e contribuições extras com:
    * `sudo apt install postgresql postgresql-contrib -y`
    * Isso instala a versão padrão (geralmente a mais recente estável, como 16 em 2026). O serviço inicia automaticamente.

03. Configurar Usuário e Senha. Acesse o PostgreSQL como usuário postgres:
    * `sudo -u postgres psql`
    * Dentro do psql, defina senha para o usuário postgres:

    * `ALTER USER postgres PASSWORD 'sua_senha_aqui';`
    * `\q`
    * Reinicie o serviço: `sudo systemctl restart postgresql`.

04. Instalar Interface Gráfica (pgAdmin).Para uma interface web gráfica:
    * `sudo apt install pgadmin4 -y`
    * `sudo pgadmin4`
    * Acesse via navegador em http://127.0.0.1/pgadmin4 e configure com a senha do postgres. É ideal para gerenciar bancos visualmente.

05. Verificar Instalação Confira o status: 
    * `sudo systemctl status postgresql.` Está ativo por padrão.
    * `sudo apt install pgadmin4 -y`


06. Se der erro:
    * O pacote pgadmin4 não está disponível, mas é referenciado por outro pacote. 
      Isto pode significar que o pacote está faltando, ficou obsoleto ou
      está disponível somente a partir de outra fonte
      
    * E: O pacote 'pgadmin4' não tem candidato para instalação. O erro ocorre porque o pacote pgadmin4 não está nos repositórios padrão do Ubuntu. Você precisa adicionar o repositório oficial do pgAdmin primeiro.

    * O erro ocorre porque o pacote pgadmin4 não está nos repositórios padrão do Ubuntu. Você precisa adicionar o repositório oficial do pgAdmin primeiro.

07. Adicionar Repositório pgAdmin. Execute estes comandos na ordem:
    * Instalar curl se necessário: 
    * `sudo apt update`
    * `sudo apt install curl -y`

08. Adicionar chave GPG
    * `curl -fsS https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo gpg --dearmor -o /usr/share/keyrings/packages-pgadmin-org.gpg`

09. Criar arquivo de repositório
    * `sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/packages-pgadmin-org.gpg] https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list'`

10. Atualizar pacotes
    * `sudo apt update`

11. Instalar pgAdmin4. Agora instale:
    * `sudo apt install pgadmin4 -y`

12. Configurar Modo Web
    * `sudo /usr/pgadmin4/bin/setup-web.sh`
    * Siga as instruções: crie email e senha para acesso web.

13. Acessar Interface
    * Abra no navegador: http://127.0.0.1/pgadmin4 ou http://localhost/pgadmin4.

Isso resolve o problema do pacote indisponível e instala a interface gráfica completa