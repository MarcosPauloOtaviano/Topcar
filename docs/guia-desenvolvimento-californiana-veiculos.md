# Guia de Habilidades e Desenvolvimento — Californiana Veículos

> Nenhum arquivo de proposta/especificação separado foi anexado a esta conversa; portanto, este guia usa a lista de requisitos funcionais definida no prompt original como especificação oficial do sistema.

## 1. Visão geral do perfil de desenvolvedor necessário 🧭

Construir a Californiana Veículos sozinho exige transitar por seis frentes, todas aplicadas ao mesmo domínio (veículos e leads):

| Frente | Para que serve neste projeto |
|---|---|
| Frontend | Telas públicas (home, estoque, página do veículo) que precisam converter visitante em contato via WhatsApp |
| Backend | CRUD de veículos, salvamento de leads, proteção do painel admin |
| Full stack (Next.js) | Une as duas pontas no mesmo projeto, sem precisar de dois servidores separados |
| UI/UX | Visual grafite + laranja/dourado que passa confiança para quem vai comprar um carro usado |
| Banco de dados | Modelar `veiculos` e `leads` de forma que filtros (marca, preço, ano) sejam rápidos |
| Segurança | Impedir que qualquer pessoa acesse `/admin` e edite o estoque sem login |

Você não precisa dominar as seis de início. A trilha da seção 11 mostra a ordem em que cada uma entra em jogo. O fio condutor é: **cada habilidade só é estudada quando existe uma tela ou funcionalidade concreta da Californiana Veículos que depende dela.**

## 2. Habilidades essenciais de frontend 🎨

| Habilidade | Por que este projeto precisa dela |
|---|---|
| HTML semântico | Página do veículo usa `<article>`, `<h1>` para o título do anúncio e `<address>`/landmarks para SEO local e acessibilidade de leitor de tela |
| CSS moderno (Flexbox/Grid) | Grid para a grade de cards do estoque; Flexbox para a barra de filtros |
| Tailwind CSS | Aplicar rapidamente a paleta grafite (`bg-zinc-900`) + laranja/dourado (`text-amber-500`) sem escrever CSS solto |
| JavaScript moderno (ES6+) | Montar a mensagem dinâmica do WhatsApp (`` `Olá, tenho interesse no ${modelo} ${ano}` ``) |
| TypeScript | Tipar o objeto `Veiculo` (marca, modelo, ano, preco, km...) e evitar salvar um veículo com campo faltando |
| React (componentização) | `<VeiculoCard />`, `<GaleriaFotos />`, `<FiltroEstoque />` reutilizados entre home e estoque |
| Next.js App Router | Rotas de arquivo: `app/estoque/page.tsx`, `app/veiculo/[slug]/page.tsx` para a página individual do carro |
| Estados e formulários | `useState`/`useFormStatus` no formulário de avaliação de usado |
| Rotas dinâmicas | `[slug]` gera uma URL por veículo (`/veiculo/honda-civic-2020`) sem criar uma página manual para cada carro |
| Responsividade / mobile-first | A maioria dos clientes acessa pelo celular buscando carro; layout começa no mobile e escala para desktop |
| Otimização de imagem | `next/image` evita que a foto de um SUV de 4MB trave o carregamento no 4G |
| Galeria com swipe | Cliente navega pelas fotos do carro com o dedo, como em apps de compra |
| Cards de veículo | Componente que resume marca/modelo/preço/km na home e no estoque |
| Filtros de busca | Cliente restringe o estoque por marca, preço, ano, câmbio e combustível sem recarregar a página |
| UX mobile (polegar, CTA) | Botão "Tenho interesse" sempre alcançável com o polegar, fixo no rodapé da tela do veículo |

## 3. Habilidades essenciais de backend ⚙️

