# Bella Festa

Landing page da [Bella Festa](https://www.instagram.com/bellafesta.loja/), aluguel de artigos decorativos em Corte de Pedra, Presidente Tancredo Neves (BA).

**No ar:** https://jadach190.github.io/bella-festa/

O visitante monta o cenário da festa em 3D (tema, artigos e idade no neon) e envia o pedido de orçamento pronto pelo WhatsApp.

## Arquivos

- `index.html`: a página inteira (textos, estilos e cenário 3D)
- `capa.jpg`: imagem que aparece ao compartilhar o link

## Como editar

No `index.html`, procure por `DADOS DA LOJA`. Ali ficam:

- `WHATSAPP`: número que recebe os pedidos
- `TEMAS`: temas disponíveis
- `ARTIGOS`: lista de artigos para alugar
- `FESTAS`: festas mostradas na segunda seção

Cada alteração enviada para a branch `main` atualiza o site em cerca de um minuto.

O 3D usa [three.js](https://threejs.org), carregado de uma CDN. Não há etapa de build.
