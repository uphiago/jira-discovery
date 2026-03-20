# Jira Discovery — Como mapear um novo ambiente

Guia de comandos para descobrir todos os IDs e configurações necessários quando
for implantar em um novo Jira (cliente diferente, instância diferente, etc.).

Substitua as variáveis no topo antes de rodar qualquer comando:

```bash
JIRA_URL="https://SEU-DOMINIO.atlassian.net"
JIRA_EMAIL="seu@email.com"
JIRA_TOKEN="seu-api-token"
PROJECT="KAN"        # chave do projeto
ISSUE="KAN-1"        # qualquer ticket existente para inspeção
```

> **Dica zsh:** O API token pode conter `=` no meio. Sempre extraia do `.env` com `sed`:
> ```bash
> JIRA_TOKEN=$(grep JIRA_API_TOKEN api-poc/.env | sed 's/JIRA_API_TOKEN=//')
> ```
> Nunca use `cut -d= -f2` — ele corta na primeira `=` e trunca o token.

---

## 1. Verificar autenticação

```bash
curl -s "$JIRA_URL/rest/api/2/myself" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN"
```

Resposta esperada: JSON com `displayName`, `emailAddress`, `accountId`.
Se retornar `401`, token ou e-mail incorreto.

---

## 2. Listar projetos acessíveis

```bash
curl -s "$JIRA_URL/rest/api/2/project" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN"
```

Retorna array com `key`, `id`, `name` de cada projeto.
Anote o `key` do projeto que será usado (ex: `KAN`, `TI`, `ATEND`).

---

## 3. Listar issue types do projeto

```bash
curl -s "$JIRA_URL/rest/api/2/project/$PROJECT" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN"
```

O campo `issueTypes` lista os tipos disponíveis com `id` e `name`.
Esses são os tipos padrão do Jira (Task, Bug, Story, etc.) — diferentes dos
custom fields de tipo de chamado.

---

## 4. Inspecionar todos os campos de um ticket existente

O comando mais útil. Retorna o ticket completo com todos os `customfield_*` e seus valores atuais:

```bash
curl -s "$JIRA_URL/rest/api/2/issue/$ISSUE" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN"
```

Para ver só os campos (`fields`) de forma legível, filtre com Python:

```bash
curl -s "$JIRA_URL/rest/api/2/issue/$ISSUE" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" | python3 -m json.tool | grep -A2 "customfield_"
```

Para ver o nome legível de cada campo (label → customfield_XXXXX):

```bash
curl -s "$JIRA_URL/rest/api/2/issue/$ISSUE?expand=names" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for k, v in data.get('names', {}).items():
    print(f'{k:30} {v}')
"
```

Isso imprime algo como:
```
customfield_10119              Tipo do Chamado
customfield_10118              Prioridade
customfield_10152              Gerência
...
```

---

## 5. Descobrir valores aceitos por campos Select (dropdown)

Campos do tipo Select precisam de `{ "value": "..." }` na criação.
Para ver quais valores são válidos, use o create metadata:

```bash
curl -s "$JIRA_URL/rest/api/2/issue/createmeta?projectKeys=$PROJECT&expand=projects.issuetypes.fields" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" | python3 -c "
import sys, json
data = json.load(sys.stdin)
fields = data['projects'][0]['issuetypes'][0]['fields']
for field_id, field_data in fields.items():
    allowed = field_data.get('allowedValues', [])
    if allowed:
        values = [v.get('value') or v.get('name') for v in allowed]
        print(f'{field_id}: {values}')
"
```

Exemplo de saída:
```
customfield_10119: ['Relatório', 'Incidente', 'IncNewcon']
customfield_10118: ['Trivial', 'Urgente']
customfield_10155: ['Produção', 'Homologação']
```

> Se o projeto tiver múltiplos issue types, o metadata retorna por tipo.
> Itere sobre `issuetypes` se precisar cobrir todos.

---

## 6. Descobrir IDs de transição (colunas do Kanban)

```bash
curl -s "$JIRA_URL/rest/api/2/issue/$ISSUE/transitions" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for t in data['transitions']:
    print(f\"id: {t['id']:5}  nome: {t['name']}\")
"
```

Exemplo de saída:
```
id: 2     nome: Aberto
id: 3     nome: Validando
id: 4     nome: Reprovada
id: 5     nome: Aguardando Correção
id: 6     nome: Aprovada
```

Esses IDs vão para `TRANSITION` em `jira.service.ts`.

> Os IDs de transição são específicos por projeto e por instância —
> nunca assuma que serão os mesmos em clientes diferentes.

---

## 7. Listar labels existentes no projeto

```bash
curl -s "$JIRA_URL/rest/api/2/label?maxResults=100" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN"
```

Labels são texto livre no Jira — não precisam ser pré-cadastradas para serem usadas.
Este endpoint só lista as que já foram usadas ao menos uma vez.

---

## 8. Listar comentários de um ticket

