# Políticas de suporte

## Objetivo

Este documento define diretrizes para atendimento técnico em uma operação de e-commerce. O objetivo é padronizar triagem, coleta de evidências, priorização, comunicação com o cliente e encaminhamento para times responsáveis.

## Princípios de atendimento

- Entender o problema antes de propor solução.
- Coletar evidências objetivas.
- Reproduzir o erro quando possível.
- Separar hipótese de fato confirmado.
- Registrar passos executados.
- Informar impacto e severidade.
- Evitar expor dados sensíveis.
- Manter comunicação clara e rastreável.

## Classificação inicial

Todo chamado deve ser classificado por:

- Categoria.
- Severidade.
- Ambiente afetado.
- Impacto comercial.
- Frequência.
- Reprodutibilidade.
- Sistema responsável.

Categorias sugeridas:

- Checkout.
- Frete.
- Pagamento.
- Produto.
- Seller.
- Marketplace.
- Integração.
- Login.
- Performance.
- Layout.
- Segurança.

## Severidade

### Baixa

Problema isolado, sem impacto direto em venda ou operação crítica.

Exemplos:

- Ajuste visual pequeno.
- Dúvida de configuração.
- Erro em produto específico sem volume relevante.

Prazo sugerido:

- Até 5 dias úteis.

### Média

Problema afeta funcionalidade importante, mas existe contorno.

Exemplos:

- Produto específico sem frete.
- Seller específico sem oferta.
- Integração com erro intermitente.

Prazo sugerido:

- Até 2 dias úteis.

### Alta

Problema afeta conversão, operação ou vários usuários.

Exemplos:

- Pagamento negado em volume alto.
- Frete indisponível para região relevante.
- Busca sem retornar produtos.
- Falha em integração crítica.

Prazo sugerido:

- Atendimento prioritário no mesmo dia útil.

### Crítica

Problema impede venda ou representa risco de segurança.

Exemplos:

- Checkout indisponível.
- Loja fora do ar.
- Vazamento de dados.
- Pagamentos duplicados.
- Pedido criado com valor incorreto.

Prazo sugerido:

- Atendimento imediato.

## Dados mínimos por categoria

### Checkout

- URL da loja.
- E-mail usado no teste.
- SKU.
- CEP.
- Meio de pagamento.
- Print ou vídeo.
- Horário da tentativa.
- Mensagem de erro.

### Frete

- SKU.
- CEP.
- Seller.
- Quantidade.
- Transportadora esperada.
- Print da simulação.
- Resultado esperado e obtido.

### Produto

- ID do produto.
- ID do SKU.
- Categoria.
- Seller.
- Política comercial.
- Link do produto.
- Evidência da ausência na loja.

### Seller

- Nome ou ID do seller.
- SKU afetado.
- Política comercial.
- CEP testado.
- Oferta esperada.
- Oferta retornada.

### Integração

- Endpoint.
- Método HTTP.
- Payload.
- Status code.
- Resposta da API.
- Horário.
- Ambiente.
- Request ID ou correlation ID.

## Comunicação com o cliente

Boas práticas:

- Evitar termos vagos como “deve ser instabilidade” sem evidência.
- Informar claramente o que foi validado.
- Separar próximos passos por responsabilidade.
- Pedir dados objetivos quando a evidência for insuficiente.
- Confirmar se o erro ocorre em produção, homologação ou ambos.
- Evitar linguagem acusatória.

Modelo de resposta:

Recebemos o caso e iniciamos a análise. Para avançar, precisamos confirmar alguns dados: SKU afetado, CEP usado no teste, horário aproximado da tentativa e evidência em print ou vídeo. Com essas informações, vamos validar produto, seller, estoque, frete e comportamento no checkout.

## Quando escalar

Escalar para desenvolvimento quando:

- Há erro reproduzível no front-end.
- Existe exceção em console relacionada à customização.
- Uma alteração recente pode ter causado regressão.
- O comportamento esperado não pode ser ajustado por configuração.

Escalar para plataforma quando:

- Erro ocorre em recurso nativo.
- Não há customização envolvida.
- Logs indicam falha interna.
- O problema ocorre em múltiplas lojas ou ambientes.

Escalar para provedor externo quando:

- Gateway retorna erro.
- API logística está indisponível.
- Antifraude recusa ou falha.
- ERP não envia dados esperados.

## Segurança e privacidade

- Não solicitar senha do cliente.
- Não compartilhar token em chamado público.
- Mascarar CPF, cartão, telefone e e-mail quando possível.
- Não incluir chaves de API em prints.
- Usar ambiente seguro para logs.
- Limitar acesso a dados sensíveis.
- Remover dados pessoais em bases usadas para teste.

## Exemplo de triagem estruturada

```json
{
  "categoria": "Frete",
  "severidade": "media",
  "ambiente": "producao",
  "impacto": "cliente nao consegue visualizar entrega para um CEP especifico",
  "dados_necessarios": ["SKU", "CEP", "seller", "print da simulacao"],
  "proximos_passos": ["validar dimensoes do SKU", "confirmar estoque", "testar cobertura da transportadora"]
}
```
