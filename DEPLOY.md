# Deploy do Lumio no Render — Passo a Passo

> Tempo estimado: ~10 minutos. Custo: **R$ 0** no plano gratuito.

## 1. Testar localmente primeiro

```bash
cd lumio
npm install
npm run build      # garante que o build passa sem erro
npm run start      # roda em http://localhost:3000
```

Se subir limpo, está pronto para o Render.

## 2. Subir o código pro GitHub

Se ainda não tem repositório:

```bash
cd lumio
git init
git add .
git commit -m "feat: initial Lumio commit"
git branch -M main
```

Vá ao GitHub → **New repository** → nome `lumio` → **Create**. Não inicialize com README. Depois:

```bash
git remote add origin https://github.com/SEU-USUARIO/lumio.git
git push -u origin main
```

## 3. Criar conta no Render

1. Acesse https://render.com
2. **Get Started** → faça login com **GitHub** (mais rápido — autoriza o acesso aos repos)
3. Confirme email se solicitado

## 4. Deploy via Blueprint (recomendado — usa o `render.yaml`)

1. No dashboard do Render, clique em **New +** → **Blueprint**
2. Conecte o repositório `lumio`
3. Render lê o `render.yaml` automaticamente e mostra o serviço **lumio** (web service Node, plano free)
4. Clique em **Apply**
5. Aguarde o build (3–5 min na primeira vez). Acompanhe os logs em tempo real.
6. Quando aparecer **Live**, clique no link `https://lumio.onrender.com` (ou nome similar gerado pelo Render)

### Deploy manual (alternativa, se preferir não usar Blueprint)

1. **New +** → **Web Service**
2. Conecte o repositório
3. Preencha:
   - **Name:** `lumio`
   - **Region:** Oregon (mais barato/rápido p/ free tier)
   - **Branch:** `main`
   - **Runtime:** Node
   - **Build Command:** `npm install && npm run build`
   - **Start Command:** `npm run start`
   - **Plan:** Free
4. Em **Advanced** → **Environment Variables**, adicione:
   - `NODE_VERSION` = `20.11.0`
   - `NODE_ENV` = `production`
   - `NEXT_TELEMETRY_DISABLED` = `1`
5. **Create Web Service**

## 5. Configurar domínio customizado (opcional)

Quando estiver pronto para sair de `*.onrender.com`:
1. Web Service → **Settings** → **Custom Domain**
2. Adicione `app.lumio.com.br` (ou seu domínio)
3. Render mostra os registros DNS (CNAME) para configurar no seu provedor

## 6. Deploys automáticos

Já está habilitado (`autoDeploy: true` no `render.yaml`). Cada `git push` na `main` dispara um novo build.

---

## Limitações do plano FREE

- ⚠️ **Cold start**: app dorme após 15 min sem tráfego. Primeira request demora ~30s para acordar.
- 💾 **750h/mês** de runtime (suficiente para 1 serviço 24/7)
- 🌐 **100GB de bandwidth/mês**
- 🔧 **Sem disco persistente** — uploads de arquivos somem entre deploys (ainda OK, já que processamos em memória)

Para produção real (sem cold start), upgrade para o plano **Starter** ($7/mês).

---

## Próximas integrações pós-deploy

Quando quiser plugar dados reais ao Lumio:

| Recurso | Serviço sugerido | Plano free? |
|---|---|---|
| Banco de dados | **Render PostgreSQL** ou **Supabase** | sim |
| Auth + multi-tenant | **Supabase Auth** ou **Clerk** | sim |
| Storage de PDFs | **Cloudflare R2** ou **Supabase Storage** | sim |
| Filas async (parsing) | **Upstash Redis** + BullMQ | sim |
| Pagamentos | **Stripe** | pay-as-you-go |
| Email transacional | **Resend** | 3k/mês free |
| LLM para insights | **Anthropic Claude API** | pago, ~R$ 0,01/análise |

---

## Troubleshooting comum

**Build falha com "out of memory":**
Adicione em **Settings → Environment**: `NODE_OPTIONS = --max-old-space-size=512`

**Erro com pdfjs-dist no build:**
Já lidamos com isso usando dynamic import client-side. Se mesmo assim falhar, em `next.config.js` adicione:
```js
experimental: { serverComponentsExternalPackages: ["pdfjs-dist"] }
```

**App não responde após deploy:**
Verifique se a porta está sendo lida do env. O `start` script já faz `next start -p ${PORT:-3000}` — Render injeta `PORT` automaticamente.

**Quer ver os logs ao vivo:**
Dashboard → seu serviço → aba **Logs**.
