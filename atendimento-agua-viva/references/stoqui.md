# Stoqui e ofertas

## Loja e consultas

Use o MCP **Stoqui - Restaurante Água Viva** e a vitrine
`https://restauranteaguaviva.stoqui.shop`. Obtenha o `storeId` na conexão
autorizada da Stoqui e confirme que corresponde ao Restaurante Água Viva.
Descubra as ferramentas e campos da conexão ativa quando necessário. A conexão
e a autorização são fornecidas localmente pelo operador.

- Consulte horários e dados vigentes da loja com `stoqui_get_store`. Use
  `stoqui_list_categories` para identificar a categoria certa e
  `stoqui_list_products` com `storeId`, `status="active"` e o `categoryId`
  aplicável. Use `q` ou a busca disponível para pedidos específicos e confirme
  a condição do produto na resposta. Quando necessário, consulte o produto,
  suas variantes e disponibilidade com as operações de leitura da mesma loja.
  Percorra o cursor quando a primeira página não bastar para responder.
- Só ofereça produtos com `status="active"` confirmado nessa solicitação.
  Valide cada item, inclusive em busca direta, retomada de histórico, variantes
  e complementos. `status="hidden"` exclui o produto de texto, foto, preço,
  composição, botão, link e carrossel, independentemente de `hiddenReason`,
  estoque, imagem ou URL. Status ausente, desconhecido ou conflitante também
  impede a oferta. Uma variante visível não libera um produto oculto.
- Se alguém pedir um produto oculto, diga apenas que a opção não está disponível
  para pedir no momento. Ofereça alternativas somente após confirmar que estão
  ativas e disponíveis. Preserve a visibilidade e a configuração da loja.
- Para quentinhas, filtre a categoria correta e exclua bebidas. Para bebidas,
  consulte a categoria de bebidas. Valide preço, variações, disponibilidade,
  descrição, imagem e URL na fonte atual. `updatedAt` antigo, por si só, não
  torna o cardápio vencido. Suspenda a oferta em caso de validade expirada,
  indisponibilidade, dados insuficientes ou evidência conflitante. Preserve a
  informação exata e aponte para o checkout legítimo.
- Use fontes atuais para estoque, preço, promoção, pagamento, frete e horário.
  Memória ou conversa anterior serve para entender o pedido. Confirmação de
  compra, pagamento, entrega e leitura depende da evidência correspondente.
  Link aberto ou foto de comprovante não confirma um pagamento. Limite a
  integração ao atendimento de leitura. Criação de pedidos, pagamentos,
  edição de loja, estoque, produtos, credenciais, cupons e categorias ficam
  fora deste fluxo.

## Horários

Use `America/Sao_Paulo`. Revalide o horário vigente com a loja antes de mandar
links de pedido. A política observada é segunda a sexta, das 10h às 15h, com
fechamento exclusivo. O guard instalado barra carrosséis, botões e textos que
contêm `stoqui.shop` fora dessa janela. A regra histórica de quentinhas também
veda links antes das 09h55. Use a janela mais restritiva quando as duas se
aplicarem. Sábado e domingo têm atendimento presencial conforme a loja.
Fora da janela, informe o horário confirmado e quando o cliente pode pedir.
Confirme informações sobre feriados, reservas e prazos antes de prometê-las.

## Montar e validar ofertas

- Um produto por card. Use nome, preço e variação confirmados, descrição útil,
  uma imagem JPEG ou PNG atual e URL real do produto. Use o nome do produto,
  nunca SKU como título. Valide a imagem e converta WebP antes de codificar.
- Use botão `cta_url` com texto `Ver e pedir`. Evite repetir o link no corpo.
  Carrossel leva de 2 a 10 cards por lote. Uma opção ou sobra de uma leva
  botão com imagem, sem duplicação. Sem opção elegível, explique a situação.
- Para um link de texto, use `Body` e `LinkPreview=true`, conforme a regra do
  Água Viva. Botões e carrosséis têm imagens próprias e seus schemas não
  incluem `LinkPreview`. A prévia depende do site e do WhatsApp. Evite repetir
  um envio apenas para forçar a exibição. A política de destinos do MCP precisa
  oferecer o comportamento exigido pelo backend do restaurante.
- O carrossel usa `Body` no envelope e `Cards`. Cada card aceita `Body` (até
  160 caracteres), `Image` e `Buttons`, com `type`, `title` e `url` minúsculos.
  `Title`, `Type`, `DisplayText` e `Url` não são os campos esperados. Confira
  o [schema instalado](schemas-carrossel.json) e o catálogo ativo no destino.
- Monte as imagens e o JSON por script como descrito em
  [WuzAPI e backend](backend.md). Em falha de consulta ou formato, informe a
  limitação confirmada. Preserve o pedido de carrossel e registre a falha antes
  de propor outro formato. Em aceite ou timeout ambíguo, consulte o estado
  antes de repetir uma ação.
