# FishShell
É um interpretador de comandos Unix-like, focado em alta usabilidade, interatividade e produtividade. Diferente do Bash ou Zsh, ele é projetado para funcionar perfeitamente "fora da caixa" (sem configurações complexas), oferecendo recursos modernos como realce de sintaxe (syntax highlighting), sugestões automáticas baseadas no histórico e preenchimento inteligente com a tecla Tab. 

## Instalar o terminal Fish
1. Documentação
    * https://fishshell.com/docs/current/index.html#

2. Adicione o shell /etc/shells com:
    * `command -v fish | sudo tee -a /etc/shells`

3. Altere seu shell padrão com:
    * `chsh -s "$(command -v fish)"`

4. Feche e abre o terminal, se não abri no shell do fish será necessário reiniciar seu PC.

5. Junto a ele, opcional, o Starship seguido pelas a etapas abaixo

# Starship
    
## Instalar o starship
1. Documentação
    * https://starship.rs/

2. No terminal do fish instale:
    *  `curl -sS https://starship.rs/install.sh | sh`


#### Se for o bash que estiver utilizando
3. Adicione o seguinte ao final de `~/.bashrc`
    * `eval "$(starship init bash)"`

#### Se for o fish que estiver utilizando
4. Adicione o seguinte ao final de ~/.config/fish/config.fish:
    * `starship init fish | source`



