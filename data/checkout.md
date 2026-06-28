# Checkout

## Visão geral

O checkout é a etapa final da jornada de compra em uma loja virtual. Ele concentra informações de carrinho, identificação do cliente, endereço, entrega, pagamento, cupons, descontos e confirmação do pedido. Por isso, falhas no checkout costumam ter impacto direto na conversão da loja.

Em uma operação de e-commerce, o checkout depende de múltiplos serviços: catálogo, estoque, política comercial, transportadoras, gateway de pagamento, antifraude, sessão do usuário e cálculo de preços. Quando uma dessas camadas falha, o usuário pode encontrar erros como botão de finalizar indisponível, frete não retornando, pagamento negado ou pedido não criado.

## Componentes principais

Um checkout funcional normalmente depende dos seguintes componentes:

- Carrinho com produtos válidos.
- Produto com preço, estoque e seller ativo.
- Cliente identificado ou fluxo de compra anônima habilitado.
- Endereço válido para cálculo de entrega.
- Transportadora ativa e compatível com o CEP.
- Forma de pagamento habilitada para a política comercial.
- Gateway de pagamento operacional.
- Antifraude configurado quando necessário.
- Sessão válida do usuário.
- Regras promocionais sem conflito.

## Problemas comuns

### Botão de finalizar compra não aparece

Possíveis causas:

- Carrinho vazio ou order form inválido.
- Produto sem estoque.
- Produto sem preço para a política comercial atual.
- Seller indisponível.
- Forma de entrega não selecionada.
- Forma de pagamento não disponível.
- Erro de sessão do usuário.
- Script customizado bloqueando a renderização do checkout.

Validações recomendadas:

1. Confirmar se o carrinho possui itens válidos.
2. Verificar se o produto tem preço e estoque.
3. Testar o mesmo produto em janela anônima.
4. Limpar cupons e promoções aplicadas.
5. Simular com outro CEP.
6. Testar com outro meio de pagamento.
7. Verificar erros no console do navegador.
8. Verificar se há customização recente no checkout.

### Checkout trava ao trocar cartão

Possíveis causas:

- Gateway de pagamento instável.
- Tokenização do cartão falhando.
- Script de compra rápida interferindo no fluxo nativo.
- Antifraude recusando a tentativa.
- Sessão expirada.
- Dados de pagamento incompletos.

Validações recomendadas:

1. Repetir o teste em aba anônima.
2. Testar com cartão de teste homologado.
3. Verificar se o erro aparece antes ou depois da chamada ao gateway.
4. Conferir logs do provedor de pagamento.
5. Desabilitar temporariamente scripts de terceiros para isolamento.
6. Confirmar se a loja está em ambiente de produção ou homologação.

### Pedido não é criado após pagamento

Possíveis causas:

- Pagamento aprovado no gateway, mas não confirmado na plataforma.
- Webhook de retorno indisponível.
- Antifraude em análise.
- Erro na criação do pedido.
- Timeout entre checkout e OMS.
- Configuração incorreta de afiliação de pagamento.

Validações recomendadas:

1. Consultar transação no gateway.
2. Verificar se existe pedido no OMS.
3. Conferir se há pedido incompleto ou abandonado.
4. Validar logs de webhook.
5. Comparar horário da tentativa com logs da plataforma.
6. Confirmar se o pagamento ficou autorizado, capturado, negado ou pendente.

## Diagnóstico por sintomas

| Sintoma | Causa provável | Próxima validação |
|---|---|---|
| Frete não aparece | Produto sem dimensões, transportadora inativa ou CEP fora de cobertura | Simular frete com SKU, CEP e seller |
| Pagamento negado | Gateway, antifraude ou dados do cartão | Verificar transação e código de retorno |
| Botão finalizar desabilitado | Carrinho incompleto ou sessão inválida | Revisar order form e console |
| Pedido duplicado | Reenvio de requisição ou instabilidade de retorno | Validar logs de criação de pedido |
| Cupom não aplica | Regra promocional incompatível | Conferir campanhas e condições |

## Dados necessários para abrir análise

Para analisar um problema de checkout, solicite:

- URL da loja.
- Data e horário aproximado do teste.
- E-mail do cliente usado no teste.
- Produto ou SKU usado.
- CEP usado.
- Meio de pagamento usado.
- Print ou vídeo do erro.
- Mensagem de erro exibida.
- Navegador e dispositivo.
- Número do pedido, se houver.
- ID da transação, se houver.

## Boas práticas

- Evitar customizações invasivas no checkout.
- Testar qualquer script de terceiro em homologação antes de publicar.
- Não manipular diretamente dados sensíveis de pagamento.
- Usar logs e evidências antes de assumir causa.
- Isolar variáveis: produto, CEP, pagamento, conta e navegador.
- Manter fallback para falhas de integrações externas.
- Monitorar quedas de conversão após mudanças no checkout.

## Exemplo de resposta esperada do assistente

Pergunta: “O cliente informou que o botão de finalizar compra não aparece. O que validar?”

Resposta esperada:

O primeiro passo é confirmar se o carrinho possui produto válido com preço, estoque e seller ativo. Depois, valide se há entrega disponível para o CEP informado e se existe forma de pagamento habilitada para a política comercial atual. Também é importante testar em aba anônima e verificar o console do navegador, pois scripts customizados no checkout podem bloquear a renderização do botão. Caso o problema persista, solicite SKU, CEP, e-mail usado no teste, horário da tentativa e prints ou vídeo do erro.
