# Lumio — Financial Clarity

**SaaS premium para transformar DREs em dashboards e apresentações executivas.**
Voltado a contadores, CFOs, BPOs financeiros e consultorias empresariais.

> _"O DRE que seu cliente finalmente vai entender."_

---

## Por que "Lumio"?
- Curto, internacional, fácil de pronunciar em PT/EN/ES.
- Evoca clareza/luz (do latim *lumen*).
- Sonoridade premium e neutra — funciona para Brasil e expansão LATAM/EU/US.
- Domínios `.app`, `.io`, `.co` ainda disponíveis em diversas variações.

## Stack
- **Next.js 14 (App Router) + TypeScript**
- **Tailwind CSS** com tokens semânticos (dark/light via variáveis CSS)
- **Recharts** para visualizações
- **Lucide React** para ícones
- **Framer Motion** para microinterações
- **Zustand** para estado (preparado para integração futura)

### Backend sugerido (estrutura recomendada para produção)
- **Node.js + Fastify** ou **Next.js Route Handlers** (mesma codebase)
- **PostgreSQL** com **Prisma** (multi-tenant via `organization_id` + RLS)
- **Supabase Auth** ou **Clerk** para autenticação e SSO
- **S3 / R2** para armazenamento de arquivos
- **BullMQ + Redis** para processamento assíncrono (parsing de DRE)
- **Parsers:** `pdf-parse`, `xlsx`, `papaparse` (CSV), `tesseract.js` (OCR)
- **Stripe** para billing recorrente

---

## Estrutura do projeto

```
lumio/
├── app/
│   ├── layout.tsx                 # Layout raiz + ThemeProvider
│   ├── page.tsx                   # Landing premium
│   ├── globals.css                # Tokens, dark/light, utilitários
│   ├── login/page.tsx             # Login (split-screen + depoimento)
│   ├── signup/page.tsx            # Signup com benefícios
│   ├── forgot/page.tsx            # Recuperação de senha
│   └── app/                       # Área autenticada
│       ├── layout.tsx             # Sidebar + Topbar shell
│       ├── page.tsx               # Redirect → /app/dashboard
│       ├── dashboard/page.tsx     # Dashboard completo
│       ├── projects/page.tsx      # Gestão de clientes
│       ├── upload/page.tsx        # Importação com stepper + dropzone
│       ├── reports/page.tsx       # Lista de relatórios
│       ├── editor/page.tsx        # Editor drag-and-drop visual
│       ├── insights/page.tsx      # Insights IA + recomendações
│       ├── settings/page.tsx      # Workspace, time, segurança
│       └── billing/page.tsx       # Planos, uso e faturas
├── components/
│   ├── theme-provider.tsx         # Dark/light global
│   ├── theme-toggle.tsx
│   ├── logo.tsx
│   ├── sidebar.tsx
│   ├── topbar.tsx                 # Client switcher, busca, ações
│   ├── card.tsx
│   ├── kpi-card.tsx               # Card KPI com sparkline
│   ├── charts.tsx                 # Recharts: composed, bar, pie, line
│   ├── insights-panel.tsx
│   ├── anomaly-panel.tsx
│   └── dre-table.tsx              # Tabela DRE com drill-down
├── lib/
│   ├── types.ts                   # Domain types
│   ├── utils.ts                   # fmtBRL, fmtPct, cn, variation
│   └── mock-data.ts               # DRE realista de 12 meses
├── tailwind.config.ts
├── next.config.js
├── tsconfig.json
├── postcss.config.js
└── package.json
```

---

## Como executar

```bash
# 1. Instale dependências
npm install

# 2. Rode em modo dev
npm run dev

# 3. Abra http://localhost:3000
```

### Fluxo de navegação para demonstração
1. **Landing**: `/`
2. **Signup**: `/signup` → clique em "Criar conta"
3. **Dashboard**: você cai direto em `/app/dashboard` com dados mockados
4. **Importar DRE**: `/app/upload` (drag-and-drop com etapas animadas)
5. **Clientes**: `/app/projects`
6. **Editor**: `/app/editor` (drag handles + inspector)
7. **Insights IA**: `/app/insights`
8. **Configurações**: `/app/settings`
9. **Plano**: `/app/billing`

---

## Funcionalidades já implementadas

✅ **Parser real de DRE** (`lib/parser.ts`) — extrai contas, períodos, empresa e CNPJ de PDFs no padrão contábil BR (RealContábil, Domínio, Sage, Contmatic)
✅ **Extração de PDF client-side** com pdfjs-dist (sem servidor, sem upload)
✅ **Categorização automática** de contas via regex semântica (receita, dedução, CMV, despesas, depreciação, financeiro, lucro)
✅ **Engine de insights** dinâmica baseada nos números reais (benchmarks de mercado + análise por período)
✅ **DRE Comparativa** — anexa 3 DREs, consolida períodos, gera heatmap, evolução, alertas
✅ **UI Premium** dark/light com tokens CSS, tipografia Inter + Space Grotesk
✅ **Landing page** completa (hero, features, how, pricing, CTA, footer)
✅ **Auth pages** login/signup/recuperação com split-screen
✅ **Dashboard** com dados reais do PDF carregado + KPIs, sparklines, gráficos premium
✅ **Tabela DRE** hierárquica com drill-down em 35+ contas reais
✅ **Insights IA** + **Anomalias** dinâmicos por DRE
✅ **Heatmap financeiro** com gradientes coloridos por variação
✅ **Editor** com biblioteca de blocos + canvas + inspector
✅ **Projetos/Clientes** em cards visuais
✅ **Relatórios** em tabela com status/cliente/período
✅ **Time & permissões** (Owner/Admin/Analyst/Viewer)
✅ **Billing** com uso, planos, faturas e cartão
✅ **Client switcher** no topbar
✅ **Theme toggle** persistente em localStorage

