# Sellers

## Visão geral

Seller é a entidade responsável por vender e, em muitos casos, entregar o produto dentro de uma operação de e-commerce. Uma loja pode vender produtos próprios e produtos de terceiros. Em cenários de marketplace, cada seller pode ter catálogo, estoque, preço, política comercial, SLA e regras específicas.

Problemas com seller podem causar ausência de preço, ausência de estoque, falha no cálculo de frete, produto invisível ou erro no checkout.

## Tipos de seller

### Seller próprio

É o seller principal da loja. Normalmente representa a operação direta da marca.

Características:

- Catálogo próprio.
- Estoque controlado internamente.
- Preço definido pela própria loja.
- Maior controle sobre entrega e atendimento.

### Seller terceiro

É um seller parceiro que vende dentro da loja.

Características:

- Pode ter preço próprio.
- Pode ter estoque próprio.
- Pode ter regras de entrega próprias.
- Pode exigir integração externa.
- Pode ter SLA diferente do seller principal.

### Seller white label

É um seller ou operação associada a uma loja espelhada, canal separado ou política comercial específica. Pode ser usado para criar experiências diferentes de venda, como lojas B2B, lojas regionais, programas de parceiro ou canais privados.

Características:

- Pode usar política comercial diferente.
- Pode ter catálogo filtrado.
- Pode exigir permissões específicas.
- Pode depender de compartilhamento de produto, preço e estoque.

## Produto não aparece para um seller

Possíveis causas:

- Seller não está ativo.
- Produto não foi associado ao seller.
- Seller não possui estoque.
- Seller não possui preço.
- Seller não atende a política comercial atual.
- Seller está bloqueado para a região do cliente.
- Produto não foi compartilhado com a operação white label.

Validações recomendadas:

1. Confirmar se o seller está ativo.
2. Verificar se o SKU possui vínculo com o seller.
3. Confirmar preço para o seller.
4. Confirmar estoque para o seller.
5. Validar política comercial usada no canal.
6. Testar o SKU em busca direta.
7. Conferir se o seller aparece no carrinho.

## Seller aparece na PDP, mas muda no checkout

Possíveis causas:

- Algoritmo de seleção automática de seller.
- Diferença de estoque entre sellers.
- Diferença de preço.
- Política de entrega mais vantajosa.
- Marketplace priorizando seller principal.
- Cache de oferta.

Validações recomendadas:

1. Comparar seller da página de produto com seller do carrinho.
2. Simular com quantidade 1.
3. Testar com CEP diferente.
4. Verificar se existe regra de seleção de seller.
5. Confirmar se o seller escolhido possui SLA válido.
6. Validar se a oferta retornada é a mesma esperada.

## Seller sem frete

Possíveis causas:

- Seller sem doca configurada.
- Seller sem política de entrega.
- Seller sem estoque no centro de distribuição correto.
- Transportadora não vinculada ao seller.
- CEP fora da cobertura do seller.
- Integração logística do seller indisponível.

Validações recomendadas:

1. Conferir docas vinculadas ao seller.
2. Validar política de entrega.
3. Confirmar estoque do SKU no seller.
4. Testar outro CEP.
5. Verificar se a transportadora atende a região.
6. Consultar logs da integração logística.

## Seller e política comercial

A política comercial define quais preços, produtos, condições e canais estão disponíveis em uma loja. Um seller pode estar ativo, mas não aparecer em determinado canal se não estiver associado à política comercial usada naquela navegação.

Problemas comuns:

- Produto visível no canal A e invisível no canal B.
- Preço diferente entre lojas.
- Frete disponível em uma política e indisponível em outra.
- Produto funcionando no admin, mas não na loja white label.

## Dados necessários para análise

- Nome ou ID do seller.
- SKU afetado.
- Política comercial usada.
- CEP testado.
- Ambiente testado.
- Link do produto.
- Print da oferta exibida.
- Resultado esperado.
- Resultado obtido.

## Exemplo de resposta esperada do assistente

Pergunta: “O produto aparece no admin, mas não aparece na loja white label. O que validar?”

Resposta esperada:

Verifique se o produto foi compartilhado com o seller ou canal white label, se existe preço e estoque para a política comercial usada pela loja e se o seller está ativo. Também confirme se a loja white label tem permissão para acessar o catálogo e se a oferta retorna seller, preço e SLA válidos. Quando há erro 403 no admin da white label, é necessário revisar permissões de usuário e vínculo da conta.