| Habilidade | Aplicação direta |
|---|---|
| API Routes / Server Actions | `app/actions/veiculos.ts` com `criarVeiculo()`, `atualizarVeiculo()`, `removerVeiculo()` chamadas direto do formulário do admin, sem escrever um endpoint REST manual |
| CRUD de veículos | Base do painel admin: criar, listar, editar, remover um anúncio |
| Salvamento de leads | Server Action `salvarLead()` grava quem preencheu o formulário de avaliação de usado |
| Validação de dados | Zod (`veiculoSchema.parse(dados)`) impede salvar um veículo sem preço ou com ano inválido |
| Integração com banco local/Supabase | Cliente Supabase (`lib/supabase.ts`) ou Prisma (`lib/prisma.ts`) centralizando o acesso a dados |
| Upload local de imagens | Enviar múltiplas fotos do veículo para o Supabase Storage local e salvar as URLs na tabela `veiculos` |
| Proteção de rotas admin | Middleware (`middleware.ts`) redireciona para `/login` quem tentar acessar `/admin/*` sem sessão |
| Segurança básica | Sanitizar entradas, checar tipo/tamanho de arquivo no upload, nunca confiar em dado vindo do formulário sem validar de novo no servidor |

**Por que Server Actions em vez de API Routes tradicionais aqui:** o admin é o único cliente que grava dados (não existe app mobile externo consumindo API), então Server Actions eliminam a camada de `fetch` manual e reduzem código para o iniciante manter.

## 4. Banco de dados e ambiente local 🗄️

### Modelagem — tabela `veiculos`

```
id            uuid (pk)
titulo        text
marca         text
modelo        text
ano           smallint
preco         numeric
km            integer
cambio        text        -- "manual" | "automatico"
combustivel   text        -- "flex" | "gasolina" | "diesel" | "hibrido" | "eletrico"
descricao     text
opcionais     text[]      -- ["ar condicionado", "multimídia", ...]
fotos         text[]      -- URLs no storage
laudo_cautelar_url  text  -- documento/PDF do laudo
destaque      boolean     default false
status        text        -- "disponivel" | "reservado" | "vendido"
criado_em     timestamptz default now()
```

### Modelagem — tabela `leads`

```
id            uuid (pk)
tipo          text        -- "avaliacao_troca" | "interesse_veiculo"
nome          text
telefone      text
veiculo_id    uuid (fk -> veiculos.id, nullable)
veiculo_troca_marca   text
veiculo_troca_modelo  text
veiculo_troca_ano     smallint
veiculo_troca_km      integer
mensagem      text
criado_em     timestamptz default now()
```

### Comparativo objetivo

| Opção | Banco relacional | Storage de fotos embutido | Autenticação embutida | Complexidade de instalação local |
|---|---|---|---|---|
| Supabase (nuvem) | Sim (Postgres) | Sim | Sim | Baixa, mas **não é local** (viola a restrição do projeto) |
| Supabase local (CLI + Docker) | Sim (Postgres) | Sim | Sim | Média (exige Docker rodando) |
| SQLite | Sim, mas simplificado | Não | Não | Muito baixa (é um arquivo `.db`) |
| PostgreSQL local (instalado à parte) | Sim | Não | Não | Média/alta (configuração manual de servidor) |

**Recomendação:** comece por **Supabase local** (`supabase start`, via Supabase CLI + Docker). Justificativa: o sistema precisa das três coisas ao mesmo tempo — banco relacional para os filtros do estoque, storage para as fotos e laudo cautelar, e autenticação para o painel admin. Supabase local entrega os três num único ambiente, evitando que você precise integrar três ferramentas separadas (ex.: SQLite + upload manual de arquivos + biblioteca de auth própria) logo no início do aprendizado. SQLite só seria preferível se o projeto não tivesse upload de fotos nem login — não é o caso aqui.

## 5. Configuração do projeto na máquina local 🛠️

Pré-requisitos e comandos, nesta ordem lógica:

1. Instalar Node.js (versão LTS) e confirmar com `node -v`.
2. Instalar o gerenciador de pacotes (`npm` já vem com o Node; alternativa: `pnpm`).
3. Instalar o VS Code e as extensões: ESLint, Tailwind CSS IntelliSense, Prisma (se optar por Prisma).
4. Configurar Git local: `git init`, `git config user.name`, `git config user.email`.
5. Criar o projeto: `npx create-next-app@latest californiana-veiculos --typescript --tailwind --app`.
6. Instalar o Supabase CLI e subir o ambiente local: `supabase init` seguido de `supabase start`.
7. Criar `.env.local` na raiz do projeto com as chaves geradas pelo `supabase start` (nunca commitar este arquivo — adicionar `.env.local` ao `.gitignore`, que o Next.js já inclui por padrão):
   ```
   NEXT_PUBLIC_SUPABASE_URL=http://localhost:54321
   NEXT_PUBLIC_SUPABASE_ANON_KEY=coloque_a_chave_aqui
   SUPABASE_SERVICE_ROLE_KEY=coloque_a_chave_aqui
   ```
