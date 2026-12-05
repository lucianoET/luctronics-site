# TODO — site luctronics.com.br

Pendências do site institucional. Contexto e estado completo em `README-ESTADO.md`
do projeto Claude "luctronics". Não cobre os apps da plataforma — cada um tem sua
própria lista no monorepo.

**Estado:** versão nova no ar desde 18/09/2026, na Netlify. Verificado em 20/09:
todas as páginas 200, redirects de URL limpa funcionando, headers de segurança
aplicados, `og.png` e `sitemap.xml` servidos.

---

## 🔴 Bloqueia outras coisas

- [ ] **Redeploy pendente.** `privacidade.html` mudou depois da publicação (data de
      atualização corrigida para 18/09). O que está no ar ainda diz 20/ago.
- [ ] **Demo pública do PMOC**, com organização genérica e sem dados do CMASM.
      É o que destrava linkar um sistema real na landing — hoje todo CTA de
      "ver funcionando" cai em agendar demonstração, porque o portal do cliente
      carrega dados operacionais reais e identifica a OM.
- [ ] **Conectar o repo à Netlify.** O repo já existe:
      <https://github.com/lucianoET/luctronics-site> (público, `main`). Falta
      conferir no painel da Netlify se o projeto está em deploy manual e, se
      estiver, apontá-lo para o repositório — cada commit passa a publicar sozinho.

## 🟡 Conteúdo e identidade

- [ ] **E-mail do domínio.** O site usa `luctronics@gmail.com` em contato, privacidade,
      termos e documentação. Um `contato@luctronics.com.br` muda a percepção do
      negócio mais que qualquer ajuste de layout.
- [ ] **Decidir sobre `luctronics.com`.** Não resolve. Registrar e redirecionar para
      o `.com.br`, ou abandonar de vez — hoje está no meio do caminho.
- [ ] **Status do AirQ e do Sentinela na landing.** Ambos aparecem como
      "em desenvolvimento". O AirQ tem bloqueador registrado no firmware
      (alimentação do KY-037/038) — quando destravar, atualizar aqui.
- [ ] **Referências de cliente.** A landing diz "referências disponíveis sob
      solicitação". Vale ter pelo menos uma declaração formal pronta antes de a
      primeira pessoa pedir.

## 🟢 Técnico

- [ ] **Lighthouse** com o site já publicado. Nunca foi medido em produção.
- [ ] **Testar o preview de compartilhamento** de verdade no WhatsApp e no LinkedIn.
      O `og.png` está servido e correto, mas o cache dessas plataformas é próprio.
- [ ] **Analytics — decidir se quer.** Hoje não tem nenhum. Se quiser, precisa ser
      sem cookie (Plausible, Umami, ou o próprio painel da Netlify) para não
      contradizer o item 2.3 da política de privacidade, que afirma não haver
      pixel nem perfilamento.

## 🔵 Manutenção recorrente

- [ ] Revisar os números da landing quando os módulos mudarem. Hoje: 12 módulos,
      171 climatização, ~500 instrumentos, 49 paióis, 150 locais, 206 itens.
      Fonte da verdade é o portal em produção, não este arquivo.
- [ ] Atualizar a data de "Última atualização" em `privacidade.html` e `termos.html`
      sempre que houver mudança material. `termos.html` está em 20/ago e continua
      correto — não foi alterado desde então.
- [ ] `_arquivo/` guarda ~7 MB de imagens órfãs e o backup do index original.
      Está fora do git e do deploy. Limpar quando não fizer mais falta.

---

## Feito

- [x] Marca v1.0 aplicada: símbolo "L" na navegação e no rodapé de todas as páginas,
      wordmark de uma cor, `favicon.svg` + `favicon.ico` + `apple-touch-icon.png`,
      `logo.png` novo — 05/12
- [x] `og.png` refeito com a marca nova e **sem números exatos de inventário**
      (o antigo mostrava 171 / ~500 / 49 paióis). Arte oficial da marca: `imagens/og-site-1200x630.png` do kit de marca, que tem os scripts em `_fonte/` — 05/12
- [x] Fontes servidas do próprio site (`assets/fonts/`), sem Google Fonts — 05/12
- [x] Página 404 própria (antes caía na página padrão da Netlify) — 05/12
- [x] Emojis dos cartões trocados por ícones SVG; mockup do hero corrigido no
      celular; URL fictícia `/dashboard` removida — 05/12
- [x] Dados estruturados (schema.org `Organization`) no `index.html` — 05/12
- [x] Publicar a versão nova (estava no ar a de agosto, com o título antigo) — 18/09
- [x] Sincronizar módulos com o sistema em produção: 8 → 12, mais Paióis, Gestão e
      Qualidade, Equipes, Bio e Energia e água — 18/09
- [x] Corrigir link quebrado do GitHub (`luctronics-ET` dava 404) — 18/09
- [x] `og:image`, `twitter:image` e `theme-color` com `og.png` 1200×630 — 18/09
- [x] Acessibilidade: `<main>`, skip link, `scroll-margin-top` nas âncoras,
      animação respeitando `prefers-reduced-motion` — 18/09
- [x] `robots.txt`, `sitemap.xml`, `netlify.toml` com headers e redirects — 18/09
- [x] Corrigir provedores de hospedagem na política de privacidade — 18/09
- [x] Repo git iniciado e ~7 MB de imagens órfãs tiradas do deploy — 18/09
- [x] Publicar `luctronics-site` no GitHub como `lucianoET/luctronics-site`,
      público, 3 commits — 21/09. Ficou na conta pessoal, e não na org
      `luctronicserp`, porque é lá que vivem todos os outros repos; a org existe
      mas está vazia.
- [x] Corrigir os remotes mortos: a conta `luctronics-ET` foi renomeada para
      `lucianoET` e 21 repos locais ainda apontavam para o nome antigo,
      funcionando só por redirect do GitHub — 21/09