```bash
curl -s "$JIRA_URL/rest/api/2/issue/$ISSUE/comment" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for c in data['comments']:
    print(f\"[{c['id']}] {c['author']['displayName']}: {c['body'][:80]}\")
"
```

---

## 9. Criar ticket de teste via arquivo JSON

Sempre use arquivo para evitar problemas de escaping no zsh com strings multiline:

```bash
# Cria o arquivo de payload
cat > /tmp/ticket-teste.json << 'EOF'
{
  "fields": {
    "project": { "key": "KAN" },
    "summary": "Ticket de teste",
    "issuetype": { "name": "Tarefa" },
    "customfield_10119": { "value": "Relatório" },
    "customfield_10118": { "value": "Urgente" }
  }
}
EOF

# Envia
curl -s -X POST "$JIRA_URL/rest/api/2/issue" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" \
  -H "Content-Type: application/json" \
  -d @/tmp/ticket-teste.json
```

Resposta: `{ "id": "10203", "key": "KAN-41", "self": "..." }`

---

## 10. Anexar arquivo (PDF) a um ticket

```bash
curl -s -X POST "$JIRA_URL/rest/api/2/issue/$ISSUE/attachments" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" \
  -H "X-Atlassian-Token: no-check" \
  -F "file=@/caminho/para/arquivo.pdf"
```

> O header `X-Atlassian-Token: no-check` é obrigatório para upload de anexos.

---

## 11. Executar uma transição (mudar status)

```bash
curl -s -X POST "$JIRA_URL/rest/api/2/issue/$ISSUE/transitions" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"transition": {"id": "3"}}'
```

---

## 12. Simular webhook localmente (sem esperar o Jira disparar)

Busca o ticket real e envia diretamente para a API local:

```bash
curl -s "$JIRA_URL/rest/api/2/issue/$ISSUE" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" | python3 -c "
import sys, json
issue = json.load(sys.stdin)
print(json.dumps({'webhookEvent': 'jira:issue_created', 'issue': issue}))
" > /tmp/webhook-simulado.json

curl -s -X POST http://localhost:3000/webhook \
  -H "Content-Type: application/json" \
  -d @/tmp/webhook-simulado.json
```

Para simular revalidação (issue_updated em "Aguardando Correção"):

```bash
curl -s "$JIRA_URL/rest/api/2/issue/$ISSUE" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" | python3 -c "
import sys, json
issue = json.load(sys.stdin)
issue['fields']['status'] = {'name': 'Aguardando Correção'}
print(json.dumps({'webhookEvent': 'jira:issue_updated', 'issue': issue}))
" > /tmp/webhook-revalidacao.json

curl -s -X POST http://localhost:3000/webhook \
  -H "Content-Type: application/json" \
  -d @/tmp/webhook-revalidacao.json
```

---

## 13. Buscar tickets por status (API v3)

> **ATENÇÃO:** O endpoint `GET /rest/api/2/search` foi removido pelo Jira Cloud.
> Use `POST /rest/api/3/search/jql` com body JSON.

```bash
curl -s -X POST "$JIRA_URL/rest/api/3/search/jql" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "jql": "project = KAN AND status = Aprovada ORDER BY created DESC",
    "fields": ["key","summary","status","customfield_10119"],
    "maxResults": 50
  }' | python3 -c "
import sys, json
data = json.load(sys.stdin)
for i in data.get('issues', []):
    f = i['fields']
    tipo = (f.get('customfield_10119') or {}).get('value', '?')
    status = f['status']['name']
    print(f\"{i['key']}  [{tipo}]  {status}  {f['summary'][:60]}\")
print(f\"Total: {data.get('total', 0)}\")
"
```

---

## 14. Limites de caracteres em campos de texto simples

Vários campos customizados têm limite de **255 caracteres**. Ao criar tickets
via API, use resumos curtos — o detalhamento vai na ET (PDF).

| Campo | Limite |
|---|---|
| `customfield_10160` (filtros) | 255 |
| `customfield_10163` (historicoRevisoes) | 255 |
| `customfield_10166` (acaoPaliativa) | 255 |
| `customfield_10167` (observacoes) | 255 |
| `customfield_10168` (casosDeTeste) | 255 |
| `customfield_10169` (descricaoErro) | 255 |
| `customfield_10170` (passosReproducao) | 255 |

Se a API retornar `"campo X não pode exceder 255 caracteres"`, encurte o valor.

---

## 15. Verificar tipo de projeto (next-gen vs classic)

Impacta diretamente no comportamento das transições e na API disponível.

```bash
curl -s "$JIRA_URL/rest/api/2/project/$PROJECT" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" | python3 -c "
import sys, json
d = json.load(sys.stdin)
print('style:', d.get('style'))           # next-gen ou classic
print('simplified:', d.get('simplified')) # True = team-managed
print('type:', d.get('projectTypeKey'))
"
```

