# endgame-card-site

Site público do Endgame Card: página inicial, Termos de Uso e Política de Privacidade, em português e
inglês. HTML e CSS puros, sem build, sem cookies e sem requisições a terceiros.

| Página | Português | Inglês |
|---|---|---|
| Início | `index.html` | `en/index.html` |
| Termos de Uso | `termos.html` | `en/terms.html` |
| Política de Privacidade | `privacidade.html` | `en/privacy.html` |

O português prevalece; as páginas em inglês dizem isso no topo.

## Responsável

O nome do responsável (controlador dos dados para a LGPD) e o e-mail de contato aparecem nos Termos,
na Privacidade e na seção "Status e preço" da página inicial, nas duas línguas. Ao trocar qualquer um
deles, troque em todas as páginas e atualize a data de "Última atualização".

## Compromissos que o texto assume

A Política descreve o comportamento atual do bot. Se algo mudar no código, atualize a página e a data:

- logs técnicos guardados por no máximo 30 dias;
- resposta a pedidos de titulares em até 15 dias;
- remoção, a pedido, dos cards em que a pessoa aparece;
- o card mostra o nome de exibição do Discord, nunca o Riot ID;
- nada de partida ou nome fica guardado depois de gerar o card.

## Publicar no GitHub Pages

O repositório precisa ser público no plano gratuito do GitHub. Em **Settings > Pages**, escolha
**Deploy from a branch**, branch `main`, pasta `/ (root)`. O arquivo `.nojekyll` faz o GitHub servir
os arquivos como estão.

## Fontes

Space Grotesk e Inter, ambas sob a SIL Open Font License, com as licenças em `assets/fonts/`.

## Aviso legal

Endgame Card isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone
officially involved in producing or managing Riot Games properties. Riot Games, and all associated
properties are trademarks or registered trademarks of Riot Games, Inc.
