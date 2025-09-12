# EDD - Era dos Deuses - Versão Web

![Logo EDD](./images/edd1.gif "Logo EDD")

Era dos Deuses foi um jogo de RPG Maker 2k feito em 2004. Esta versão foi custimizada com o [EasyRPG](easyrpg.org) para permitir jogá-lo via web.

## Como Jogar?

### Direto do repositório
Acesse o site [https://mvpcortes.github.io/edd/edd.html](https://mvpcortes.github.io/edd/edd.html) e clique em jogar EDD.

### Localmente

1. Baixe uma cópia deste repositório
2. Execute o comando python no terminal dentro da cópia do repositório: `python3 -m http.server 8000`
3. Abra o endereço [localhost:8000](localhost:8000) ou [localhost:8000/edd.html](localhost:8000/edd.html) no navegador

## Organização do repositório

* Pasta css e images: arquivos auxiliares do site;
* index.html: página principal com os links para jogar o EDD;
* README.md e README.html: página com descrição do projeto (esta página) e o md fonte;
* edd.html, edd.js e edd.wasm: código do easyrpg para rodar o jogo;
* games/default: código do jogo em RPG Maker 2k;


## Licensa de Uso

Não é autorizada a venda deste jogo. A distribuição é permitida. A alteração só é permitida caso a nova versão gerada continue sendo gratuita. Não há garantia de funcionamento ou segurança. Autores não se reponsabilizam por possíveis danos.