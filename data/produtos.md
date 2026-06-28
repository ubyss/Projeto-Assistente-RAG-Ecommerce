# Produtos

## Visão geral

O cadastro de produtos define como os itens aparecem na loja, na busca, nas vitrines e no checkout. Um produto pode estar cadastrado no painel administrativo, mas ainda assim não aparecer para o cliente se faltar preço, estoque, seller, categoria, política comercial ou indexação.

Em plataformas de e-commerce, é comum separar Produto e SKU. O Produto representa o item comercial, enquanto o SKU representa uma variação comprável, como tamanho, cor, voltagem ou modelo.

## Diferença entre Produto e SKU

Produto:

- Nome comercial.
- Descrição.
- Marca.
- Categoria.
- Especificações gerais.
- Imagens principais.
- Status de ativação.

SKU:

- Variação comprável.
- Preço.
- Estoque.
- Peso e dimensões.
- EAN ou código interno.
- Seller.
- Imagens específicas.
- Disponibilidade.

## Produto não aparece na loja

Possíveis causas:

- Produto inativo.
- SKU inativo.
- Produto sem categoria.
- Produto sem preço.
- Produto sem estoque.
- Produto sem seller ativo.
- Produto fora da política comercial.
- Produto ainda não indexado.
- Produto bloqueado por regra de visibilidade.
- Produto indisponível para o canal atual.

Validações recomendadas:

1. Confirmar se produto e SKU estão ativos.
2. Verificar se existe preço cadastrado.
3. Confirmar estoque disponível.
4. Validar seller vinculado.
5. Confirmar categoria ativa.
6. Conferir se o produto pertence à política comercial correta.
7. Forçar ou aguardar reindexação, se aplicável.
8. Testar acesso direto pela URL do produto.

## Produto aparece na busca, mas não aparece na vitrine

Possíveis causas:

- Vitrine usa coleção específica.
- Produto fora da coleção.
- Filtro da vitrine exclui produto sem estoque.
- Componente da vitrine limita quantidade de itens.
- Regra de ordenação prioriza outros produtos.
- Cache antigo.
- Produto não atende critério de categoria, marca ou cluster.

Validações recomendadas:

1. Verificar a origem da vitrine.
2. Confirmar se o produto está na coleção usada.
3. Testar a mesma coleção via busca.
4. Limpar cache.
5. Confirmar se a vitrine exige estoque disponível.
6. Verificar se a vitrine usa filtro por seller ou política comercial.

## Produto sem preço

Possíveis causas:

- Preço não cadastrado.
- Preço cadastrado em tabela incorreta.
- Política comercial diferente da esperada.
- Preço expirado.
- Regra de preço depende de quantidade mínima.
- Seller não possui preço para o SKU.
- Cache de preço desatualizado.

Validações recomendadas:

1. Conferir tabela de preço do SKU.
2. Validar política comercial ativa.
3. Verificar seller do produto.
4. Testar produto em ambiente anônimo.
5. Conferir se existe promoção removendo ou sobrescrevendo preço.
6. Consultar endpoint ou painel de preço.

## Produto sem estoque

Possíveis causas:

- Estoque zerado.
- Estoque reservado por pedidos pendentes.
- Estoque cadastrado em doca errada.
- Seller sem inventário disponível.
- Produto com estoque apenas em canal diferente.
- Sincronização de estoque atrasada.

Validações recomendadas:

1. Conferir inventário do SKU.
2. Validar seller.
3. Confirmar doca e centro de distribuição.
4. Verificar pedidos pendentes ou reservas.
5. Testar atualização manual de estoque.
6. Conferir logs da integração de ERP, se existir.

## Dados mínimos para cadastro de produto

Para que um SKU possa ser vendido, ele deve ter:

- Produto ativo.
- SKU ativo.
- Nome.
- Categoria.
- Preço.
- Estoque.
- Seller.
- Peso.
- Altura.
- Largura.
- Comprimento.
- Imagem.
- Política comercial compatível.

## Exemplo de resposta esperada do assistente

Pergunta: “Cadastrei um produto, mas ele não aparece no site. O que pode ser?”

Resposta esperada:

Verifique se o produto e o SKU estão ativos, se existe preço cadastrado na política comercial correta e se há estoque disponível para o seller usado pela loja. Também confirme se o produto está vinculado a uma categoria ativa e se já foi indexado. Caso ele apareça por URL direta, mas não em vitrines, valide a coleção ou regra usada pela vitrine.
