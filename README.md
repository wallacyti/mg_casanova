# 🏡 Chá de Casa Nova — Marcello & Gabriela

Site para os convidados do Chá de Casa Nova: lista de presentes com reserva (sem presentes repetidos), contribuições via PIX e painel administrativo para os noivos.

- **Data:** 19 de dezembro de 2026 (sábado), 15h
- **Local:** Rua Paulino Rafael, 134 — CEP 03589-060

---

## ✨ O que o site faz

| Página | Para quem | O que tem |
|---|---|---|
| `/` | Convidados | Boas-vindas, data/horário/local, contagem regressiva, "Adicionar à agenda", "Abrir no mapa", progresso da lista |
| `/presentes` | Convidados | Lista por categoria com ilustrações, busca, filtros, barra de progresso, reserva com nome + WhatsApp, mensagem de agradecimento, seção de presentes coletivos (Sofá, Máquina de lavar, Micro-ondas) |
| `/pix` | Convidados | Valores sugeridos (R$ 50/100/150/200/outro), chave PIX, QR Code e "PIX copia e cola" com o valor escolhido, botões de copiar, recadinho opcional |
| `/admin` | Noivos (com senha) | Ver quem reservou (com telefone), cadastrar/editar/excluir presentes, cancelar reserva, marcar como recebido, registrar reservas feitas pelo WhatsApp, contribuições (confirmar/registrar), editar dados do evento e do PIX |

### Regras de reserva (garantidas no banco de dados)
- **Cada presente só pode ser reservado por uma pessoa.** A função `reserve_gift` no PostgreSQL trava a linha do presente (`SELECT … FOR UPDATE`) e há um índice único parcial (`um presente = uma reserva ativa`). Testado com 20 pessoas clicando ao mesmo tempo: só 1 consegue.
- **1 presente por convidado** (identificado pelo WhatsApp). Pode ser desligado no painel (Evento & PIX).
- O telefone **nunca** aparece no site nem na API pública — só no painel.
- Já vêm reservados: Kit lavanderia (Rafael), Kit limpeza vassoura/pá/rodo (Renan), Jogo de copos (Rafael).

---

## 🧱 Tecnologias

- **Next.js 15** (App Router) + **React 19** + **TypeScript**
- **Tailwind CSS 4** · fontes Amatic SC, Caveat e Poppins (embutidas no projeto)
- **PostgreSQL no Supabase** (plano gratuito) via `postgres.js` — conexão só pelo servidor
- **Vercel** (plano gratuito) para hospedagem
- PIX: gerador próprio de BR Code (padrão do Banco Central) + `qrcode`
- Validação com `zod`; sessão admin com cookie assinado (HMAC-SHA256)

Ilustrações dos presentes: 18 desenhos SVG próprios em `public/gifts/`, um para cada item (podem ser trocados por fotos pelo painel, colando um link `https://`).

---

## 🚀 Publicar gratuitamente (passo a passo)

### 1) Banco de dados — Supabase
1. Crie uma conta em <https://supabase.com> e clique em **New project** (região sugerida: **South America (São Paulo)**). Anote a senha do banco.
2. No projeto, abra **SQL Editor → New query**, cole **todo** o conteúdo de [`db/setup.sql`](db/setup.sql) e clique em **Run**.
3. Clique no botão **Connect** (topo da página) → **Connection string** → **Transaction pooler** (porta **6543**). Copie a URL e troque `[YOUR-PASSWORD]` pela senha do banco.
   - Se a senha tiver caracteres especiais (`@`, `#`, `/`, `%`…), troque-os pela forma codificada (ex.: `@` → `%40`) ou crie uma senha só com letras e números.

> Alternativa pelo terminal: `DATABASE_URL="sua-url" npm run db:setup`

### 2) Código — GitHub
Crie um repositório (pode ser privado) no GitHub e envie esta pasta.

### 3) Hospedagem — Vercel
1. Entre em <https://vercel.com> com sua conta do GitHub → **Add New… → Project** → importe o repositório.
2. Em **Environment Variables**, cadastre:

| Variável | Valor |
|---|---|
| `DATABASE_URL` | URL do passo 1.3 |
| `ADMIN_PASSWORD` | a senha que vocês vão usar no `/admin` |
| `ADMIN_SESSION_SECRET` | texto aleatório com 32+ caracteres (gere com `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` ou um gerador de senhas) |

3. Clique em **Deploy**. Em ~2 minutos o site estará em `https://seu-projeto.vercel.app`.
4. (Opcional) Em **Settings → Domains** escolha um nome mais bonito, ex.: `cha-marcello-gabriela.vercel.app`.

### 4) Finalizar no painel
1. Acesse `https://seu-site/admin` e entre com a `ADMIN_PASSWORD`.
2. Aba **Evento & PIX**: preencha **nome do titular** e **cidade do titular** da conta PIX (e o banco, se quiser). Salve.
3. Teste: abra `/pix` no celular, escaneie o QR Code com o app do banco e confira se aparece o nome correto (não precisa pagar).
4. Envie o link no WhatsApp. 🎉

---

## 🔑 PIX

- A chave do convite já está configurada: **marcellots14@gmail.com** (tipo e-mail).
- Para gerar QR Code e "copia e cola" **válidos**, o padrão do Banco Central exige **nome** e **cidade** do titular — preencha no painel. Enquanto estiverem vazios, o site mostra só a chave (nada de QR "inventado").
- O QR é estático e inclui o valor escolhido pelo convidado; o convidado ainda confirma no app do banco.
- O gerador foi validado contra o exemplo oficial do *Manual de Padrões para Iniciação do Pix* (teste em `tests/unit/pix.test.mjs`).

## 🔒 Segurança

- Senha do admin só em variável de ambiente (nunca no código). Cookie `httpOnly`, `sameSite=strict`, expira em 7 dias; trocar a senha derruba todas as sessões.
- `/admin` e `/api/admin/*` bloqueados no middleware **e** em cada rota; proteção contra CSRF (verificação de origem); limite de tentativas de login.
- No Supabase, RLS ligado sem políticas públicas: a API pública do Supabase não lê nem altera nada.
- Site marcado como `noindex` (não aparece no Google — protege endereço e nomes).
- Anti-robô (campo invisível) e limite de tentativas nas reservas.

## 🧪 Testes

```bash
npm test              # unitários (PIX/BR Code)
npm run test:e2e      # ponta a ponta: precisa do site rodando em localhost:3000 e de um Postgres LOCAL
```
Os testes E2E apagam e recriam o banco — por isso só rodam com `DATABASE_URL` apontando para `localhost`.

Rodar localmente:
```bash
cp .env.example .env.local   # preencha as variáveis
npm install
npm run db:setup
npm run dev                  # http://localhost:3000
```

## 💰 Custos

**R$ 0** para um evento desse porte: Vercel Hobby e Supabase Free são gratuitos. Domínio próprio (opcional) custa à parte (~R$ 40/ano em `.com.br`).
> ⚠️ O Supabase gratuito **pausa projetos sem acesso por 7 dias**. Se acontecer, entre no painel do Supabase e clique em **Restore**. Durante a divulgação do convite o site terá acessos, então isso é improvável.

## 📝 Observações

- `db/setup.sql` é seguro para rodar de novo (não duplica nada), **mas** recria presentes iniciais que vocês tiverem excluído e as reservas de Rafael/Renan se tiverem sido canceladas. Rode uma vez só.
- A lista atualiza sozinha a cada 20 segundos e quando o convidado volta para a aba.
- Para trocar uma ilustração por foto: painel → Editar → cole o link `https://` da imagem.
