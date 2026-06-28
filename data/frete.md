# Frete

## Visão geral

O módulo de frete calcula as opções de entrega disponíveis para um pedido. Ele considera CEP de origem, CEP de destino, dimensões do produto, peso, estoque, seller, transportadora, doca, política de entrega, prazos, custos e restrições regionais.

Problemas de frete são comuns em e-commerces porque dependem de dados cadastrais e integrações externas. Um produto pode estar visível na loja, mas não retornar frete se não tiver dimensões cadastradas, se o seller não tiver estoque disponível ou se a transportadora não atender o CEP informado.

## Elementos envolvidos no cálculo de frete

- SKU.
- Seller.
- Estoque disponível.
- CEP de destino.
- CEP de origem.
- Peso do produto.
- Altura, largura e comprimento.
- Cubagem.
- Transportadora.
- Doca.
- Política de entrega.
- Janela de entrega.
- Regras de restrição regional.
- Integração com gateway logístico.

## Problemas comuns

### Frete não retorna para um CEP

Possíveis causas:

- CEP fora da área de cobertura.
- Transportadora inativa.
- Política de entrega sem vínculo com a doca correta.
- Produto sem peso ou dimensões.
- SKU sem estoque no seller selecionado.
- Seller não atende a região.
- Gateway logístico fora do ar.
- Regra de frete com faixa de peso ou preço incompatível.

Validações recomendadas:

1. Confirmar se o CEP existe e está no formato correto.
2. Simular com outro CEP da mesma região.
3. Verificar se o SKU tem peso e dimensões cadastradas.
4. Confirmar estoque disponível no seller.
5. Validar se a transportadora está ativa.
6. Verificar se a política de entrega cobre o CEP.
7. Consultar logs da integração logística.
8. Testar com produto simples, sem kit ou bundle.

### Prazo exibido está menor que o prazo real

Possíveis causas:

- Transportadora retornando prazo menor que o operacional.
- Tempo de manuseio não configurado.
- Doca sem prazo adicional.
- Integração logística retornando SLA incorreto.
- Regra de contingência ausente.

Soluções possíveis:

- Adicionar prazo de manuseio na política de entrega.
- Ajustar prazo adicional na doca.
- Criar transportadora intermediária com prazo maior.
- Configurar regra de contingência quando a integração falhar.
- Solicitar ajuste ao gateway logístico quando o prazo vier diretamente da API.

### Frete aparece no produto, mas não aparece no checkout

Possíveis causas:

- Diferença de seller entre página de produto e checkout.
- Produto alterado no carrinho após cálculo.
- Promoção ou cupom alterando a política comercial.
- Sessão com dados antigos.
- Carrinho com combinação de produtos incompatível.
- Restrição por marketplace.

Validações recomendadas:

1. Comparar o seller exibido na PDP com o seller do carrinho.
2. Limpar carrinho e montar novamente.
3. Testar sem cupom.
4. Testar apenas com um item.
5. Validar se todos os itens do carrinho possuem entrega para o mesmo CEP.
6. Verificar se existe produto de marketplace misturado com produto próprio.

## Estratégia de diagnóstico

Para investigar falha de frete, use a seguinte ordem:

1. Validar dados do SKU.
2. Validar estoque e seller.
3. Validar CEP.
4. Validar transportadora.
5. Validar política de entrega.
6. Validar integração externa.
7. Validar comportamento no checkout.

Essa ordem reduz ruído, porque começa nos dados mais básicos e avança para dependências externas.

## Dados necessários para análise

- SKU ou link do produto.
- Seller usado.
- CEP de destino.
- Quantidade do produto.
- Print da simulação.
- Horário do teste.
- Ambiente testado.
- Transportadora esperada.
- Resultado esperado.
- Resultado obtido.

## Exemplos de perguntas

Pergunta: “O frete não aparece para um CEP específico. O que validar?”

Resposta esperada:

Valide primeiro se o SKU possui peso, altura, largura e comprimento cadastrados. Depois confirme estoque disponível no seller que está sendo usado no carrinho. Em seguida, teste se a transportadora ativa cobre o CEP informado e se a política de entrega está vinculada à doca correta. Se a loja usa gateway logístico, consulte os logs da integração para verificar se houve timeout ou retorno vazio.

Pergunta: “O prazo da transportadora está atrasando. Posso aumentar o prazo?”

Resposta esperada:

Depende de onde o prazo é calculado. Se o prazo vem de uma configuração interna da plataforma, é possível ajustar prazo de manuseio, doca ou política de entrega. Se o prazo vem diretamente de uma API logística externa, o ideal é validar se há campo de prazo adicional na plataforma ou criar uma regra intermediária de contingência. Caso contrário, o ajuste deve ser solicitado ao provedor logístico.
