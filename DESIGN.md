# DESIGN.md — Proeza Digital

Sistema de identidade visual consolidado a partir do **Guia de Identidade Visual** (38p) e dos templates HTML/CSS.

**Stack de referência:** HTML5 + CSS3 · tokens em `tokens/` · sem frameworks UI  
**Créditos:** Jorge Trabuco / um2 Marketing · Revisão: Brisa Araújo

---

## 1. Princípios

1. **Consistência > variedade** — padrão oficial = elementos com ocorrência > 60% nos materiais.
2. **Verde marca como âncora** — CTAs, faixas, pill e links usam `#249E6B`.
3. **Decorativos obrigatórios** — monograma PD, marca d’água, pill superior e faixa de base.
4. **Fundo branco no conteúdo** — capas/seções em verde ou charcoal; corpo editorial claro.
5. **Tokens primeiro** — ajustar escala só em `tokens/variables.css` ou `tokens/tokens.json`.

---

## 2. Posicionamento

| Item | Conteúdo |
| --- | --- |
| Negócio | Agência digital — TI e marketing para PMEs |
| Conceito do símbolo | Confiança e tradição no monograma **P + D** |
| Público | Empresários que precisam de apoio para focar no negócio |
| Palavras-chave | Inovação · Tecnologia · Digital · Programação · Avanço · Facilidade · Futuro |
| Contato | contato@proezadigital.com.br · www.proezadigital.com.br |

---

## 3. Cores

### Principal

| Nome | HEX | Pantone | Uso |
| --- | --- | --- | --- |
| Verde | `#249E6B` | 2417 C | Marca, CTAs, pill, links |
| Verde capa | `#1A9D6A` | — | Capas / encerramento |
| Verde profundo | `#1F624C` | — | Hover, rodapé fino |
| Charcoal | `#1D252D` | 433 C | Texto, fundos escuros |
| Mist | `#DBE2E9` | 649 C | Fundos claros, tags |

### Apoio (parcimônia)

| Nome | HEX | Pantone | Uso |
| --- | --- | --- | --- |
| Laranja | `#FC4C02` | 1655 C | Destaque pontual |
| Verde claro | `#79D97C` | 2268 C | Ícones / suporte |
| Dourado | `#FFBF3F` | 136 C | Suporte / alertas |

**Gradiente institucional:** `#249E6B` → `#1D252D` (90°).

---

## 4. Tipografia

| Papel | Família | Quando |
| --- | --- | --- |
| Primária | Source Sans Pro / Source Sans 3 | Corpo, UI, tabelas, botões |
| Display | Poppins | Títulos de slides, eyebrow, brand text |
| Apoio | Special Elite | Peças expressivas (opcional) |

- Wordmark: **Proeza** bold + **Digital** regular  
- Títulos de seção: caixa alta + tracking amplo (`0.12em`–`0.18em`)  
- Não substituir a tipografia do wordmark

---

## 5. Logo e monograma

### Lockups

| Variação | Layout | Prefixo de arquivo |
| --- | --- | --- |
| Vertical | Monograma acima do wordmark | `logo-vertical-*` |
| Horizontal | Monograma + nome em linha | `logo-horizontal-*` |
| Alternativa | Monograma + nome empilhado | `logo-alternativa-*` |

### Modos

| Sufixo | Uso |
| --- | --- |
| `-cor` | Colorido em fundo claro |
| `-cor-inversa` / `-cor-02-inversa` | Fundos escuros |
| `-monocromatico(a)` | 1 cor |
| `-*-inversa` | Monocromático em fundo escuro |

### Regras

- Resguardar área de proteção (“arejamento”)
- Proporção guiada por φ ≈ 1,618 no guia oficial
- Ajuste óptico do monograma para aplicação negativa
- Detalhes e usos proibidos → [`docs/logo.md`](docs/logo.md)

---

## 6. Moldura institucional (Frame)

```
┌─ pill verde (topo esquerdo) ─────────────────┐
│  [logo]                         meta         │
│  conteúdo  ·····  monograma marca d’água     │
├─ padrão │ charcoal │ verde ─ (documento) ────┤
│  ─── faixa fina / gradiente (slide) ───────  │
└──────────────────────────────────────────────┘
```

| Elemento | Status |
| --- | --- |
| Pill verde superior | Obrigatório |
| Faixa inferior | Obrigatório |
| Monograma PD | Obrigatório |
| Marca d’água monograma | Obrigatório |
| Padrão monograma repetido | Opcional (papelaria / painéis) |
| Special Elite | Apoio |

---

## 7. Componentes de UI (templates)

| Componente | Notas |
| --- | --- |
| Eyebrow / label | Pill verde, Poppins, uppercase |
| Info box | Borda esquerda 4px (verde / laranja / dark) |
| Botão | Verde sólido; ghost em fundos escuros; radius 4px |
| Tabela | Thead verde, zebra soft |
| Tags | Fundo Mist, pill, uppercase |
| Brand | Logo ~44–56px de altura, `width: auto` |

Tokens e CSS: [`tokens/variables.css`](tokens/variables.css).

---

## 8. Superfícies

Resumo — detalhes em [`docs/surfaces.md`](docs/surfaces.md).

| Superfície | Formato | Padrão |
| --- | --- | --- |
| Documento | A4 / página | Pill + watermark + rodapé tripartido |
| Slides | 1280×720 (16:9) | Capa / seção / conteúdo / split / final |
| E-mail | Tabelas + inline | Padrão (logo) ou compacta (monograma) |
| Social | 1080×1350 (4:5) | Grid 6 colunas + watermark |
| Site | Landing | Hero escuro, CTAs verdes, footer verde |

CTA recorrente do site: **“Agende uma consultoria gratuita”**.

---

## 9. Ocorrência (corpus)

Corpus: guia IV, cards sociais, mockup de site, papelaria, texturas, lockups.

| Elemento | Ocorrência | Status |
| --- | --- | --- |
| Verde marca | 10/10 | Obrigatório |
| Monograma PD | 10/10 | Obrigatório |
| Source Sans Pro | 10/10 | Obrigatório |
| Charcoal em textos | 9/10 | Obrigatório |
| Faixa inferior | 9/10 | Obrigatório |
| Pill superior | 8/10 | Obrigatório |
| Fundo branco (conteúdo) | 8/10 | Obrigatório |
| Marca d’água | 7/10 | Obrigatório |
| Padrão monograma | 5/10 | Opcional |
| Special Elite | 3/10 | Apoio |

---

## 10. Do / Don’t

### Do

- Começar peças pelos templates oficiais ou por esta documentação
- Manter pill + watermark + faixa em materiais institucionais
- Usar laranja só para ênfase pontual
- Alterar escala via tokens

### Don’t

- Distorcer, rotacionar, contornar ou recolorir o logo fora das variantes
- Trocar tipografia do wordmark
- Usar paleta de apoio como base de página
- Introduzir frameworks UI nos templates oficiais
- Remover o monograma das peças institucionais

---

## 11. Como usar este projeto

1. **Consultar marca** → este `DESIGN.md` + `index.html`
2. **Implementar UI** → importar `tokens/variables.css`
3. **Produzir documentos/slides** → repo `proeza-digital-templates`
4. **Assets originais** → `~/Downloads/Proeza Digital 2` (ver [`docs/sources.md`](docs/sources.md))
