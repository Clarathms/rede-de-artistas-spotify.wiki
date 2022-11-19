## Diagrama de CDU
![Diagrama de CDU](https://github.com/priscillasz/rede-de-artistas-spotify/blob/master/cdus/ED2-CDUs.png "Diagrama de CDU")

## Descrição dos CDU

### CDU 01 - Buscar artista

<b id="docs-internal-guid-1973a75b-7fff-bb04-f965-b265946a8340" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">

Nome | Buscar artista
-- | --
Objetivo | O ator escolhe o nome do artista que vai buscar no sistema.
Atores | Usuário
Pré-condições | N/A
Trigger | Ator entra no Sistema.
Fluxo Principal | O Sistema exibe a página principal e solicita que o ator insira o artista que deseja buscar.O ator escreve o nome do artista escolhido e seleciona "Buscar".O Sistema encontra e exibe opções de nomes de artistas iguais ou similares a que o ator enviou, e solicita que ele escolha uma. [A1]O ator seleciona a opção de nome que deseja e seleciona a opção "Confirmar Nome".
Fluxo Alternativo | [A1] - O Sistema não encontra opções para o nome inserido O Sistema exibe uma mensagem de erro e solicita que o usuário digite o nome novamente.Retorna ao passo 2 do Fluxo Principal.
Extensões | N/A
Pós-Condições | O Sistema envia o input do usuário para a API (CDU 2 - Enviar artista).
Regras de Negócio | N/A

</div></b>