# Fish Fisher
O Fisher (desenvolvido por Jorge Bucaran) é um gerenciador de plugins rápido, minimalista e popular para o shell Fish. Ele permite instalar, atualizar e remover plugins, temas e prompts (scripts Fish) de forma simples, funcionando como um "npm" ou "brew" para o Fish, focando em performance e simplicidade.


* Se você está tentando baixar o NVM usando o linux e seu shell está com o fish será necessário baixar o fish fisher pois o NVM na documentação é instalado pelo shell do bash.

## Instalar o terminal Fish Fisher
1. Documentação
    * https://github.com/jorgebucaran/fisher

2. Baixe o seguinte comando em seu shell
    * `curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish | source && fisher install jorgebucaran/fisher`

3. Para instalar plugins, use o install comando e aponte para o repositório do GitHub:
    * `fisher install jorgebucaran/nvm.fish`

4. Você também pode obter uma versão específica de um plugin adicionando um @s ímbolo após o nome do plugin, seguido por uma tag, branch ou commit:
    * `fisher install IlanCosman/tide@v6`

5. Baixa e instala a versão LTS (Long Term Support) do Node.js chamada "Krypton".
    * `nvm install lts/krypton`

6. Define a versão 24.15.0 como a padrão do NVM no Fish shell. A opção -U torna a configuração universal (persistente em todos os terminais futuros)
    * `set -U nvm_default_version 24.15.0`
