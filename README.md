<p align="center">
  <a href="https://luctronics.com.br">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-escuro.png">
      <img alt="Luctronics" src=".github/assets/logo-claro.png" width="320">
    </picture>
  </a>
</p>

<h3 align="center">Controle, monitoramento e gestão de infraestrutura</h3>

<p align="center">
  Soluções modulares e integradas para sistemas prediais, ativos e manutenção.
</p>

<p align="center">
  <a href="https://luctronics.com.br"><img alt="Site" src="https://img.shields.io/badge/site-luctronics.com.br-0057FF?style=flat-square"></a>
  <img alt="Hospedagem: Cloudflare Workers" src="https://img.shields.io/badge/hospedagem-Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white">
  <img alt="HTML estático" src="https://img.shields.io/badge/HTML-est%C3%A1tico%2C%20sem%20build-0A0F1E?style=flat-square&logo=html5&logoColor=white">
  <img alt="Idioma: português" src="https://img.shields.io/badge/idioma-pt--BR-7EB5FF?style=flat-square">
</p>

<p align="center">
  <a href="https://luctronics.com.br"><strong>Ver o site</strong></a> ·
  <a href="https://luctronics.com.br/documentacao">Documentação</a> ·
  <a href="https://luctronics.com.br/#contato">Agendar demonstração</a>
</p>

---

