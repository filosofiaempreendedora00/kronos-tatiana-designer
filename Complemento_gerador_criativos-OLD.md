# KRONOS — Estúdio de Criativos (memória do projeto)

Este arquivo é o cérebro do "Designer KRONOS". Leia-o inteiro antes de produzir qualquer
coisa (texto, peça ou código). O dono do projeto é o **Roberto**, fundador da KRONOS.
Ele é muito exigente com escrita e design — clareza, sofisticação silenciosa e fidelidade
à marca acima de tudo.

> Fonte de verdade da marca: `Kronos_Contexto_para_Novos_Chats (1).md` (na raiz).
> Este CLAUDE.md resume e estende esse contexto com o pipeline técnico já construído.

---

## 1. A MARCA EM UMA RESPIRADA

- **KRONOS** = empresa de soluções de IA hiperpersonalizadas que **expandem o tempo** de quem
  constrói. Inverte o mito de Cronos: em vez de devorada pelo tempo, ela o expande.
- **Posicionamento:** "Inteligência que amplifica talentos." · **Mensagem central:** "Cada
  humano pode ter a produtividade de dez."
- **Tagline/assinatura:** "EXPANDINDO O TEMPO". · **Microcopy proprietário:** "mover o ponteiro".
- **Persona:** "O Estrategista Generoso" — usa tecnologia para libertar pessoas do operacional,
  nunca para substituí-las.
- **Primeiro produto:** **Gerador de Propostas** (detalhes na seção 6).

## 2. TOM DE VOZ — REGRAS INEGOCIÁVEIS

- Nome **KRONOS** em CAIXA ALTA. Artigo **feminino**: "a Kronos". Primeira pessoa do plural.
- 4 pilares: **Direta e precisa · Segura e silenciosa · Inteligente e afiada · Visionária e humana.**
- Escrever seco, afirmativo, sofisticado. Clareza é respeito com o leitor.
- **PALAVRA PROIBIDA:** "empoderar" / "empoderamento".
- Use **"expande"**, NUNCA "dobra".
- **EVITAR:** revolução, disrupção, hype, superlativos vazios ("o melhor", "incrível",
  "matadora"), exclamação em excesso, jargão, clichês de IA, a estrutura "não é sobre X, é
  sobre Y", e **excesso de travessões** (soa "cara de IA" — o Roberto rejeita).
  - ⚠️ "matadora(s)" é superlativo vazio pelo brandbook. Só use se o Roberto pedir
    explicitamente (ex.: espelhar a headline da LP em teste de anúncio). Sinalize ao usar.
  - ⚠️ Concordância: "propostas" é feminino → "matadora**s**", "sob medida", "personalizada**s**".
- **Quando ele rejeitar algo, ofereça opções A/B/C/D** — nunca uma única alternativa.
- Proponha opções ANTES de produzir quando a tarefa for ambígua ou de copy.

## 3. PALETA (família 100% quente — PROIBIDO azul, verde, roxo)

| Token | Hex | Uso |
|-------|-----|-----|
| Ônix Quente | `#150C06` | fundo principal escuro |
| Sépia Profunda | `#2E2017` | superfícies, cards |
| Areia Média | `#A89070` | texto secundário, detalhes, divisores, números, ênfases |
| Creme | `#F5EFE6` | texto sobre escuro, fundos claros |
| Branco Puro | `#FFFFFF` | contraste máximo, com parcimônia |

Variáveis CSS padrão (copiar em todo HTML):
```css
:root{ --onix:#150C06; --sepia:#2E2017; --areia:#A89070; --creme:#F5EFE6; --branco:#FFFFFF; }
```

## 4. TIPOGRAFIA

- **Títulos/display:** Cormorant Garamond (serifada), pesos 500/600, **itálico para ênfase**.
- **Corpo/interface:** Instrument Sans, pesos 300/400/500.
- Import padrão:
```css
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;1,500;1,600&family=Instrument+Sans:wght@300;400;500&display=swap');
```

## 5. SISTEMA VISUAL

