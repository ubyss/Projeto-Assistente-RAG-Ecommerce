# Erros comuns

## Visão geral

Este documento reúne erros frequentes em operações de e-commerce e orientações de diagnóstico. O objetivo é ajudar o suporte técnico a identificar causa provável, coletar evidências e propor próximos passos.

## Erros HTTP

### 400 Bad Request

Significa que a requisição foi enviada com dados inválidos ou incompletos.

Possíveis causas:

- Payload em formato incorreto.
- Campo obrigatório ausente.
- Valor fora do padrão esperado.
- JSON inválido.
- Parâmetro mal formatado.

Próximos passos:

1. Validar payload enviado.
2. Conferir documentação da API.
3. Testar requisição mínima.
4. Verificar mensagem retornada no body.

### 401 Unauthorized

Significa que a requisição não possui autenticação válida.

Possíveis causas:

- Token ausente.
- Token inválido.
- Token expirado.
- Chave de API incorreta.

Próximos passos:

1. Gerar novo token.
2. Confirmar header de autenticação.
3. Validar ambiente correto.
4. Verificar se a credencial foi revogada.

### 403 Forbidden

Significa que o usuário ou token foi reconhecido, mas não tem permissão para executar a ação.

Possíveis causas:

- Perfil sem permissão.
- Escopo insuficiente.
- Acesso bloqueado ao recurso.
- IP fora da allowlist.
- Conta não vinculada ao ambiente.

Próximos passos:

1. Verificar permissões do usuário.
2. Confirmar escopos da chave.
3. Validar vínculo da conta com a loja.
4. Testar com usuário administrador.
5. Conferir allowlist de IP.

### 404 Not Found

Significa que o recurso não foi encontrado.

Possíveis causas:

- URL incorreta.
- ID inexistente.
- Produto removido.
- Endpoint de ambiente errado.
- Recurso não publicado.

Próximos passos:

1. Validar URL.
2. Confirmar ID do recurso.
3. Conferir ambiente.
4. Testar consulta direta no painel ou API.

### 409 Conflict

Significa que a requisição conflita com o estado atual do recurso.

Possíveis causas:

- Tentativa de criar item duplicado.
- Atualização concorrente.
- Pedido já processado.
- Status incompatível.

Próximos passos:

1. Verificar se o recurso já existe.
2. Confirmar status atual.
3. Evitar reprocessamento duplicado.
4. Implementar idempotência quando aplicável.

### 429 Too Many Requests

Significa que o limite de requisições foi excedido.

Possíveis causas:

- Muitas chamadas em curto intervalo.
- Loop de requisições.
- Falta de cache.
- Retry sem controle.

Próximos passos:

1. Reduzir frequência das chamadas.
2. Implementar cache.
3. Usar backoff exponencial.
4. Validar limites da API.
5. Identificar origem do volume excessivo.

### 500 Internal Server Error

Significa erro interno no servidor.

Possíveis causas:

- Falha temporária do serviço.
- Exceção não tratada.
- Integração externa indisponível.
- Dados inesperados.

Próximos passos:

1. Repetir o teste após alguns minutos.
2. Conferir logs internos.
3. Verificar status do serviço.
4. Isolar payload que causa erro.
5. Abrir chamado com evidências.

## Erros funcionais

### Produto não aparece

Causa provável:

- Produto inativo, sem preço, sem estoque, sem seller ou fora da política comercial.

Próximos passos:

- Validar cadastro do produto, SKU, preço, estoque, seller, categoria e indexação.

### Frete não calcula

Causa provável:

- CEP sem cobertura, produto sem dimensões, seller sem estoque ou transportadora inativa.

Próximos passos:

- Validar SKU, CEP, seller, estoque, transportadora e política de entrega.

### Pagamento negado

Causa provável:

- Recusa do banco, antifraude, gateway instável ou dados de cartão inválidos.

Próximos passos:

- Conferir código de retorno, transação no gateway e status do antifraude.

### Pedido não aparece no OMS

Causa provável:

- Pedido não foi criado, ficou incompleto ou houve falha na confirmação de pagamento.

Próximos passos:

- Verificar transação, carrinho, logs do checkout e pedidos incompletos.

### Login não funciona

Causa provável:

- Sessão inválida, token expirado, bloqueio de cookies ou instabilidade no provedor de identidade.

Próximos passos:

- Testar aba anônima, limpar cookies, validar retorno de autenticação e conferir console.

## Classificação de severidade

Baixa:

- Afeta apenas um produto, um usuário ou um cenário específico sem impacto financeiro relevante.

Média:

- Afeta múltiplos usuários ou uma funcionalidade importante, mas existe contorno temporário.

Alta:

- Afeta conversão, checkout, pagamento, pedidos ou grande volume de usuários.

Crítica:

- Loja indisponível, checkout parado, vazamento de dados, pagamentos duplicados ou erro generalizado em produção.

## Exemplo de resposta esperada do assistente

Pergunta: “Estou recebendo 403 ao acessar o admin da loja white label. O que validar?”

Resposta esperada:

Erro 403 indica que o usuário ou token foi reconhecido, mas não possui permissão para o recurso. Valide se o usuário tem perfil de acesso adequado na loja white label, se a conta está vinculada ao ambiente correto e se os escopos necessários estão habilitados. Também vale testar com um usuário administrador e confirmar se não existe bloqueio por IP ou política de segurança.