| Resultado | Tipo | Implicação |
|---|---|---|
| `style: next-gen` | Team-managed | Transições disponíveis de qualquer status; sem workflows complexos |
| `style: classic` | Company-managed | Transições dependem do status atual; workflows configuráveis |

> **Importante:** Em projetos `next-gen`, todas as transições ficam disponíveis
> independente do status atual do ticket. Em `classic`, precisa verificar quais
> transições estão liberadas a partir de cada status.

---

## 16. Listar issue types nativos do Jira (diferentes dos custom fields)

O `issuetype` padrão do Jira (Tarefa, História, Bug, etc.) é diferente do
`customfield_10119` que usamos para classificar o tipo de ET.
Ao criar tickets, use o `issuetype` padrão correto para o projeto.

```bash
curl -s "$JIRA_URL/rest/api/2/issuetype" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" | python3 -c "
import sys, json
for t in json.load(sys.stdin):
    print(f\"id:{t['id']:8}  name:{t['name']}\")
"
```

> No projeto KAN atual usamos `{ "name": "Tarefa" }` para todos os tickets.
> Em outros projetos pode ser diferente — confirme com o create metadata (seção 5).

---

## 17. Listar tipos de custom fields (textfield vs select vs textarea)

Essencial para saber como enviar o valor na criação/edição:
- `textfield` → string direta, limite 255 chars
- `textarea` → string direta, sem limite de chars
- `select` → `{ "value": "opcao" }`
- `option` → `{ "value": "opcao" }` ou `{ "id": "10000" }`

```bash
curl -s "$JIRA_URL/rest/api/2/field" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" | python3 -c "
import sys, json
fields = json.load(sys.stdin)
custom = [f for f in fields if f.get('custom')]
for f in sorted(custom, key=lambda x: x['id']):
    schema = f.get('schema', {})
    ftype = schema.get('type','?')
    custom_type = schema.get('custom','').split(':')[-1]
    print(f\"{f['id']:25}  type:{ftype:12}  custom:{custom_type:25}  name:{f['name']}\")
"
```

---

## 18. Comentários: wiki markup (API v2) vs ADF (API v3)

O Jira suporta dois formatos de comentário dependendo da versão da API usada.

### API v2 — Wiki Markup (formato atual da api-poc)

```
{panel:title=Título|borderColor=#00875A|titleBGColor=#00875A|titleColor=white}
*(/) Texto em negrito*
[~accountid:ACCOUNT_ID]
{panel}
```

Prós: simples, legível no código.
Contras: renderização inconsistente em alguns clientes Jira; sem suporte nativo a listas estruturadas.

### API v3 — ADF (Atlassian Document Format)

Formato JSON nativo do Jira Cloud. Painéis nativos com tipos: `success`, `error`, `warning`, `info`.

```bash
curl -s -X POST "$JIRA_URL/rest/api/3/issue/$ISSUE/comment" \
  -u "$JIRA_EMAIL:$JIRA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "body": {
      "type": "doc",
      "version": 1,
      "content": [
        {
          "type": "panel",
          "attrs": { "panelType": "success" },
          "content": [
            { "type": "paragraph", "content": [
              { "type": "text", "text": "ET Aprovada", "marks": [{"type": "strong"}] }
            ]}
          ]
        },
        {
          "type": "bulletList",
          "content": [
            { "type": "listItem", "content": [
              { "type": "paragraph", "content": [{ "type": "text", "text": "ponto 1" }] }
            ]}
          ]
        },
        {
          "type": "paragraph",
          "content": [
            { "type": "mention", "attrs": { "id": "ACCOUNT_ID", "text": "@Nome" } },
            { "type": "text", "text": " sua ET foi validada." }
          ]
        }
      ]
    }
  }'
```

`panelType` aceita: `info`, `note`, `warning`, `error`, `success`

> **Para a api-poc:** migrar `comment.formatter.ts` para ADF e `postComment()`
> para `/rest/api/3/...` melhora o visual e a consistência entre clientes.
> O formato atual (wiki markup via API v2) funciona mas pode variar entre instâncias.

---

## 19. Onde atualizar no código após o discovery

Depois de mapear o novo ambiente, atualize:

| O que descobriu | Onde atualizar |
|---|---|
| IDs de transição | `src/services/jira/jira.service.ts` — constante `TRANSITION` |
| IDs/nomes de customfields | `src/domain/ticket.parser.ts` — função `parseWebhookPayload` |
| Nomes de labels | `src/services/jira/jira.service.ts` — constante `LABEL` |
| Status que dispara revalidação | `src/routes/webhook.ts` — comparação `status === 'Aguardando Correção'` |
| Texto do bot para contagem | `src/services/jira/jira.service.ts` — `countBotComments` — string `'Diagnóstico Automático de ET'` |
| Tipo de projeto (next-gen vs classic) | Verificar se transições precisam de status atual (classic) ou não (next-gen) |
| Formato de comentário (wiki vs ADF) | `src/domain/comment.formatter.ts` + `src/services/jira/jira.service.ts` — `postComment()` |