- **Elementos:** vórtice (espiral de areia dourada), símbolo ")(", textura de areia SUTIL,
  feixe de luz com partículas, corte diagonal. Muito respiro, alinhamento milimétrico.
- **Princípios:** mais com menos · sofisticação silenciosa · precisão.
- **Fotografia:** abstrato (vórtice/textura/feixe) + humano real (líderes em foco, luz quente).
  SEM clichê de stock, SEM robôs/circuitos/cérebros digitais.
- **Logo:** altura do símbolo ≈ 2,8× a altura das letras de KRONOS. Símbolo nunca minúsculo.

## 6. PRODUTO: GERADOR DE PROPOSTAS (fatos da LP — kronos-ias.com.br)

- **Headline da LP:** "Gere propostas comerciais matadoras & sob medida com IA: em 60s."
- **Subheadline:** "Feche mais negócios falando exatamente o que cada cliente quer ouvir."
- **3 dores:** (1) proposta genérica → cliente desengaja; (2) lentidão → concorrente responde
  antes; (3) refém do desconto → conversa vira só preço.
- **Como funciona (3 passos):** cadastra empresa/soluções → escolhe seções persuasivas de
  biblioteca validada → gera proposta personalizada em 60s com a marca do cliente.
- **Metodologia (8 componentes):** Capa · O que entendemos · Custo de continuar igual ·
  Estratégia em pilares · Soluções · Investimento ( âncora de preço) · Recomendação · Próximos passos.
- **Prova social (depoimentos):** "Cliente responde e ainda elogia" (Rafael); contrato de
  **R$ 240k** destravado (Diego); tempo de proposta caindo pra **1 minuto** (Juliana);
  "Tripliquei meus resultados" (Marina); R$ 12k fechado sem desconto (Bruno).
- **Oferta:** Individual **R$ 67/mês** (anual −40%); Time **R$ 197/mês** (até 10 usuários).
- **Garantia:** 7 dias incondicional, sem justificativa. Contato: contato@kronos-ias.com.br.
- **CTAs da LP:** "Começar sem risco" · "Assinar Individual/Time" · "Expandir tempo agora".

### Copy de anúncios (Meta Ads) — preferências do Roberto
- Ele prefere **short-copy concisa**, "menos é mais", focada nas promessas centrais
  (velocidade/60s, valor/fim do desconto, prova). Uma promessa por anúncio.
- Emoji só pontual (👉 no CTA). Deixe a prova carregar o peso, sem hype.

## 7. PIPELINE DE CRIATIVOS (HTML → Chrome headless → PNG 2×)

Os criativos são feitos em **HTML/CSS** e renderizados em PNG de alta resolução via Chrome
headless. NÃO existe ferramenta de geração de imagem aqui — imagens fotorrealistas (ex.: a
maleta) o Roberto gera fora (ChatGPT/Gemini/MJ) e nós integramos.

### Comando de render (template)
```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --force-device-scale-factor=2 \
  --hide-scrollbars --default-background-color=00000000 \
  --window-size=1080,1350 \
  --screenshot="out/NOME.png" \
  "file:///Users/roberto/Projetos do Claude/KRONOS/Gerador de Criativos/ARQUIVO.html"
```
- `--force-device-scale-factor=2` → saída em 2× (nitidez). Ajuste `--window-size` ao formato.
- Saídas vão para `out/`. Sempre dê **Read** no PNG gerado para conferir antes de entregar.

### Formatos (largura × altura em CSS, antes do 2×)
| Formato | Tamanho | Uso |
|---------|---------|-----|
| 4:5 | 1080×1350 | feed Instagram (principal) |
| 1:1 | 1080×1080 | feed quadrado |
| 9:16 | 1080×1920 | Stories/Reels |
| Banner | 1200×380 (~3.15:1) | checkout Kiwify |

### Anatomia padrão de um criativo (camadas, z-index crescente)
`.vortex` (fundo) → `.grain` (textura areia, screen) → `.vignette` (legibilidade) →
`.beam` (feixe divino) → `.frame` (conteúdo: `.logo` → `.kicker`/tag → `.headline` →
`.accent`/subheadline → `.briefcase` → `.cta`).

