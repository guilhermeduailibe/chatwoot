# Personalizações da Secran

Este repositório é um fork do [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) usado pelo Suporte de TI da Secran em `https://chatwoot.secran.digital`. Este arquivo documenta o que foi alterado, como publicar uma nova versão e como atualizar o Chatwoot sem perder as personalizações.

## Branches

| Branch | Uso |
|---|---|
| `custom/secran` | **Produção.** Base atual: **v4.20.2** + personalizações. Todo push gera uma imagem Docker nova. |
| `custom/secran-<versão>` | Arquivo das bases anteriores (ex.: `custom/secran-4.13.0`). |
| `develop` / `master` | Espelho do upstream. Não usar para personalizações. |

Remotes: `origin` = este fork e `upstream` = `chatwoot/chatwoot`.

## Personalizações

Todo trecho alterado tem um comentário `[custom/secran]`. Para encontrar todos: `git grep -n "custom/secran"`.

### 1. Nome do agente nas mensagens do WhatsApp

As mensagens enviadas por um **agente humano** (`User`) pelo WhatsApp saem como `*Nome do Agente:* mensagem`, com o nome em negrito.

- **Nome usado:** o "Nome de exibição" do perfil; se estiver vazio, o nome completo.
- **Onde vale:** texto e legenda de imagem, vídeo e documento.
- **Onde não vale:**
  - áudio e figurinha, porque o WhatsApp não aceita legenda neles;
  - mensagens com botões ou listas (`input_select`);
  - templates;
  - mensagens de robô (`AgentBot`), automações e campanhas.
- **Arquivos:**
  - `app/services/whatsapp/providers/base_service.rb`: método `outgoing_content_with_agent_name`;
  - `app/services/whatsapp/providers/whatsapp_cloud_service.rb` (texto e `build_attachment_content`);
  - `app/services/whatsapp/providers/whatsapp_360_dialog_service.rb`.
- **Testes ajustados:** `spec/services/whatsapp/providers/whatsapp_cloud_service_spec.rb` e `spec/services/whatsapp/send_on_whatsapp_service_spec.rb`.
- **⚠️ Mensagens enviadas pela API com o token de um usuário** (ex.: uma automação no n8n autenticada como usuário) **também recebem o prefixo**. Para enviar sem prefixo, use o token de um AgentBot.

### 2. Assinatura de mensagem desativada

O botão de assinatura foi escondido na caixa de resposta e na tela de nova conversa, e a assinatura nunca é adicionada, para nenhum agente ou canal. O nome do agente já vai no prefixo acima.

- **Arquivos:**
  - `app/javascript/dashboard/composables/useUISettings.js`: `fetchSignatureFlagFromUISettings` sempre retorna `false`;
  - `app/javascript/dashboard/components/widgets/WootWriter/ReplyBottomPanel.vue`;
  - `app/javascript/dashboard/components-next/NewConversation/components/ActionButtons.vue`.
- **Testes ajustados:**
  - `app/javascript/dashboard/composables/spec/useUISettings.spec.js`;
  - `app/javascript/dashboard/components/widgets/conversation/specs/ReplyBox.spec.js`, com um teste marcado como `it.skip`.
- O campo de assinatura continua no perfil do agente, mas não tem efeito.

### 3. Build da imagem (GitHub Actions)

`.github/workflows/secran_docker.yml` gera a imagem **EE, linux/amd64** a cada push em `custom/secran` e publica em:

- `ghcr.io/guilhermeduailibe/chatwoot:sha-<commit completo>`: **use esta em produção**;
- `ghcr.io/guilhermeduailibe/chatwoot:custom-secran`: tag móvel, sempre a última.

Para gerar a imagem de outra branch, use `gh workflow run secran_docker.yml --ref <branch>`. Pushes que só alteram arquivos `.md` não geram imagem.

## Servidor de produção

- **VPS:** Ubuntu 24.04 (x86_64), Docker Compose em `/root/chatwoot`.
- **Serviços:**

  | Serviço | Imagem / observação |
  |---|---|
  | `rails` e `sidekiq` | imagem deste fork, com `restart: always` |
  | `postgres` | `pgvector/pgvector:pg16` |
  | `redis` | `redis:8.6.2-alpine` |
  | `traefik` | `traefik:v3.6.15`, HTTPS com Let's Encrypt |

- **Segredos:** ficam em `/root/chatwoot/.env`, com permissão 600. O compose lê `${POSTGRES_PASSWORD}` de lá.
- **Backups manuais:** ficam em `/root/backups`, com permissão 700.
- **⚠️ Serviço `base`:** existe no compose, mas não é usado. Ele roda `irb` e encerra. **Nunca** coloque `restart: always` nele, porque ele ficaria reiniciando sem parar. Ao recriar serviços, liste os nomes (`up -d --no-deps rails sidekiq`).
- **⚠️ Limpeza noturna de imagens:** um cron (`/etc/cron.d/docker-image-prune`) apaga toda noite as imagens Docker fora de uso há mais de 24h. Não conte com imagens antigas guardadas localmente para voltar de versão.

## Publicar uma alteração (mesma versão do Chatwoot)

1. Faça commit e push em `custom/secran` e espere o GitHub Actions terminar (cerca de 20 a 25 minutos).
2. Na VPS:
   ```sh
   cd /root/chatwoot
   cp docker-compose.yml /root/backups/docker-compose.yml.$(date +%Y%m%d-%H%M%S)
   sed -i "s#image: ghcr.io/guilhermeduailibe/chatwoot:sha-[0-9a-f]*#image: ghcr.io/guilhermeduailibe/chatwoot:sha-<NOVO_SHA>#" docker-compose.yml
   docker compose pull rails
   docker compose up -d --no-deps rails sidekiq
   ```