8. Rodar o servidor de desenvolvimento: `npm run dev`.
9. Estrutura de pastas sugerida:
   ```
   app/
     page.tsx                 -> home
     estoque/page.tsx
     veiculo/[slug]/page.tsx
     admin/
       login/page.tsx
       page.tsx                -> listagem
       veiculos/novo/page.tsx
       veiculos/[id]/editar/page.tsx
     actions/
       veiculos.ts
       leads.ts
   components/
     VeiculoCard.tsx
     GaleriaFotos.tsx
     FiltroEstoque.tsx
     BotaoWhatsapp.tsx
   lib/
     supabase.ts
   middleware.ts
   ```
10. Testar no navegador em `http://localhost:3000`.
11. Testar no celular: descobrir o IP local da máquina (`ipconfig` no Windows ou `ifconfig`/`ip a` no Linux/Mac), acessar `http://SEU_IP:3000` pelo celular conectado à **mesma rede Wi-Fi**, e rodar `npm run dev -- -H 0.0.0.0` para o Next.js aceitar conexões externas.
12. Erros comuns:
    - "Module not found": rodar `npm install` novamente.
    - Porta 3000 ocupada: `npm run dev -- -p 3001`.
    - Variáveis de `.env.local` undefined: reiniciar o `npm run dev` (o Next.js só lê o `.env.local` na inicialização).
    - Docker do Supabase não sobe: verificar se o Docker Desktop está aberto antes de `supabase start`.

## 6. Painel administrativo 🔐

- **Login:** tela em `app/admin/login/page.tsx` usando `supabase.auth.signInWithPassword()`. Sem cadastro público — o usuário admin é criado manualmente no Supabase Studio local.
- **Listagem/busca:** tabela com todos os veículos, campo de busca por título/marca, filtro por `status`.
- **Formulário de novo/edição de veículo:** um único componente `VeiculoForm` reaproveitado nas rotas `veiculos/novo` e `veiculos/[id]/editar`, cobrindo todos os campos da tabela `veiculos` (título, marca, modelo, ano, preço, km, câmbio, combustível, descrição, opcionais, laudo cautelar).
- **Upload múltiplo com preview:** `<input type="file" multiple accept="image/*" />` mostrando miniaturas antes de enviar, com envio para o Supabase Storage.
- **Publicar/remover:** alterna `status` para "disponivel"/"vendido" ou remove o registro (com confirmação, já que é uma ação destrutiva no estoque).
- **Marcar destaque:** checkbox `destaque` que decide se o veículo aparece na seção "Veículos em destaque" da home.
- **Usabilidade mobile:** o dono da loja pode cadastrar um carro pelo celular, então botões grandes e formulário em coluna única no admin também.
- **Proteção de acesso:** `middleware.ts` verifica sessão do Supabase em toda rota que começa com `/admin` (exceto `/admin/login`) e redireciona para o login se não houver sessão válida.

## 7. Integração com WhatsApp e geração de leads 📲

