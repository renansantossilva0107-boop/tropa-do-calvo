# Fonte + bordões — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Trocar a tipografia do site por Unbounded/Manrope e inserir os bordões da Tropa nos pontos aprovados.

**Architecture:** Edição direta do arquivo único `index.html` (CSS inline + HTML). Sem build, sem dependências novas além das Google Fonts.

**Tech Stack:** HTML/CSS estático, Google Fonts.

**Spec:** `docs/superpowers/specs/2026-12-11-fonte-e-bordoes-design.md`

## Global Constraints
- Cores mantidas: `--bg:#0b0d0b`, `--lime:#c9fb45`.
- Títulos: Unbounded 800/900. Texto: Manrope 400–800.
- Bordões exatos: "A informação que chega é...", "OH JOGADAA", "FUUUUUUU" / "FUUUUUUUUUU".
- Nenhum bordão atribuído a pessoa; nada de tema telejornal.
- Não quebrar quiz, menu mobile, reveal, reduced-motion.

## Review Focus
- Celular 375px: h1 e títulos de seção não podem estourar horizontalmente (sem scroll lateral).
- Crest "TC" em Unbounded precisa caber no escudo (264px).
- Tags de jogos longas ("EA Sports FC / FIFA") quebram sem estourar.
- Fonte falhando ao carregar: fallback `system-ui, sans-serif` legível.
- Ticker continua em loop contínuo (conteúdo duplicado igual nas duas metades).

---

### Task 1: Tipografia
**Files:** Modify `index.html` (link de fontes, linha 7; bloco `<style>`)

- [ ] Trocar o link de fontes por `Unbounded:wght@600;800;900` + `Manrope:wght@400;500;600;700;800`.
- [ ] Substituir toda ocorrência de `'Barlow Condensed'` por `'Unbounded'` e `'DM Sans'` por `'Manrope'`, com fallback `system-ui,sans-serif` no body.
- [ ] Reduzir tamanhos (Unbounded ≈ 1,4× mais larga): h1 `clamp(40px,6.2vw,76px)`; h2 de seção `clamp(30px,4.2vw,48px)`; manifesto h2 `clamp(32px,4.8vw,58px)`; join h2 `clamp(36px,5.6vw,64px)`; crestmark ~`92px`; textos de card/tags/crew ~70% do atual; zerar letter-spacing negativo forte.
- [ ] Verificar: screenshot desktop e 375px; `document.documentElement.scrollWidth <= innerWidth` no celular.

### Task 2: Bordões
**Files:** Modify `index.html` (hero, ticker)

- [ ] Eyebrow do hero: "A informação que chega é...".
- [ ] Substituir `.stamp` ("⚡ Sem cabelo, com presença") por cartão "FUUUUUUU" + "o som oficial de quando o jogo dá ruim".
- [ ] Ticker: sequência `OH JOGADAA ✳ SEM CAÔ ✳ FUUUUUUUUUU ✳ SÓ RESENHA ✳ FECHA COM A TROPA ✳`, duplicada.
- [ ] Verificar: screenshot do hero; quiz ainda avança e finaliza.
- [ ] Commit (somente se o usuário pedir).