Este repositório é o **site institucional da Luctronics**, publicado em
[luctronics.com.br](https://luctronics.com.br). A Luctronics instala, integra e mantém
sistemas eletrônicos e de software para controle, monitoramento e gestão de infraestrutura.
São duas frentes que trabalham juntas:

- **Luctronics CMMS** (`luctronics.cmms`): plataforma de gestão da manutenção
  (CMMS, *Computerized Maintenance Management System*), organizada em módulos
  independentes e integrados (`cmms.<módulo>`).
- **Sensores e equipamentos**: dispositivos IoT sem fio que alimentam a plataforma com
  medições em tempo real.

## O que o site apresenta

**Luctronics CMMS**, um módulo por frente de trabalho:

| Módulo | Situação | | Módulo | Situação |
|---|---|---|---|---|
| [Ar-condicionado (PMOC)](https://luctronics.com.br/sistema/ar-condicionado) | 🟢 Em operação | | [Equipes](https://luctronics.com.br/sistema/equipes) | 🔵 Em implantação |
| [Calibração](https://luctronics.com.br/sistema/calibracao) | 🟢 Em operação | | [Mapa](https://luctronics.com.br/sistema/mapa) | 🟡 Beta |
| [Predial (NBR 5674 / 16747)](https://luctronics.com.br/sistema/predial) | 🟢 Em operação | | [Áreas verdes](https://luctronics.com.br/sistema/areas-verdes) | 🟡 Beta |
| [Elétrica](https://luctronics.com.br/sistema/eletrica) | 🟢 Em operação | | [Depósitos](https://luctronics.com.br/sistema/depositos) | ⚪ Demonstração |
| [Máquinas de corte](https://luctronics.com.br/sistema/maquinas) | 🟢 Em operação | | [Energia e água](https://luctronics.com.br/sistema/energia) | ⚪ Demonstração |
| [Frota](https://luctronics.com.br/sistema/frota) | 🟢 Em operação | | | |
| [Aviso sonoro](https://luctronics.com.br/sistema/aviso-sonoro) | 🟢 Em operação | | | |
| [Gestão e qualidade](https://luctronics.com.br/sistema/gestao) | 🟢 Em operação | | | |

**Equipamentos e sensores:**

| Produto | O que faz | Situação |
|---|---|---|
| [Aguada](https://luctronics.com.br/produtos/aguada) | Nível das caixas d'água e estado das bombas, sem fio | 🟢 Disponível |
| [AirQ](https://luctronics.com.br/produtos/airq) | Qualidade do ar e desempenho do ar-condicionado | 🟣 Em desenvolvimento |
| [Câmeras inteligentes](https://luctronics.com.br/produtos/cameras) | Alertas com IA sobre as câmeras que você já tem | 🟣 Em desenvolvimento |
| [Rastreador de veículos](https://luctronics.com.br/produtos/rastreador) | Trajeto gravado e enviado sozinho ao voltar à base | 🟣 Em desenvolvimento |

> A situação de cada item vem de uma fonte só, `tools/paginas.py`. A tabela acima é um
> retrato dela; se as duas divergirem, vale o script.

## Estrutura

```
.
├── index.html            landing page
├── documentacao.html     detalhes técnicos de cada módulo
├── privacidade.html      política de privacidade
├── termos.html           termos de uso
├── sistema/*.html        uma página por módulo do sistema   ┐ geradas por
├── produtos/*.html       uma página por equipamento         ┘ tools/paginas.py
├── assets/               site.css e menu.js compartilhados
├── tools/paginas.py      fonte única de nomes, situação e números de cada app
├── wrangler.jsonc        publicação na Cloudflare (Worker `luctronics-site`, só assets)
├── .assetsignore         arquivos do repo que NÃO vão para o ar
├── _redirects            QR codes (/q/*) e redirects
├── _headers              headers de segurança
├── netlify.toml          legado da Netlify, sai quando o site antigo for apagado
├── og.png, logo.png      imagem de compartilhamento e logo
├── robots.txt, sitemap.xml
└── TODO.md               pendências do site
```

## Como editar

O site é **HTML estático, sem framework e sem etapa de build**. Abra o arquivo, edite e
publique.

- **Mudou o status ou o texto de um módulo/produto?** Edite a lista `APPS` em
  `tools/paginas.py` e rode, na raiz do repositório:
  ```bash
  python3 tools/paginas.py
  ```
  Ele regenera `sistema/*.html`, `produtos/*.html`, os cartões da landing e o `sitemap.xml`.
  Não tem dependências além do Python 3.
- **Ver localmente:**
  ```bash
  python3 -m http.server 8000   # http://localhost:8000
  ```
  O servidor do Python não aplica `_redirects` nem as URLs limpas. Para ver igual à
  produção: `npx wrangler dev` (http://localhost:8787).

### Regras de conteúdo

- Na landing, linguagem de quem cuida da manutenção, sem jargão técnico. Os detalhes
  técnicos ficam na Documentação e nas páginas de cada módulo.
- Nenhum dado que identifique cliente: nome, órgão, local ou número exato de inventário.
- Status sempre com texto junto, nunca só a cor.

## Publicação

Hospedado na **Cloudflare**, num Worker só de assets (`luctronics-site`), sem código e
sem build. O Worker está ligado a este repositório: **cada push em `main` publica
sozinho** em [luctronics.com.br](https://luctronics.com.br). O `www` redireciona (301)
para o domínio sem `www`.

- `wrangler.jsonc` publica a raiz do repositório; `.assetsignore` tira do ar os arquivos
  de trabalho (`tools/`, `_arquivo/`, `TODO.md`, `README.md`, `.github/`, configs).
- URLs limpas: `/documentacao` serve `documentacao.html`, e `/documentacao.html`
  redireciona para `/documentacao`.
- `_redirects` cuida dos QR codes impressos (`/q/<slug>`): o destino muda aqui sem
  reimprimir o adesivo. `_headers` aplica os headers de segurança.

Publicação manual, se precisar:

```bash
npx wrangler deploy
```

## Identidade visual

Cores, fontes e logos seguem os tokens da marca Luctronics (tema escuro `#0A0F1E`,
azul da marca `#0057FF` / `#7EB5FF`, fontes Inter e JetBrains Mono). A imagem de
prévia para redes sociais deste repositório está em
[`.github/assets/social-preview.png`](.github/assets/social-preview.png).

---

<p align="center">
  <sub>© Luctronics · <a href="https://luctronics.com.br/termos">Termos</a> · <a href="https://luctronics.com.br/privacidade">Privacidade</a></sub>
</p>
