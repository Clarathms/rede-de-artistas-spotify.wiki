## Diagrama de CDUs
![Diagrama de CDUs](https://github.com/priscillasz/rede-de-artistas-spotify/blob/master/cdus/ED2-CDUs.png "Diagrama de CDUs")

## Descrição dos CDU

### CDU 01 - Buscar artista

<b id="docs-internal-guid-1973a75b-7fff-bb04-f965-b265946a8340" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">

Nome | Buscar artista
-- | --
Objetivo | O ator escolhe o nome do artista que vai buscar no sistema.
Atores | Usuário, API
Pré-condições | N/A
Trigger | Ator entra no Sistema.
Fluxo Principal | 1. O Sistema exibe a página principal e solicita que o ator insira o nome do artista que deseja buscar. <br/> 2. O ator insere o nome do artista escolhido. <br/> 3. A API realiza a busca do artista de acordo com o nome inserido. <br/> 4. O sistema exibe opções de nomes de artistas iguais ou similares a que o ator enviou de acordo com a busca da API e solicita que o usuário selecione uma. [A1]<br/> 5. O usuário seleciona a opção de nome que deseja e em seguida pressiona o botão "Criar grafo".
Fluxo Alternativo | [A1] - A API não encontra opções para o nome inserido <br/> 1. O Sistema exibe uma mensagem de erro e solicita que o usuário digite o nome novamente. <br/> 1. Retorna ao passo 2 do Fluxo Principal.
Extensões | N/A
Pós-Condições | O Sistema envia o input do usuário para a API (CDU 2 - Enviar artista).
Regras de Negócio | N/A

</div></b>


### CDU 2 - Criar grafo
<html>
<body>
<b id="docs-internal-guid-1973a75b-7fff-bb04-f965-b265946a8340" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">

Nome | Criar grafo
-- | --
Objetivo | O Sistema envia o nome escolhido pelo usuário para a API e retorna um grafo.
Atores | Sistema; API.
Pré-condições | Usuário no sistema; Usuário escreve o nome do artista.
Trigger | O usuário seleciona a opção "Criar grafo".
Fluxo Principal | 1. O sistema exibe uma tela de espera e envia o nome selecionado para a API. <br/> 2. A API retorna os nomes de artistas que se conectam ao artista enviado ao código. <br/> 3. O sistema organiza os artistas conectados em forma de grafo e exibe uma listagem com os nomes de artistas similares ao requisitado e o grafo com todos os nomes. 
Fluxo Alternativo | N/A
Extensões | N/A
Pós-Condições | Busca realizada: O resultado da busca é exibido ao usuário.
Regras de Negócio | N/A

</div></b><!--EndFragment-->
</body>
</html>