3. Confira `curl https://chatwoot.secran.digital/api`. A resposta deve ter `queue_services` e `data_services` iguais a `ok`. Depois olhe os logs com `docker logs --since 5m chatwoot-rails-1`.

O Chatwoot fica fora do ar por cerca de 30 segundos.

## Atualizar o Chatwoot para uma versão nova

Roteiro usado na atualização 4.13.0 → 4.20.2, com 105 migrações e o Rails 7.1 → 8.0:

1. **Leia as notas de todas as versões do salto** com `gh release view vX.Y.Z -R chatwoot/chatwoot`. Procure ações obrigatórias antes de atualizar. Exemplo: a 4.19 removeu o Captain V1 e exigia migrar os assistentes antes.
2. **Crie a branch nova e aplique as personalizações:**
   ```sh
   git fetch upstream --tags
   git switch -c custom/secran-X.Y.Z vX.Y.Z
   git cherry-pick <commits de v_antiga..custom/secran>
   ```
   Resolva os conflitos **mantendo a estrutura nova do upstream** e reaplicando só a troca necessária.
3. **Rode os testes** dos arquivos alterados. Veja "Testes locais" abaixo.
4. **Gere a imagem:** `gh workflow run secran_docker.yml --ref custom/secran-X.Y.Z`.
5. **Ensaie as migrações na VPS**, com uma cópia do banco numa rede Docker isolada:
   - faça `pg_dump` da produção e restaure num container `pgvector/pgvector:pg16` temporário;
   - rode `bundle exec rails db:chatwoot_prepare` com a imagem nova apontando para a cópia, usando `POSTGRES_HOST`, `POSTGRES_PASSWORD` e um Redis temporário;
   - suba o `rails` em cima da cópia e teste `/api`;
   - remova tudo no final.
   - **⚠️ Não passe `DATABASE_URL=` vazio.** O Rails 8 aborta com `Database URL cannot be empty`.
6. **Atualize a produção**, fora do horário de atendimento:
   ```sh
   cd /root/chatwoot
   docker compose stop rails sidekiq
   docker exec chatwoot-postgres-1 pg_dump -U chatwoot -Fc chatwoot_production > /root/backups/chatwoot_production.$(date +%Y%m%d-%H%M%S).dump
   # trocar a imagem no docker-compose.yml (sed do passo anterior)
   docker compose run --rm --no-deps rails bundle exec rails db:chatwoot_prepare
   docker compose up -d --no-deps rails sidekiq
   ```
   **Nunca pule o `db:chatwoot_prepare`.** Uma atualização anterior pulou as migrações, e isso quebrou o cadastro de robôs.
7. **Aponte a `custom/secran` para a branch nova,** guardando a antiga:
   ```sh
   git branch custom/secran-<antiga> origin/custom/secran
   git push origin custom/secran-<antiga>
   git push --force-with-lease origin custom/secran-X.Y.Z:custom/secran
   ```

**Voltar de versão:** depois que as migrações rodam, não basta trocar a imagem. É preciso restaurar o dump feito antes da atualização (passo 6) e o `docker-compose.yml` anterior, ambos em `/root/backups`.

## Testes locais

Não precisa instalar Ruby, Postgres ou Redis no Mac. Use containers:

- **Ruby (RSpec e RuboCop):** um compose temporário com `ruby:<versão do .ruby-version>`, `pgvector/pgvector:pg16` e `redis:alpine`.
  - Monte o repositório em `/app` e use um volume para `/usr/local/bundle`.
  - Defina `RAILS_ENV=test`, `POSTGRES_HOST=postgres`, `EXECJS_RUNTIME=Disabled` e `BUNDLE_WITHOUT=development`.
  - Depois rode `bundle exec rails db:create db:schema:load` e `bundle exec rspec <arquivos>`.
- **JavaScript (Vitest e ESLint):**
  ```sh
  docker run --rm -v "$PWD":/app -v cw_node_modules:/app/node_modules -w /app -e CI=true -e HUSKY=0 node:<versão do .nvmrc> \
    bash -c 'corepack enable && pnpm install --frozen-lockfile && pnpm exec vitest run <arquivos>'
  ```
  **⚠️ Use `HUSKY=0`.** Sem ele, o `pnpm install` configura `core.hooksPath` no git local. Se acontecer, desfaça com `git config --unset core.hooksPath`.

## Configurações feitas no Chatwoot (fora do código)

Elas ficam no banco, não neste repositório. Estão listadas aqui para referência:

- **Horário de atendimento** nas caixas WhatsApp e Suporte de TI: fuso `America/Fortaleza`, seg–sex 7h30–19h30, sáb 8h–14h, com mensagem de ausência.
- **Visão salva "Fila TI"** (conversas abertas, sem agente, time "suporte de ti") para os agentes do TI.
- **Campo personalizado da conversa** `ticket_id` ("Ticket"), que guarda o número do chamado da Intranet.
- **Fila com distribuição pelo n8n** (em implantação):
  - ao ativar, desligar a atribuição automática das caixas **e do time** (`allow_auto_assign`);
  - o motivo é que, com o time ligado, o Chatwoot atribui um membro na hora em que a conversa entra no time.
