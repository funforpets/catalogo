# Catálogo de cotação FunForPets: contexto para continuar o trabalho

Atualizado em 03/12/2026 (ordenação padrão voltou a Menor preço). Antes: 03/11/2026 (só a Ionara atende pelo catálogo; texto do Kit Boas-Vindas; contato de cotação não enviada vai ao RD). Antes: 26/10/2026 (botões "Para cães" e "Para gatos"). Este arquivo existe para que uma conversa nova com o Claude retome o catálogo sem precisar reconstruir o histórico. Ele também fica no projeto Expansão Indústria (claude/Catalogo-Cotacao-Contexto.md) e na pasta Comunicacao/Catalogo Cotacao.

## O que é

Site de catálogo de atacado, feito para o celular, com os importados (Its Pet e FunForPets) e a indústria (It's Natural e Mordidinhas Naturais). Desde 06/10/2026 mostra o preço de tabela e o preço com desconto (antes não mostrava, e o retorno das vendedoras foi que a falta de preço atrapalhava). O lojista busca e filtra, adiciona produtos "à cotação", preenche os dados da loja e envia a lista pronta para o WhatsApp da vendedora. Substitui o flipbook do FlipHTML5 e foi pensado para tirar atrito do pedido. O visual segue a landing page de atacado (euamo.funforpets.com.br/revenda-atacado-produtos-pets-funforpets).

- No ar: **catalogo.funforpets.com.br** (domínio próprio desde 06/10/2026). O endereço antigo funforpets.github.io/catalogo redireciona sozinho para o novo.
- Link da vendedora: catalogo.funforpets.com.br/#ionara. O link antigo .../#camila continua funcionando e cai na Ionara.
- DNS: no Cloudflare, CNAME `catalogo` apontando para `funforpets.github.io`, nuvem cinza (somente DNS). Se ligar a nuvem laranja, o certificado do GitHub para de renovar. O domínio fica gravado no arquivo `CNAME` da raiz do repositório; apagar esse arquivo tira o site do domínio.
- Repositório: github.com/funforpets/catalogo (usuário GitHub "funforpets"). Publicação pelo GitHub Pages, branch main, raiz.
- Cópia local: pasta "Projeto Industria/Comunicacao/Catalogo Cotacao" no computador da Gerência Comercial.

## Vendedoras

| Vendedora | WhatsApp | Link dela |
|---|---|---|
| Ionara | 51 99116-7392 | .../catalogo/#ionara |

Desde 03/11/2026 só a Ionara atende pelo catálogo. Com uma vendedora só, o site não mostra a escolha de vendedora nem o "Tanto faz" e toda cotação vai para ela. `CONFIG.VENDEDORAS_ANTIGAS` leva quem saiu para quem atende agora (`camila` para `ionara`): vale para o link #camila e para o aparelho que tinha a Camila guardada, que passa a guardar a Ionara. Quando entrar outra vendedora, basta acrescentar em `CONFIG.VENDEDORAS` (a escolha volta a aparecer sozinha) e criar a opção dela no campo `cf_vendedoras` do RD antes. Os números ficam no começo do script do `src/template.html`.

## Como o site está montado

- 09/12/2026: fotos de 222 produtos trocadas pelas fotos oficiais refeitas pela criação. A capa é o arquivo sem número (`SKU.jpg`), a galeria é `-1`, `-2`, `-3` (até 4 fotos por produto). As próximas levas seguem o mesmo processo.

- `src/template.html`: a página inteira (HTML, CSS e JS) com o marcador `__DATA__` no lugar da lista de produtos.
- `src/products.json`: 302 produtos cadastrados (301 no ar; o 14256 espera foto). Os campos estão explicados no topo de `src/build.py`. Produto sem `img/SKU.jpg` fica fora do site automaticamente até a foto chegar.
- `python3 src/build.py` gera o `index.html` da raiz. Nunca editar o `index.html` direto, sempre o template ou o json e rodar o build.
- `analytics.js`: único arquivo que escreve no dataLayer (GTM/GA4). Documentação dos eventos em `TRACKING.md`.
- `img/SKU.jpg` é a foto principal (640x640), `img/SKU-2.jpg` em diante são a galeria e `img/t/SKU-k.jpg` as miniaturas (110x110). Desde out/2026 o máximo é 3 fotos por produto (os antigos têm até 4). `python3 src/fotos.py SKU foto1 foto2 foto3` prepara um produto; `python3 src/fotos_lote.py "/pasta/Fotos"` procura na pasta os arquivos que começam pelo SKU de todos os produtos sem foto e prepara de uma vez, já acertando o campo `g`.
- `banners/b1` a `b8`: artes do carrossel (1200x600, sem texto, o texto vai no HTML). O carrossel gira a cada 5 s.
- `b8-kit-boas-vindas.jpg` (14/10/2026) é o primeiro do carrossel: "Ganhe R$ 50 em produtos" na primeira compra da loja, pedido a partir de R$ 500, botão "Montar cotação". Arte montada pelo Claude com os recortes de produto e a caixa de presente da pasta Materiais de Vendas/Kit Boas-Vindas DZ Pets (SKUs 14393, 14383, 14390, 14403 e 14386). Tirar do `BANNERS` quando a promoção acabar.
- `logo/funforpets-branco.png`: logo do topo.
- `src/teste-datalayer.js` e `src/teste-whatsapp-desktop.js`: testes automáticos (Playwright) do funil de medição e do envio pelo computador.

Para publicar: rodar o build, `git commit` e `git push` na main. O GitHub leva menos de um minuto. Em 05/10/2026 a fila de publicação do GitHub travou à tarde e só voltou com um push novo no dia seguinte; se o site não atualizar, olhar a aba Actions do repositório e mandar "Re-run".

## Decisões já tomadas

- Menu em dois níveis. Importados: Brinquedos, Comedouros e bebedouros, Higiene e beleza, Passeio, Arranhadores, Conforto. Indústria: It's Natural, Mordidinhas Naturais. Filtro de pet (cães, gatos) e de marca dos importados (Its Pet, FunForPets) numa gaveta de filtros.
- Fotos: nos importados, a principal é a ilustrada (feita para a Shopee), com galeria de até 4. Na indústria, fundo branco.
- It's Natural pode ser comprado fora da caixa, então não mostra "Caixa com". Mordidinhas mostra.
- Mordidinhas Crispy e Tradicionais (14 SKUs) ficaram fora até segunda ordem.
- Os 103 cadastros de variação de cor (13883 a 14011) estão inativos no ERP e não entram. O catálogo mostra o produto pai.
- Banners desenhados no GPT a partir do doc "Briefing dos banners do catálogo" (Claude Docs). Arte 1536x1024, recortada para 2:1, lado esquerdo livre para o texto, nenhuma letra na arte.
- Texto da página sem cara de IA, sem emoji, poucos travessões, sempre com o SKU junto do nome.
- A lista de cotação e os dados da loja ficam salvos no aparelho do cliente, para ele montar aos poucos.
- Mensagem do WhatsApp: primeira linha "Protocolo: FFP-XXXXXX", depois saudação com o nome da vendedora, loja, CNPJ, contato, e-mail, WhatsApp, cidade e a lista "quantidade | SKU | nome".
- No computador, o botão de envio abre uma janela com WhatsApp Web (principal), aplicativo ou copiar a mensagem. Motivo: o link wa.me no aplicativo de desktop às vezes abre "encaminhar para" em vez da conversa. No celular abre direto.
- Formulário: nome da loja, CNPJ (com validação), seu nome, e-mail e WhatsApp (obrigatórios, pedidos pelo gerente de tráfego para conversões otimizadas), cidade e UF.

## Mais vendidos e Novidades (out/2026)

- Linha de destaque acima das seções com dois botões, "Mais vendidos" e "Novidades", também na gaveta de filtros (grupo "Destaques"). Combina com o filtro de pet e de categoria. Tocar num destaque limpa seção e categoria para mostrar a lista inteira.
- Os produtos dessas listas ganham um selo sobre a foto ("Mais vendido" em amarelo, "Novidade" em azul-marinho).
- **Mais vendidos** = os 50 produtos do catálogo com maior faturamento de 01/04/2026 a 06/10/2026, aparecem em ordem de ranking (campo `mv`, 1 a 50). Regra de venda efetiva da casa (`tipo_nf='S'`, situação AB/DP, `tp_ped` VE/MK/SH/ML/RF/SC, sem bonificação, descontando devolução) e os filtros do painel t3-comercial: fora vendedor INTERNO, ECOMMERCE e INADIMPLENTES e fora a EQUIPE REPRE FFP. Produtos fora do catálogo (Mordidinhas Crispy e Tradicionais) não entram na conta.
- **Novidades** = produtos cadastrados no ERP a partir de 01/06/2026 (campo `nov`): o 14200 (Mordidinhas lascas de fígado suíno) e os 65 da Its Pet (14256 e 14378 a 14441). Aparecem do SKU mais novo para o mais antigo. Em 06/10/2026 estavam no ar 65 novidades (falta só o 14256, sem foto).
- Para atualizar o ranking: rodar a consulta abaixo no Teia (connection_id 1), pegar os 50 primeiros SKUs que existem no `products.json`, gravar `mv` neles (e tirar dos outros), build e push.

```sql
SELECT i.cd_prod,
  SUM(i.vl_tot_liquido - CASE WHEN ISNULL(i.qtde_dev,0)>0 AND i.qtde_est>0
      THEN i.qtde_dev*ISNULL(i.fator_est_vda,1)*i.vl_tot_liquido/i.qtde_est ELSE 0 END) fat
FROM nota n JOIN ped_vda p ON p.nu_ped=n.nu_ped AND p.cd_emp=n.cd_emp
JOIN it_nota i ON i.nu_nf=n.nu_nf JOIN produto pr ON pr.cd_prod=i.cd_prod
LEFT JOIN vendedor v ON LTRIM(RTRIM(v.cd_vend))=LTRIM(RTRIM(n.cd_vend)) AND v.cd_emp=n.cd_emp
WHERE n.dt_emis>='2026-04-01' AND n.tipo_nf='S' AND n.situacao IN ('AB','DP')
  AND p.tp_ped IN ('VE','MK','SH','ML','RF','SC') AND i.bonificado=0
  AND LTRIM(RTRIM(pr.cd_fabric)) IN ('ITS IM','FUNFOR','FRN')
  AND ISNULL(LTRIM(RTRIM(v.nome)),'') NOT IN ('INTERNO','ECOMMERCE','INADIMPLENTES')
  AND ISNULL(n.desc_equipe,'')<>'EQUIPE REPRE FFP'
GROUP BY i.cd_prod ORDER BY fat DESC;
```

## Preço no card (06/10/2026)

- Embaixo do código vem o preço de tabela por unidade e as faixas de desconto da política v1.3, com o link "Ver condições do desconto", que abre a gaveta de descontos. O preço também aparece na foto ampliada.
- Importados: preço, "20% off" (faixa de R$ 5.000 em importados) e "30% off" (faixa máxima mais 10% à vista). Indústria (It's Natural e Mordidinhas): preço e só "10% off à vista", porque a política limita o desconto da indústria a 10%.
- Tabela de preço: **TBRPF, Tabela FunForPets Padrão**, a mesma que a Láuria usa, para importados e Mordidinhas. **It's Natural usa a TBRFP2, Tabela FunForPets Sem ST**, porque a prospecção é em SC, onde não tem ST (decisão da Gerência Comercial). Nos importados e nas Mordidinhas as duas tabelas têm o mesmo preço; só o It's Natural muda (a Sem ST é cerca de 17% mais alta).
- Seletor "Ordenar" ao lado da contagem de produtos: **Menor preço é o padrão** ao abrir o site (decisão da Gerência Comercial; entre 25/11 e 03/12/2026 o padrão foi Recomendados), depois Maior preço e Recomendados (importados primeiro, com os mais vendidos pelo ranking e depois a ordem do catálogo; em Mais vendidos segue o ranking, em Novidades o SKU mais novo primeiro). Vale junto com qualquer filtro. A troca de ordem reinicia a contagem de posições do `view_item_list`.
- O "/un." some quando o nome já diz a embalagem (pote com 50, display com 24, kit, unidades).
- O preço fica no campo `pr` do `src/products.json`. A foto de preços de 06/10/2026 está em `src/precos-2026-10-06.txt` (SKU:preço). Para atualizar, rodar no Teia:

```sql
SELECT pr.cd_prod, MAX(CASE WHEN LTRIM(RTRIM(pr.cd_linha))='ITS' OR pr.descricao LIKE 'NATURA SNACKS%'
         THEN CASE WHEN LTRIM(RTRIM(p.cd_tabela))='TBRFP2' THEN p.vl_preco END
         ELSE CASE WHEN LTRIM(RTRIM(p.cd_tabela))='TBRPF' THEN p.vl_preco END END) preco
FROM preco p JOIN produto pr ON pr.cd_prod=p.cd_prod
WHERE LTRIM(RTRIM(p.cd_tabela)) IN ('TBRPF','TBRFP2')
  AND LTRIM(RTRIM(pr.cd_fabric)) IN ('ITS IM','FUNFOR','FRN') AND pr.ativo=1
GROUP BY pr.cd_prod;
```

  gravar o `pr` de cada produto, build e push. O preço continua fora do dataLayer e da mensagem do WhatsApp; a vendedora fecha o valor na conversa.
- Cabeçalho: o selo ao lado do logo diz "COMPRE DIRETO DA FÁBRICA E IMPORTADORA" (antes "ATACADO"). O texto do topo passou a "A vendedora confirma estoque, prazo e frete pelo WhatsApp".

## Prévia do link (WhatsApp)

- `og-catalogo.jpg` (1200 x 630, na raiz) é a imagem que aparece quando o link é colado no WhatsApp: logo, selo "Compre direto da fábrica e importadora", cinco produtos e "Catálogo de atacado com preço". As tags `og:` ficam no começo do `src/template.html`.
- O endereço da imagem e o `og:url` apontam para catalogo.funforpets.com.br.
- O WhatsApp guarda a prévia de um endereço por um tempo. Se a imagem não aparecer num link que já foi enviado antes, acrescentar algo no fim do endereço antes do # (ex.: `.../catalogo/?v=2#ionara`) força uma prévia nova.

## Fotos no card

- Produto com mais de uma foto mostra setas dos dois lados da foto e um contador (1/3) no canto. A seta passa a foto sem abrir a ampliação. Arrastar o dedo para o lado na foto também passa. As miniaturas embaixo continuam.
- Na foto ampliada as setas também aparecem, e no computador as setas do teclado passam a foto.
- A lista de medição (`item_list_id`) ganhou `mais_vendidos` e `novidades`.

## Envio da cotação para o RD Station e o Ploomes (08/10/2026)

- Quando o cliente envia a cotação, além de abrir o WhatsApp, o catálogo manda uma conversão para o RD Station Marketing, que repassa ao Ploomes pela integração nativa.
- Vai para o RD só: nome da loja (`name`), e-mail (`email`, obrigatório: sem ele o RD recusa a conversão com erro 400, apesar de a documentação dizer que telefone basta), WhatsApp (`phone`, `mobile_phone` e `cf_whatsapp`), CNPJ com máscara (`cf_cnpj`), vendedora (`cf_vendedoras`, seleção única no RD; a opção Camila continua lá, mas o site só manda Ionara) e a origem do anúncio (`traffic_source`, `traffic_medium`, `traffic_campaign`, `traffic_value`, a partir das UTMs guardadas pelo `analytics.js`). Os itens da cotação não vão para o CRM, decisão da Gerência Comercial; ficam só na mensagem do WhatsApp.
- Identificador da conversão: `catalogo-cotacao`. É o gatilho a usar na integração RD com Ploomes.
- Configuração em `CONFIG.RD` no começo do script do `src/template.html`. A chave é a API Key de conversão da API 2.0 do RD: só cria e atualiza contato, não lê a base, por isso pode ficar no site. Os tokens público e privado antigos (API 1.x) não são usados e não devem entrar no código. Deixar `API_KEY` vazio desliga o envio sem afetar o WhatsApp.
- O nome de cada vendedora em `CONFIG.VENDEDORAS` precisa ser igual à opção do campo `cf_vendedoras` no RD. Vendedora nova: criar a opção no RD antes.
- O envio sai junto com o `generate_lead` (função `sendRD`), não espera resposta e usa `keepalive`. Se o RD falhar, o WhatsApp abre do mesmo jeito; o erro só aparece no console.

## Confirmação depois do envio (08/10/2026)

- Depois que o WhatsApp abre (celular, WhatsApp Web ou aplicativo no computador), o catálogo mostra a janela "Cotação enviada", dizendo que a vendedora do time comercial entra em contato pelo WhatsApp e lembrando de tocar em enviar se a mensagem ainda não saiu. "Fechar" fecha a janela e a cotação. No computador aparece também "O WhatsApp não abriu? Escolher outra forma", que volta para a escolha entre Web, aplicativo e copiar. Na opção copiar a janela não aparece, porque o cliente ainda vai colar a mensagem.
- Elementos `#sentOk`, funções `showSent` e `closeSent` no `src/template.html`.

## Microsoft Clarity (13/10/2026)

- Instalado no começo do `src/template.html` (variável `CLARITY_ID`, projeto `yx46fexm41`). Vazio desliga.
- O formulário "Dados da loja" tem `data-clarity-mask="true"`: nome da loja, CNPJ, nome, e-mail, WhatsApp e cidade aparecem mascarados nas gravações, qualquer que seja a configuração de máscara do projeto no Clarity.
- Quando a cotação é enviada, a sessão recebe as etiquetas `protocolo` (FFP-XXXXXX, o mesmo da mensagem do WhatsApp) e `vendedora`, e o evento `cotacao_enviada`. No Clarity, filtrar por esse evento mostra só as sessões que viraram cotação; filtrar pela etiqueta `protocolo` acha a gravação de uma conversa específica.

## Medição (GTM/GA4)

- Contêiner GTM-MXBCVCT5 instalado.
- Eventos: view_item_list, add_to_cart, remove_from_cart, view_cart, begin_checkout, form_error, copy_list, close_cart e generate_lead (a conversão). Nunca purchase, nunca preço, nunca CNPJ ou nome da loja no dataLayer.
- O protocolo (quote_id) liga a conversa da vendedora à origem do tráfego. A origem da primeira visita (gclid, utm etc.) fica guardada 90 dias no aparelho.
- Tudo detalhado em `TRACKING.md`, que foi feito para o gerente de tráfego configurar o GTM.
- Política de privacidade apontando para funforpets.com.br/politica-de-privacidade/.

## Para cães e Para gatos (26/10/2026)

- O filtro de pet existia desde o começo, mas ficava só dentro da gaveta "Filtros". A Gerência Comercial pediu uma categoria "Para cães" e "Para gatos" à vista. Agora os dois botões abrem a linha de destaques, antes de "Mais vendidos" e "Novidades", com a contagem de produtos. Tocar de novo desmarca. Combinam com seção, categoria, marca e busca, e aparecem na faixa de filtros ativos ("Cães", "Gatos").
- Usam o mesmo campo `p` do `src/products.json` e a mesma regra da gaveta: produto `ambos` aparece nos dois botões; `roedor` (bebedouros 14420, 14421 e 14422) fica fora dos dois e só aparece na gaveta, em Roedores. A lista dos botões fica em `PET_TOP` no `src/template.html`.
- O banner de gatos (`acao:{pet:"gato", cat:"Brinquedos"}`) continua funcionando e marca o botão "Para gatos".
- Em 26/10/2026 a espécie de cada SKU foi conferida contra o ERP. O cadastro de produto não tem campo de espécie; a linha do produto (BRC/BRG/CBC etc.) indica cão ou gato em parte dos importados e o resto sai pelo nome. Corrigidos: tapetes gelados 13563, 13564 e 13565 e rasqueadeira Funny Hear dog 13616 de `ambos` para `cao`; rasqueadeira Funny Hear cat 13620 de `ambos` para `gato`. Os comedouros cadastrados no ERP como "Comedouro/Bebedouro Cães" seguem como `ambos` no catálogo, porque servem para os dois.
- A revisão completa (338 SKUs, sugestão e origem de cada uma) fica numa página editável do Claude, "Espécie no Catálogo". Ajuste feito lá precisa ser levado para o campo `p` e publicado.
- 26/10/2026: a Gerência Comercial revisou os 338 SKUs na página e mudou três para `ambos`: rasqueadeira Funny Hear dog 13616 e bolas de tênis emoji com som P e M (14392 e 14393). O resto ficou como estava. A revisão está encerrada.

## Uma vendedora só e cotação não enviada (03/11/2026)

- O site ficou só com a Ionara, sem escolha de vendedora. O link #camila e os aparelhos com a Camila guardada passam para a Ionara (`CONFIG.VENDEDORAS_ANTIGAS`).
- Kit Boas-Vindas: o banner passou a dizer "Na primeira compra, em pedido a partir de R$ 500. Você escolhe os produtos no catálogo." e a gaveta "Descontos e condições" abre com um quadro explicando que os R$ 50 são em produtos à escolha da loja, até somar R$ 50 (autorizado pela Gerência Comercial em 03/11).
- Cotação não enviada: quando o cliente tem itens na lista, preencheu loja, CNPJ válido, e-mail e WhatsApp e sai da página ou troca de aba sem enviar, o site manda o contato ao RD com o identificador `catalogo-cotacao-nao-enviada` (`CONFIG.RD.CONVERSAO_NAO_ENVIADA`, vazio desliga). Vai uma vez por CNPJ e lista; se a mesma lista já foi enviada, não vai. Não dispara `generate_lead` e não conta como conversão. Os itens não vão, só o contato. No Ploomes, uma automação cria a tarefa para a vendedora ligar para a loja.
- Teste: `node src/teste-vendedora-e-nao-enviada.js`.

## Página interna de cotação (03/11/2026)

- `catalogo.funforpets.com.br/cotacao.html`: a vendedora cola a mensagem que chegou do catálogo no WhatsApp e sai a cotação em PDF para mandar à loja. Feita para a Ionara gerar a cotação sozinha enquanto o Worker não está no ar. Não aparece no catálogo, tem `noindex` e não grava nada: os dados da loja ficam só na memória da página.
- Lê os dois formatos de mensagem (`2x 13449` e o antigo `2 un. | 13449 | nome`), pega nome e preço de cada SKU do `src/products.json` (It's Natural com ou sem ST pela UF) e calcula as condições da política v1.3 com as mesmas contas do `gerar_cotacao.py` da pasta Cotações e do `worker/src/politica.js`. Se a política mudar, mudar o bloco `POLITICA` do `src/cotacao-template.html` também.
- Mostra avisos (lista que não bate com o total da mensagem, SKU fora do catálogo, falta de UF, abaixo do mínimo, quanto falta para a próxima faixa e para a caixa de It's Natural) e o lembrete de conferir no ERP cadastro, inadimplência e estoque. Tem opção para tirar o Kit Boas-Vindas (loja que já comprou) e o pagamento a prazo (loja com pendência), permite mudar quantidade, tirar e acrescentar item, e monta uma mensagem pronta para a loja.
- O PDF sai pela impressão do navegador ("Salvar como PDF", sem cabeçalhos e rodapés), no mesmo visual do PDF da pasta Cotações.
- Gerada pelo `src/build.py` a partir de `src/cotacao-template.html`, com todos os produtos do json (com ou sem foto). Não editar o `cotacao.html` direto.
- Conferida em 03/11/2026 contra as 7 cotações feitas à mão entre 30/10 e 03/11: tabela, à vista, prazo, caixas e simulação bateram em todas.
- Quando o Worker estiver no ar, a ideia é a mesma página abrir também pelo link da lista completa.

## IPI nos importados (05/11/2026)

- O que mudou: o ERP passou a destacar IPI na nota dos importados próprios. Nas vendas da tabela FunForPets (TBRPF) o IPI aparece no pedido desde 03/11/2026 e na nota desde 04/11. O preço de tabela não mudou: os 302 preços do `products.json` foram conferidos contra a TBRPF e a TBRFP2 em 05/11/2026 e batem. O IPI entra por cima do preço.
- Quem paga: 152 dos 281 importados no catálogo, com alíquota de 5%, 6,5%, 9,75% ou 11,7% (`produto.aliq_ipi` no ERP). It's Natural e Mordidinhas não têm IPI. A alíquota fica no campo `ipi` do `src/products.json` (em %).
- Como o ERP calcula: por item, sobre quantidade x preço de tabela, sem o desconto, arredondado em 2 casas e somado. Conferido linha a linha na NF 522411 de 04/11/2026 (R$ 357,04). Como o desconto não reduz a base, o IPI é o mesmo à vista e a prazo.
- No site: o card mostra "+ 9,75% de IPI na nota" embaixo dos preços; a gaveta "Descontos e condições" tem o quadro "IPI nos importados"; a mensagem do WhatsApp ganhou as linhas "IPI (destacado na nota)" e "Total com IPI" depois do valor de tabela (só quando algum item tem IPI).
- Na página `cotacao.html`: coluna IPI no editor e no PDF, linhas "IPI destacado na nota fiscal" e "Total a preço de tabela, com IPI" no resumo, à vista e a prazo já com o IPI somado (com o valor dos produtos embaixo), aviso com o valor do IPI e conferência contra a linha de IPI da mensagem. A mensagem pronta para a loja explica o IPI.
- Pedido mínimo, faixas de desconto, prazo e bonificação de It's Natural continuam contando só o valor dos produtos, sem o IPI.
- Para atualizar as alíquotas: `SELECT cd_prod, aliq_ipi FROM produto WHERE cd_prod IN (...)` no Teia (connection_id 1), gravar `ipi` (em %, sem o campo quando for zero), build e push.
- Teste: `node src/teste-mensagem.js` tem dois casos novos (itens da NF 522411 dão R$ 357,04; pedido sem IPI não mostra a linha).
- Worker (ainda não publicado): o `worker/src/politica.js` e o `precos.json` não têm o IPI. Precisa entrar antes de ligar o Worker, com a mesma conta.

## Pendências

1. **Domínio próprio: conferir o https.** Feito em 06/10/2026 (CNAME no Cloudflare e arquivo `CNAME` no repositório). Falta marcar "Enforce HTTPS" em Settings > Pages do repositório assim que o GitHub liberar o certificado. Cliente que já tinha lista salva no endereço antigo começa com a lista vazia no novo, porque o navegador guarda a lista por endereço.
2. **14256 Tapete de silicone para comedouros sem foto.** Em 06/10/2026 entraram no ar 64 dos 65 produtos novos da Its Pet, com as fotos da pasta "Fotos 2" (pendrive ADK), até 3 por produto, PNG de fundo transparente convertido para fundo branco. Só o 14256 ficou de fora porque não veio foto (e está com estoque zero). Quando a foto chegar: `python3 src/fotos_lote.py "/pasta" 14256`, build e push. As fotos dos novos são de fundo branco e várias mostram o mesmo item em cores diferentes; se forem cores sortidas, vale colocar "cores sortidas" no campo `x` para aparecer a etiqueta no card.
3. Ajustes de filtros e categorias que a Gerência Comercial ia passar (Cães e Gatos feito em 26/10/2026).
4. Banner de cookies: o site não tem. Se entrar, ligar o Consent Mode já preparado no `analytics.js` (`consentDefault` e `consentGrant`).
5. Contato perdido: resolvido em 03/11/2026 (ver "Uma vendedora só e cotação não enviada").
6. Teste do funil no GTM Preview num celular de verdade, pelo gerente de tráfego.
7. Confirmar a política v1.3 (descontos e parcelamento) mostrada na gaveta "Descontos e condições".

## Como conferir os produtos contra o ERP

Conector Teia (banco erp-producao, connection_id 1). Importados próprios: `produto.cd_fabric IN ('ITS IM','FUNFOR')` e `ativo = 1`. Em 06/10/2026 eram 281 ativos: 216 no catálogo e os 65 do item 2 das pendências. Estoque na tabela `estoque` (campo `qtde`).
