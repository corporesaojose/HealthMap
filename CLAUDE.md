# Preferências e Regras do Workspace

## Regra: Commit automático no Git

**Sempre que um novo recurso for criado ou modificado** (workflow n8n, arquivo, script, etc.), salvar automaticamente no repositório Git local com:

1. Exportar/salvar o arquivo correspondente em `C:\Users\user\Desktop\Claude\`
2. Fazer `git add` do arquivo
3. Fazer `git commit` com mensagem descritiva no formato:
   - `feat: <descrição>` para recursos novos
   - `fix: <descrição>` para correções
   - `update: <descrição>` para modificações

**Repositório:** `C:\Users\user\Desktop\Claude\` (já inicializado com `git init`)
**Configuração:** user.email = corpore.saojose@gmail.com / user.name = Corpore

## Regra: Personais não recebem comunicados da equipe de treinadores

Os **personais** (hoje Felipe Silva, Ivan Maldonado e Lívia Mariano) **não recebem** mensagens destinadas aos treinadores:
comunicados de novos recursos, DMs no Slack, cópias de avisos de fluxos n8n etc. Ao montar a lista de destinatários
"treinadores", excluir sempre os personais (e as fisios, que recebem pelo canal próprio).

- Nos workflows n8n essa regra é aplicada pela lista `PERSONAIS` (ex.: nó "Montar Caso" do "Check-in — Dor Relatada (Fisio)"):
  cliente de personal não gera DM ao treinador; o aviso no canal diz que é cliente do personal.
- Entrou ou saiu um personal: atualizar esta lista e a constante `PERSONAIS` dos workflows.
