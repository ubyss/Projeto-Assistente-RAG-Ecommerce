# Marketplace

## Visão geral

Marketplace é um modelo em que uma loja vende produtos de múltiplos sellers. A operação pode combinar produtos próprios e produtos de terceiros no mesmo catálogo, permitindo ampliar variedade, estoque e cobertura regional.

Em uma arquitetura de marketplace, o sistema precisa coordenar catálogo, preço, estoque, entrega, pedidos, comissões, repasse financeiro, atendimento e regras comerciais entre seller e marketplace.

## Componentes de um marketplace

- Marketplace ou loja principal.
- Sellers parceiros.
- Catálogo compartilhado.
- Política comercial.
- Estoque por seller.
- Preço por seller.
- Regras de comissionamento.
- SLA por seller.
- Split de pedido.
- Integração com ERP.
- Integração logística.
- Atendimento e pós-venda.

## Fluxo básico de venda

1. Cliente acessa a loja.
2. Sistema exibe ofertas de um ou mais sellers.
3. Cliente adiciona produto ao carrinho.
4. Checkout calcula entrega e pagamento.
5. Pedido é criado.
6. Pedido pode ser dividido por seller.
7. Cada seller recebe sua parte do pedido.
8. Marketplace acompanha status e atendimento.

## Problemas comuns

### Pedido dividido entre sellers

Em marketplace, é comum que um carrinho com itens de sellers diferentes gere pedidos separados. Isso ocorre porque cada seller possui operação, estoque, entrega e faturamento próprios.

Possíveis impactos:

- Cliente recebe mais de um pacote.
- Cada seller tem prazo de entrega diferente.
- O pedido pode aparecer dividido no OMS.
- Cancelamento pode afetar apenas parte do pedido.
- Atendimento precisa identificar qual seller é responsável por cada item.

### Produto de seller terceiro não aparece

Possíveis causas:

- Seller inativo.
- Oferta não aprovada.
- Produto sem preço.
- Produto sem estoque.
- Produto fora da política comercial.
- Produto sem categoria válida.
- Falha na integração de catálogo.
- Produto ainda não indexado.

Validações recomendadas:

1. Verificar status do seller.
2. Conferir status da oferta.
3. Validar preço e estoque.
4. Confirmar categoria do produto.
5. Verificar política comercial.
6. Consultar logs de integração.
7. Testar busca direta pelo SKU.

### Produto próprio e produto marketplace no mesmo carrinho

Possíveis riscos:

- Fretes diferentes.
- SLAs diferentes.
- Regras promocionais incompatíveis.
- Pedido dividido.
- Seller sem forma de entrega para o CEP.
- Cancelamento parcial.

Validações recomendadas:

1. Testar cada produto isoladamente.
2. Testar os produtos juntos no carrinho.
3. Comparar SLAs por seller.
4. Validar promoções aplicadas.
5. Conferir se o checkout suporta múltiplos sellers.

## Integrações comuns

Marketplaces costumam integrar com:

- ERP.
- Hub de marketplace.
- Gateway de pagamento.
- Antifraude.
- Transportadoras.
- Sistema de nota fiscal.
- Sistema de atendimento.
- Ferramenta de conciliação financeira.

## Boas práticas

- Manter seller, preço e estoque sincronizados.
- Criar monitoramento para falhas de integração.
- Definir política clara de SLA por seller.
- Exibir vendedor responsável para o cliente.
- Documentar responsabilidade de atendimento.
- Evitar misturar regras promocionais incompatíveis.
- Validar split de pedido em cenários com múltiplos sellers.

## Dados necessários para análise

- ID do pedido.
- Seller de cada item.
- SKU de cada item.
- Status do pedido.
- Status de pagamento.
- Status de entrega.
- Política comercial.
- CEP usado.
- Evidência do comportamento observado.

## Exemplo de resposta esperada do assistente

Pergunta: “Por que o pedido foi separado em dois pedidos?”

Resposta esperada:

Isso pode acontecer quando o carrinho possui itens vendidos por sellers diferentes. Cada seller pode ter estoque, entrega e faturamento próprios, então a plataforma divide o pedido para permitir processamento independente. Para validar, compare o seller de cada item no pedido, os SLAs de entrega e a política comercial aplicada.
