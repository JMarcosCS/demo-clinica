# Clínica Aurora

Demo de site para clínica — tratamentos, equipe e agendamento online.

> **Projeto demonstrativo.** Marca fictícia, criada para portfólio. Não representa
> nenhum negócio real.

## O que tem aqui

- **Bilíngue PT-BR / EN-US** — alternância no menu, com preferência salva no navegador.
  Também aceita `?lang=en` na URL.
- **Tema claro e escuro** — segue a preferência do sistema.
- **Sem dependências** — um único `index.html`. Sem build, sem framework, sem CDN de JS.
  As únicas requisições externas são as fontes do Google Fonts.
- **Acessibilidade** — foco visível, `aria-pressed` nos controles e `prefers-reduced-motion`
  respeitado (as animações param para quem pediu menos movimento).

## Design

Newsreader + Figtree · petróleo e sálvia · aurora animada em canvas · agendamento com seleção de horário

Todas as imagens são geradas em `<canvas>` — nada de banco de imagens. Para usar fotos
reais, basta trocar os `<canvas>` por `<img>`.

## Personalizar

Tudo o que muda de cliente para cliente está em dois blocos comentados:

| Onde | O que controla |
|---|---|
| `:root` no topo do `<style>` | cores, fontes e escala tipográfica |
| `const CONFIG` no topo do `<script>` | nome, WhatsApp, produtos/serviços e preços |

Trocar de marca leva alguns minutos: editar esses dois blocos e recarregar.

## Rodar localmente

```bash
python3 -m http.server 8000
```

Depois abra `http://localhost:8000`.

---

Design e código — **João Marcos Saccani**
[linkedin.com/in/joaomarcoscs](https://www.linkedin.com/in/joaomarcoscs/)