## Como o parser funciona

```ts
import { parseDRE } from "@/lib/parser";
import { extractPdfText } from "@/lib/pdf-extractor";

const text = await extractPdfText(file);   // pdfjs no browser
const dre = parseDRE(text);                // estrutura canônica

dre.company        // { name, cnpj, address }
dre.period         // { start, end, label, months }
dre.lines[]        // contas categorizadas com níveis hierárquicos
dre.summary        // 20+ KPIs prontos (margens, EBITDA, %s)
```

### Categorias mapeadas automaticamente
`receita_bruta`, `deducao`, `receita_liquida`, `cmv`, `lucro_bruto`,
`despesa_vendas`, `despesa_pessoal`, `despesa_administrativa`, `despesa_operacional`,
`depreciacao`, `resultado_financeiro`, `receita_financeira`, `despesa_financeira`,
`imposto`, `lucro_antes_ir`, `lucro_liquido`.

---

## Modelo de dados sugerido (PostgreSQL)

```sql
-- Multi-tenant
CREATE TABLE organizations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  subdomain TEXT UNIQUE NOT NULL,
  plan TEXT DEFAULT 'free',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id),
  email TEXT UNIQUE NOT NULL,
  name TEXT,
  role TEXT CHECK (role IN ('owner','admin','analyst','viewer')),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE clients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id),
  name TEXT NOT NULL,
  cnpj TEXT,
  segment TEXT,
  status TEXT DEFAULT 'active'
);

CREATE TABLE reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  client_id UUID REFERENCES clients(id),
  title TEXT NOT NULL,
  period_start DATE,
  period_end DATE,
  status TEXT DEFAULT 'draft',
  source_file_url TEXT,
  parsed_data JSONB,
  layout JSONB, -- blocos do editor
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE dre_lines (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  report_id UUID REFERENCES reports(id) ON DELETE CASCADE,
  code TEXT,
  label TEXT,
  category TEXT,
  values JSONB -- { "Jan/25": 100000, "Fev/25": 95000, ... }
);

CREATE TABLE comments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  report_id UUID REFERENCES reports(id),
  user_id UUID REFERENCES users(id),
  block_id TEXT,
  body TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE report_versions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  report_id UUID REFERENCES reports(id),
  snapshot JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

Use **Row Level Security (RLS)** para garantir isolamento entre organizations.

---

## Roadmap (próximos passos)

### Curto prazo (MVP)
- [ ] Conectar Supabase Auth + multi-tenant real
- [ ] Implementar parser real (pdf-parse + xlsx + papaparse)
- [ ] Endpoint `/api/upload` com BullMQ para processamento async
- [ ] Tela de mapeamento de contas (revisão pós-parsing)
- [ ] Exportação real para PDF (puppeteer ou react-pdf)
- [ ] Stripe webhooks para billing

### Médio prazo
- [ ] OCR de imagens com Tesseract
- [ ] Geração de slides em formato `.pptx`
- [ ] White-label para plano Agency
- [ ] API pública v1
- [ ] Modo de apresentação fullscreen (estilo Loom)
- [ ] Insights com LLM real (Claude API) sobre os dados parseados

### Longo prazo
- [ ] Integração com ERPs (Omie, Conta Azul, Bling)
- [ ] Benchmark setorial (anônimo) entre clientes
- [ ] Mobile app (React Native)
- [ ] Templates por segmento (varejo, serviços, indústria)

---

## Decisões de produto

**Por que componentes reutilizáveis com tokens CSS?**
Permite white-label trivial (plano Agency) — basta sobrescrever `--accent` por organização para mudar a identidade visual completa.

**Por que client switcher no topbar?**
Para BPOs/consultorias que gerenciam dezenas de clientes, trocar contexto é a ação mais frequente. Tornar isso de 1 clique elimina fricção.

**Por que insights em destaque?**
A maior dor do persona "Empresário que não entende DRE" não é falta de números — é falta de tradução. Insights em linguagem clara são o diferencial competitivo.

**Por que tabela com drill-down + dashboard?**
Contadores precisam dos detalhes; clientes precisam da visão. O mesmo produto serve ambos sem comprometer nenhum.

---

## Posicionamento comercial

- **Tamanho de mercado**: 500k+ contadores ativos no Brasil + 70k escritórios contábeis + crescente mercado de BPO financeiro.
- **Pricing sugerido**:
  - Free: aquisição
  - Pro (R$ 197): contador individual, freelancer
  - Agency (R$ 497): escritório com 5+ clientes (sweet spot)
  - Enterprise: sob consulta (com SSO, SLA, dedicated CSM)
- **ARR target ano 1**: 500 clientes Agency = R$ 2,98M ARR
- **CAC sugerido**: via conteúdo + parcerias com CRC e contadores influenciadores

---

Feito com ☕ por um amigo que entende de produto + design + código.