- **Link dinâmico:** `https://wa.me/55DDDNUMERO?text=` + mensagem codificada com `encodeURIComponent`.
- **Mensagem automática personalizada**, montada a partir dos dados do próprio veículo:
  ```ts
  const mensagem = `Olá! Tenho interesse no ${veiculo.marca} ${veiculo.modelo} ${veiculo.ano}, anunciado por R$ ${veiculo.preco}.`;
  const link = `https://wa.me/5511999999999?text=${encodeURIComponent(mensagem)}`;
  ```
- **Formulário de avaliação de usado:** captura marca/modelo/ano/km do carro do cliente + nome/telefone, e grava na tabela `leads` com `tipo: "avaliacao_troca"` via Server Action.
- **Salvamento estruturado:** todo lead (interesse direto num veículo ou avaliação de troca) cai na mesma tabela `leads`, diferenciado pelo campo `tipo`, para a loja acompanhar tudo num único lugar.
- **Organização para a loja vender mais:** o painel admin pode listar os `leads` mais recentes, permitindo priorizar contato por telefone além do WhatsApp.
- **Extensível para e-mail no futuro:** como o salvamento do lead já é uma função isolada (`salvarLead()`), adicionar um disparo de e-mail depois significa só acrescentar uma chamada dentro dessa função, sem redesenhar o formulário.

## 8. UI/UX e identidade visual 🎨

- **Paleta:** fundo grafite (`bg-zinc-900`/`bg-neutral-950`) com textos em branco/cinza-claro; destaques em laranja (`amber-500`/`orange-500`) para preços, badges de "Destaque" e botões de conversão.
- **Tipografia:** uma fonte sans-serif (ex.: Inter via `next/font`) com peso maior no preço e no botão de WhatsApp — são os dois elementos que mais precisam chamar atenção no card do veículo.
- **Hierarquia visual:** na página do veículo, a ordem é galeria de fotos → título/preço → botão de WhatsApp → especificações → laudo cautelar → formulário de avaliação de troca.
- **Cards:** `VeiculoCard` com foto de capa, marca/modelo, ano/km em linha secundária, preço em destaque laranja.
- **Botões de conversão:** botão de WhatsApp sempre com contraste alto (laranja sobre grafite) e texto de ação ("Falar no WhatsApp"), nunca apenas um ícone.
- **Confiança visual:** exibir o selo "Laudo cautelar disponível" quando o campo `laudo_cautelar_url` estiver preenchido — reforça segurança da compra para o cliente.
- **Mobile-first:** todo componente é desenhado primeiro para a largura de um celular (~375px) e só depois ganha variações para telas maiores com classes `md:`/`lg:` do Tailwind.

## 9. Performance, SEO básico e qualidade técnica ⚡

- **Lighthouse:** rodar no Chrome DevTools em cada página pública (home, estoque, veículo) para medir Performance, Acessibilidade e SEO antes de considerar a etapa concluída.
- **Lazy loading:** `next/image` já aplica `loading="lazy"` por padrão nas imagens fora da primeira dobra da tela.
- **Otimização de imagem:** usar `next/image` com `sizes` adequado para os cards do estoque, evitando enviar uma foto em resolução desktop para a tela de um celular.
- **Metadata do Next.js:** `generateMetadata()` em `app/veiculo/[slug]/page.tsx` gerando `<title>` e `<meta description>` únicos por veículo (ex.: "Honda Civic 2020 à venda | Californiana Veículos").
- **Slugs:** `honda-civic-2020` gerado a partir de marca+modelo+ano no momento do cadastro, usado como identificador amigável na URL.
- **SEO local:** título e descrição das páginas mencionando a cidade/região de atuação da loja, e uso de `<h1>` único por página.
- **Open Graph:** `openGraph.images` apontando para a primeira foto do veículo, para que o link compartilhado no WhatsApp mostre a imagem do carro.
- **Acessibilidade:** `alt` descritivo em cada foto (ex.: "Honda Civic 2020 prata, vista lateral"), contraste mínimo AA entre texto e fundo grafite, navegação por teclado nos filtros.
- **Organização de código:** separar claramente `app/(public)` das rotas públicas e `app/admin` das rotas administrativas, evitando que um componente do admin vaze para o bundle público.

## 10. Segurança no desenvolvimento local 🔒

- **Proteção do painel:** nenhuma rota `/admin/*` renderiza dado algum sem sessão validada no `middleware.ts` — a checagem acontece no servidor, não só escondendo botões no frontend.
- **`.env.local`:** guarda as chaves do Supabase; nunca é commitado (já ignorado por padrão pelo `.gitignore` do Next.js). Confirme com `git status` que ele nunca aparece como "staged".
- **Validação de dados:** todo dado do formulário de veículo e do formulário de lead é validado no servidor com Zod, mesmo que já exista validação visual no frontend — validação só no cliente pode ser burlada.
- **Upload seguro de imagens:** checar `type` (apenas `image/*`) e tamanho máximo do arquivo antes de enviar ao Storage, evitando que um arquivo malicioso disfarçado de imagem seja armazenado.
- **Não exposição de chaves:** a `SUPABASE_SERVICE_ROLE_KEY` (chave com poder total sobre o banco) só é usada em código que roda no servidor (Server Actions), nunca em componentes marcados com `"use client"`.
- **Controle de escrita no estoque:** apenas o usuário autenticado como admin pode criar/editar/remover veículos; o cliente público só tem permissão de leitura (`select`) na tabela `veiculos` e permissão de escrita (`insert`) apenas na tabela `leads`.
- **Local vs. produção:** em ambiente local essas regras já valem porque protegem contra erros do próprio desenvolvedor (ex.: vazar uma chave sem querer). Em produção futura, as mesmas regras continuam necessárias, mas passam a proteger contra acesso externo real pela internet — a diferença é quem está do outro lado, não a rigidez das regras.

## 11. Trilha de aprendizado 🧗

**Fase 1 – Fundamentos.** Estudar: lógica de programação, JavaScript básico (variáveis, funções, arrays, objetos), Git. Praticar: manipular um array de objetos `veiculo` no console (`filter`, `map`). Entrega: script que filtra uma lista fixa de veículos por marca. Conexão: é a mesma lógica que depois vira o filtro de estoque real.

**Fase 2 – Frontend.** Estudar: HTML semântico, CSS/Tailwind, JavaScript moderno, React, TypeScript. Praticar: montar componentes soltos. Entrega: `VeiculoCard` estático renderizando um veículo fixo com foto, marca, modelo e preço. Conexão: vira o componente reaproveitado na home e no estoque.

**Fase 3 – Next.js.** Estudar: App Router, rotas dinâmicas, Server Components vs. Client Components. Praticar: criar páginas com dados mockados (array no próprio código). Entrega: `/estoque` listando vários `VeiculoCard` e `/veiculo/[slug]` abrindo o detalhe de um deles. Conexão: estrutura de páginas do site público, ainda sem banco de dados.

**Fase 4 – Banco de dados local/Supabase.** Estudar: Supabase local (CLI, Docker, Studio), SQL básico, Server Actions para leitura de dados. Praticar: criar as tabelas `veiculos` e `leads` (seção 4) e substituir o array mockado por uma consulta real. Entrega: `/estoque` lendo os veículos direto do Supabase local. Conexão: o site passa a refletir o estoque real da loja.

**Fase 5 – Painel admin.** Estudar: autenticação do Supabase, middleware do Next.js, formulários controlados. Praticar: tela de login e CRUD de veículos. Entrega: admin funcional para cadastrar/editar/remover um veículo, protegido por login. Conexão: a loja passa a gerenciar o próprio estoque sem mexer em código.

**Fase 6 – Upload de imagens.** Estudar: Supabase Storage, `next/image`, upload múltiplo de arquivos. Praticar: input de múltiplos arquivos com preview antes de enviar. Entrega: cadastro de veículo salvando várias fotos e exibindo-as na galeria da página do veículo. Conexão: peça central para a "galeria de fotos otimizada para celular" exigida no requisito.

**Fase 7 – WhatsApp e leads.** Estudar: geração de links `wa.me`, `encodeURIComponent`, Server Actions de escrita. Praticar: botão de interesse com mensagem dinâmica e formulário de avaliação de usado gravando na tabela `leads`. Entrega: clicar em "Tenho interesse" abre o WhatsApp com mensagem pronta; formulário de avaliação salva um lead consultável no Supabase Studio. Conexão: fecha o objetivo comercial do sistema — gerar contato qualificado.

**Fase 8 – Testes locais.** Estudar: testes manuais estruturados (checklist), teste em dispositivo real via Wi-Fi (seção 5), casos de borda (campo vazio, upload de arquivo inválido). Praticar: percorrer cada fluxo (cadastro, edição, remoção, lead, WhatsApp) como se fosse um cliente e como se fosse o dono da loja. Entrega: checklist da seção 13 totalmente marcado. Conexão: garante que os requisitos funcionais realmente funcionam de ponta a ponta antes de refinar.

**Fase 9 – Performance e refinamento.** Estudar: Lighthouse, metadata do Next.js, acessibilidade básica. Praticar: rodar auditoria em cada página pública e corrigir os alertas. Entrega: home, estoque e página do veículo com nota boa em Performance/SEO/Acessibilidade no Lighthouse. Conexão: cumpre o requisito de "boa performance, SEO básico e acessibilidade" do sistema.

## 12. Classificação de prioridade 📋

| Obrigatório para o MVP local | Importante, mas pode vir depois | Avançado/futuro |
|---|---|---|
| Home com veículos em destaque | Comparativo de veículos lado a lado | Multiusuário no admin (mais de um vendedor) |
| Estoque com filtros (marca, modelo, preço, ano, câmbio, combustível) | Busca por texto livre no estoque | Notificação por e-mail para leads |
| Página individual do veículo com galeria | Histórico de alterações de um veículo | App mobile nativo |
| Botão de interesse via WhatsApp | Compartilhamento em redes sociais | Chat interno / CRM completo |
| Formulário de avaliação de usado (lead) | Múltiplos laudos por veículo | Autenticação com múltiplos papéis (admin/vendedor) |
| CRUD de veículos no admin | Dashboard de métricas de leads | Deploy em produção (domínio, hospedagem) |
| Upload múltiplo de fotos | Reordenar fotos da galeria manualmente | Integração com portais externos (OLX, Webmotors) |
| Marcar veículo em destaque | Ordenação customizada do estoque (mais barato, mais novo) | Testes automatizados (unitários/E2E) |
| Campo de laudo cautelar | Exportar leads em planilha | Cache avançado / CDN |
| Login protegido do admin | Reset de senha do admin | Painel de analytics de tráfego |

## 13. Checklist final ✅

**Frontend**
- [ ] Home com seção de veículos em destaque
- [ ] Estoque com grid de `VeiculoCard`
- [ ] Filtros por marca, modelo, preço, ano, câmbio e combustível
- [ ] Página individual do veículo com rota `[slug]`
- [ ] Galeria de fotos com swipe otimizada para mobile
- [ ] Layout mobile-first responsivo em todas as telas públicas

**Backend**
- [ ] Server Actions de criar/editar/remover veículo
- [ ] Server Action de salvar lead
- [ ] Validação de dados com Zod em toda escrita
- [ ] Middleware protegendo rotas `/admin/*`

**Banco de dados**
- [ ] Tabela `veiculos` criada com todos os campos da seção 4
- [ ] Tabela `leads` criada com todos os campos da seção 4
- [ ] Supabase local rodando via `supabase start`
- [ ] Consultas de filtro do estoque testadas no Supabase Studio

**Admin**
- [ ] Tela de login funcional
- [ ] Listagem e busca de veículos
- [ ] Formulário único reaproveitado para novo/edição
- [ ] Publicar/remover veículo
- [ ] Marcar/desmarcar destaque

**Upload de imagens**
- [ ] Upload múltiplo com preview antes de enviar
- [ ] Fotos salvas no Supabase Storage local
- [ ] Campo de laudo cautelar funcional

**WhatsApp**
- [ ] Botão de interesse com link `wa.me`
- [ ] Mensagem automática com modelo, ano e interesse

**Leads**
- [ ] Formulário de avaliação de usado na troca
- [ ] Leads gravados e visíveis no Supabase Studio (ou listagem no admin)

**UI/UX**
- [ ] Paleta grafite + laranja/dourado aplicada
- [ ] Hierarquia visual da página do veículo definida
- [ ] Botões de conversão com contraste alto

**Segurança**
- [ ] `.env.local` fora do controle de versão
- [ ] Chave `service_role` usada apenas no servidor
- [ ] Validação repetida no servidor, não só no frontend
- [ ] Upload de imagem restrito a tipo/tamanho seguros

**Performance**
- [ ] `next/image` em todas as fotos de veículo
- [ ] `generateMetadata()` por página
- [ ] Auditoria Lighthouse rodada nas 3 páginas públicas

**Testes locais**
- [ ] Fluxo completo de cadastro até exibição no estoque testado
- [ ] Fluxo de lead (interesse e avaliação de troca) testado
- [ ] Acesso ao celular via mesma rede Wi-Fi testado

## 14. Sequência prática de construção 🏗️

| Etapa | Objetivo | O que fazer | Habilidades usadas | Critério de "pronto" |
|---|---|---|---|---|
| Estrutura inicial | Ter o projeto rodando | `create-next-app`, configurar Tailwind e `.env.local` | Seção 5 | `npm run dev` abre a página padrão do Next.js sem erro |
| Layout base | Ter grafite/laranja aplicados | Definir cores no Tailwind, header e footer globais | Seção 8 | Header e footer aparecem em todas as rotas com a paleta correta |
| Home | Vitrine inicial | `VeiculoCard` + seção de destaque com dados mockados | Seção 2 | Home mostra ao menos 3 veículos de exemplo |
| Estoque | Listagem completa | Página `/estoque` com grid e filtros (ainda mockados) | Seção 2 | Filtro por marca/preço muda os cards exibidos |
| Página individual | Detalhe do veículo | Rota `[slug]` com galeria | Seção 2 | Abrir um card leva à página certa do veículo |
| Banco de dados | Dados reais | Criar tabelas `veiculos`/`leads` no Supabase local | Seção 4 | Tabelas visíveis no Supabase Studio local |
| CRUD | Estoque editável | Server Actions de criar/editar/remover | Seção 3 | Um veículo criado via código aparece no estoque |
| Painel admin | Gestão sem código | Login + telas de listagem/formulário | Seção 6 | Dono da loja cadastra um veículo pela interface |
| Upload de fotos | Galeria real | Input múltiplo + Supabase Storage | Seção 6 | Fotos enviadas no admin aparecem na página pública |
| Formulário de avaliação | Captação de lead de troca | Formulário público + Server Action | Seção 7 | Lead enviado aparece na tabela `leads` |
| Integração WhatsApp | Conversão | Botão com link dinâmico | Seção 7 | Clicar no botão abre o WhatsApp com mensagem correta |
| Filtros finais | Estoque real filtrável | Ligar filtros da UI às consultas do Supabase | Seções 3 e 4 | Filtro reflete o banco real, não mais dados mockados |
| Refino mobile | Experiência no celular | Testar cada tela no celular via Wi-Fi | Seção 5 | Nenhum elemento cortado ou ilegível no celular |
| Performance | Qualidade técnica | Rodar Lighthouse e corrigir alertas | Seção 9 | Notas boas em Performance/SEO/Acessibilidade |
| Revisão de segurança | Fechar brechas | Percorrer o checklist da seção 10 | Seção 10 | Todos os itens de segurança do checklist marcados |
| Preparo para publicação futura | Deixar pronto para depois | Ler a seção 16, sem implementar ainda | Seção 16 | Lista de pendências futuras documentada |

## 15. Resultado esperado ao final da trilha 🎯

Ao concluir as nove fases, você será capaz de, sozinho e localmente: rodar um site completo da Californiana Veículos com home, estoque filtrável e página individual por veículo; gerenciar todo o estoque (cadastro, edição, remoção, fotos e laudo cautelar) por um painel admin protegido por login, sem tocar em código; capturar leads reais — tanto interesse direto num veículo via WhatsApp quanto avaliação de usado na troca — persistidos num banco de dados consultável; e validar que tudo isso funciona também no celular, com performance e acessibilidade auditadas, antes de sequer pensar em publicar o sistema na internet.

## 16. Panorama resumido para publicação futura 🚀

Tudo até aqui roda apenas na sua máquina. Quando o sistema estiver pronto e testado localmente, publicá-lo para a loja realmente usar em produção exigirá aprender um conjunto separado de tópicos, que não fazem parte deste guia:

- Hospedagem do frontend Next.js (ex.: Vercel ou similar).
- Migração do Supabase local para um projeto Supabase na nuvem (ou outro Postgres hospedado).
- Configuração de domínio próprio e HTTPS.
- Variáveis de ambiente de produção (equivalentes ao `.env.local`, porém geridas pela plataforma de hospedagem).
- Pipeline de deploy (CI/CD) para publicar atualizações sem downtime.
- Monitoramento e backup do banco de dados em produção.
