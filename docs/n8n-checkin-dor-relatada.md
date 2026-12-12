# n8n — Check-in — Dor Relatada (Fisio)

Workflow `pbn5AQ3UpkeCuHjY` · webhook `POST /webhook/checkin-dor` (app do check-in, header `x-checkin-secret`).

## Alterações de 12/12/2026

### 1. Um aviso por cliente por dia
Novo nó **Primeiro Aviso do Dia?**, entre `Chave Confere?` e `Token Pacto`.
O primeiro check-in com dor do dia segue; outro do mesmo cliente no mesmo dia (reenvio do app ou novo check-in)
para ali: não avisa a fisio de novo e não manda nada de novo ao cliente. A lista fica nos dados estáticos do
workflow e zera na virada do dia (Brasília).

```js
const s = $getWorkflowStaticData('global');
const hoje = new Date().toLocaleDateString('en-CA', { timeZone: 'America/Sao_Paulo' });
const avisados = s.dia === hoje && s.avisados ? s.avisados : {};
const b = $('Dor no Check-in').first().json.body || {};
const matricula = String(b.customerId == null ? '' : b.customerId).replace(/[^0-9]/g, '').replace(/^0+/, '');
if (!matricula) return $input.all();
if (avisados[matricula]) return [];
s.dia = hoje;
s.avisados = Object.assign({}, avisados, { [matricula]: { checkinId: String(b.checkinId || ''), hora: String(b.hora || '') } });
return $input.all();
```

### 2. Mensagem ao cliente em primeira pessoa pela fisio (nó Montar Caso)

```
Oi, {primeiro nome}! Aqui é a {Dani|Victória}, fisio da Corpore. 💙

Vi no seu check-in de hoje que você relatou dor ({regiões}), já estou orientando os treinadores de como proceder e estou verificando seus treinos pra ver se precisa de algum ajuste. Caso tenha atualizações no treino te aviso e pode me mandar mensagem aqui pra dizer se já está melhor ou se a dor persiste.

Enquanto isso, respeite o seu limite e avise o treinador da sala se a dor aumentar durante o treino.

Abraços e qualquer dúvida é só me responder aqui!
```

Sem região marcada, o trecho entre parênteses some.

### 3. Aviso no #notificações-cliente-fisio (nó Montar Aviso Fora de Sala)
Diz à fisio que a mensagem foi (ou, em simulação, iria) para o cliente **em nome dela**.

Envio ao cliente **ligado em 12/12/2026** (`ENVIAR_CLIENTE = true`).

### 4. Fisio no mesmo chat do treinador (Chatwoot)
- Agente **Dani Primon** (danis210primon@gmail.com, id 29) criada no Chatwoot e incluída na caixa Treinadores
  (inbox 2), pelo workflow manual `FQb3xSXlMyi29wIZ`. Victória Schirmer (id 25) já estava na caixa.
- Com o envio ligado, a conversa continua com o treinador da carteira e o nó **Mandar Mensagem ao Cliente**
  faz três chamadas, uma por vez (nó **Chamadas ao Chatwoot** monta os itens):
  1. `POST /conversations/{id}/participants` com a fisio: ela recebe as respostas do cliente;
  2. nota interna marcando a fisio (`[@Nome](mention://user/ID/Nome)`);
  3. a mensagem ao cliente.
- **Resultado do Envio** junta as respostas e devolve a da mensagem (campo `id`) e `participante_ok`.
- Aviso no Slack diz se a fisio entrou como participante.

### 5. Comunicado à equipe (12/12/2026)
- Enviado no #notificações-cliente-fisio e por DM aos treinadores do inbox Treinadores com Slack (André, Maurício, Ari,
  Kaique, Renato, Arthur, Ricardo, Fernando Lima, Dani Venturini).
- **Regra:** personais (Felipe Silva, Ivan Maldonado, Lívia Mariano) não recebem comunicados nem DMs de treinador.
  No fluxo isso já vale pela constante `PERSONAIS` do nó Montar Caso (cliente de personal não gera DM). Ver CLAUDE.md.
