# Integrações

## Visão geral

Integrações conectam a plataforma de e-commerce a sistemas externos, como ERP, gateway de pagamento, antifraude, transportadoras, hubs de marketplace, CRM, ferramentas de marketing, sistemas fiscais e serviços de atendimento.

Falhas de integração podem causar atrasos, inconsistência de dados, pedidos não sincronizados, estoque incorreto, pagamento sem retorno, frete indisponível ou erro no checkout.

## Tipos de integração

### API síncrona

A aplicação envia uma requisição e espera resposta imediata.

Exemplos:

- Cálculo de frete em tempo real.
- Validação de cupom.
- Criação de transação de pagamento.
- Consulta de estoque.

Riscos:

- Timeout.
- Latência alta.
- Dependência direta de disponibilidade externa.
- Bloqueio da experiência do usuário quando a API falha.

### API assíncrona

A aplicação envia ou recebe dados por eventos, filas ou webhooks.

Exemplos:

- Atualização de status de pedido.
- Confirmação de pagamento.
- Emissão de nota fiscal.
- Atualização de estoque pelo ERP.

Riscos:

- Evento perdido.
- Duplicidade de evento.
- Processamento fora de ordem.
- Falha de retry.

### Integração por arquivo

A troca ocorre por arquivos CSV, XML, TXT ou planilhas.

Exemplos:

- Carga de catálogo.
- Atualização de preço.
- Atualização de estoque.

Riscos:

- Arquivo fora do layout esperado.
- Encoding incorreto.
- Dados incompletos.
- Processamento manual sujeito a erro.

## Problemas comuns

### Timeout de API

Possíveis causas:

- Serviço externo instável.
- Endpoint lento.
- Volume alto de requisições.
- Falta de cache.
- Falta de fila.
- Payload grande.
- Ausência de retry controlado.

Validações recomendadas:

1. Confirmar horário do erro.
2. Verificar endpoint afetado.
3. Medir tempo médio de resposta.
4. Conferir status do serviço externo.
5. Validar se o erro é intermitente ou constante.
6. Verificar logs de timeout.
7. Testar payload menor.
8. Validar limites de rate limit.

### Erro 401 ou 403

Possíveis causas:

- Token inválido.
- Token expirado.
- Credencial incorreta.
- Permissão insuficiente.
- Ambiente incorreto.
- IP não autorizado.
- Escopo ausente.

Validações recomendadas:

1. Confirmar credenciais usadas.
2. Verificar ambiente, produção ou homologação.
3. Validar escopos e permissões.
4. Confirmar se o token expirou.
5. Verificar allowlist de IP.
6. Testar chamada mínima autenticada.

### Erro 429 ou muitas requisições

Possíveis causas:

- Ausência de cache.
- Loop no front-end.
- Polling agressivo.
- Retry sem backoff.
- Chamadas duplicadas por renderização.
- Alto volume em horário de pico.

Soluções recomendadas:

- Implementar cache.
- Usar debounce ou throttle.
- Remover chamadas duplicadas.
- Implementar retry com backoff exponencial.
- Usar fila para tarefas assíncronas.
- Consolidar múltiplas chamadas em uma única requisição.
- Monitorar taxa de erro por endpoint.

### Webhook não chega

Possíveis causas:

- URL de callback incorreta.
- Serviço de destino fora do ar.
- Certificado inválido.
- Firewall bloqueando requisição.
- Assinatura inválida.
- Timeout no recebimento.
- Evento não habilitado.

Validações recomendadas:

1. Confirmar URL configurada.
2. Validar certificado HTTPS.
3. Verificar logs do remetente e do receptor.
4. Confirmar se o evento está habilitado.
5. Testar callback manual.
6. Verificar assinatura e segredo compartilhado.

## Boas práticas de integração

- Nunca expor chaves no front-end.
- Usar variáveis de ambiente para tokens.
- Aplicar retry com limite.
- Usar backoff exponencial.
- Criar logs com correlation ID.
- Tratar idempotência em webhooks.
- Validar payload antes de processar.
- Separar ambientes de homologação e produção.
- Monitorar latência, erro e volume.
- Documentar contratos de API.

## Dados necessários para análise

- Endpoint chamado.
- Método HTTP.
- Payload enviado.
- Status code retornado.
- Resposta da API.
- Data e horário da tentativa.
- Ambiente.
- Correlation ID ou request ID.
- Evidência em log.
- Sistema de origem e destino.

## Exemplo de resposta esperada do assistente

Pergunta: “Minha integração começou a retornar erro 429. O que pode ser?”

Resposta esperada:

Erro 429 indica excesso de requisições. Verifique se existe loop no front-end, polling agressivo, retry sem backoff ou chamadas duplicadas causadas por renderizações. A correção recomendada é implementar cache, debounce ou throttle, além de retry com backoff exponencial e limite máximo de tentativas. Também é importante consultar a política de rate limit da API afetada.