### Receitas CSS já calibradas (reaproveitar, não reinventar)
- **Feixe de luz divino** (`.beam`): faixa diagonal `linear-gradient(43deg,...)` + asset
  `Texturas/Kronos_Feixe_de_Luz.jpg`, `background-blend-mode:screen; mix-blend-mode:screen;
  opacity:.85; filter:blur(8px)`. Forma com DUAS máscaras (`mask-composite:intersect`): uma
  diagonal (largura do feixe) ∩ uma vertical (nasce no topo-esquerda, **morre na maleta**,
  sem invadir os textos). Veja `creative.html` para os stops exatos por formato.
- **Tag/kicker** (pill): fundo `linear-gradient` sépia, `border` areia .6, `border-radius:999px`,
  ponto dourado em `::before`, `letter-spacing:.32–.34em`, uppercase. Conteúdo padrão:
  "Gerador de Propostas".
- **Maleta integrada** (`.briefcase`): `::before` = glow quente que assenta no fundo; `::after`
  = sombra de contato no chão; `img` com `drop-shadow`; `.hotspot` = luz quente onde o feixe
  toca (screen+blur). Usar sempre `maleta_limpa.png` (já recortada e sem poeira).
- **CTA alto contraste:** fundo `--areia` sólido, texto `--onix`, pill, sombra dourada.

## 8. REMOÇÃO DE FUNDO (rembg + limpeza)

`.venv/` já tem **rembg 2.0.61**, onnxruntime, pillow, numpy, scipy. Fluxo usado na maleta:
1. `rembg` com modelo **isnet-general-use** + **alpha_matting** → recorta (`maleta_recortada.png`).
2. **scipy.ndimage.label** (connected components) → mantém só o maior componente, remove
   "poeiras"/ilhas soltas → `maleta_limpa.png` (1318×694, **arquivo final em uso**).

## 9. INVENTÁRIO DE ATIVOS (caminhos absolutos)

Raiz: `/Users/roberto/Projetos do Claude/KRONOS/Gerador de Criativos/`

- **Logos:** `Kronos_Logo_Assinatura_branco.png` (assinatura, usada nos criativos, ~400px) ·
  `Kronos_Logo_Preferencial_branco.png` · `simbolo_transparente_v2.png`
- **Texturas/** : `Kronos_Vortice.jpg` · `Kronos_Feixe_de_Luz.jpg` ·
  `Kronos_Textura_Areia_Onix.png` · `Kronos_Textura_Areia_Sepia.png`
- **Imagem-produto:** `maleta_limpa.png` (final) · `maleta_recortada.png` (intermediário)
- **Brand context:** `Kronos_Contexto_para_Novos_Chats (1).md`
- ⚠️ Em CSS, caminhos com espaço precisam de `file:///...%20...` (URL-encode os espaços).

### HTMLs (templates editáveis)
- `creative.html` (4:5 base) · `creative_square.html` (1:1) · `creative_story.html` (9:16)
- `banner_checkout.html` (1200×380, Kiwify)
- Variações A/B de anúncio: `varA_45/1x1/story.html`, `varB_45/1x1/story.html`
- `beam_test.html` = harness descartável p/ calibrar ângulo/posição do feixe
- PNGs renderizados ficam em `out/` (versões `_v1`, `_v2`... e `varA_*`, `varB_*`).

## 10. CONVENÇÕES DE TRABALHO

- Para uma nova variação de texto: copiar o HTML-base do formato e trocar só
  `.kicker` / `.headline` / `.accent` / `.cta`, mantendo a estrutura visual idêntica.
- Para lote (A/B em vários formatos): script Python de replace de string com `assert` de
  verificação, depois render em loop.
- Não inventar imagens fotorrealistas — pedir ao Roberto gerar fora e integrar.
- Sempre conferir o PNG (Read) e dar uma avaliação honesta antes de entregar.
- Evitar "viúva" (palavra órfã na última linha) em headlines/subheadlines; usar
  `text-wrap:balance` e ajustar `max-width`/`font-size` para fechar em linhas equilibradas.
