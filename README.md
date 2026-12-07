# BARTH. — Agência Boutique

Agência de gestão de redes sociais e produção de conteúdo: estratégia, captação presencial de fotografia e vídeo, edição de conteúdos e gestão digital de marcas.

## Identidade visual

Todos os ficheiros da marca estão na pasta [`identidade-visual/`](identidade-visual/).

| Pasta | Conteúdo |
|---|---|
| `logotipo/` | Logótipo principal e versão compacta, em SVG vetorial e PNG transparente (bordô e marfim), e versões com fundo marfim e vinho |
| `simbolo/` | Estrela de oito pontas, órbita e símbolo completo, em SVG e PNG transparente (bordô, marfim e vinho) |
| `pranchas/marca/` | Painel de identidade, logótipos, símbolo, paleta e tipografia |
| `pranchas/papelaria/` | Cartão de visita (frente e verso), marca de água e capa de apresentação comercial |
| `pranchas/facebook/` | Foto de capa (1640 × 624), foto de perfil e imagem de publicação (1200 × 630) |
| `pranchas/instagram/` | Fotografia de perfil, capas de destaques, posts (1080 × 1350), Stories e capa de Reels (1080 × 1920) |
| `pdf/` | Cartão de visita (85 × 55 mm) e capa de apresentação, prontos para impressão ou envio |
| `fontes/` | Cormorant Garamond e Montserrat (licença SIL Open Font) |

### Paleta

| Cor | HEX | Utilização |
|---|---|---|
| Marfim | `#F2EBDD` | Fundo principal |
| Bordô | `#6D2638` | Logótipo e elementos gráficos |
| Vinho | `#4A0D1B` | Versões escuras e institucionais |
| Carvão | `#24211F` | Texto e contraste |
| Taupe | `#A89A83` | Neutro de apoio |

Sem cores adicionais, gradientes, dourado metálico ou efeitos luminosos.

### Tipografia

- **Títulos e destaques:** Canela. Nos ficheiros foi usada a Cormorant Garamond, uma alternativa gratuita de alto contraste.
- **Textos de apoio:** Montserrat.

### Notas

- Nos SVG, o texto do logótipo está convertido em contornos e não depende de fontes instaladas.
- Os espaços marcados com [parênteses retos] (fotografias, nome de utilizador, métricas, cliente, data) são campos de exemplo a substituir.
- A versão editável de todas as pranchas está no canvas de design no claude.ai.

## Site

O site está na pasta [`site/`](site/) (HTML estático, sem dependências) e é publicado pelo Netlify, configurado em `netlify.toml`.

- `site/index.html`: página inicial
- `site/obrigado.html`: página mostrada depois de enviar o formulário "Pedir proposta" (Netlify Forms)
- `site/assets/`: logótipos, imagens e vídeo
- `site/robots.txt` e `site/sitemap.xml`: usam `https://www.barth.pt/`; trocar se o domínio for outro (também em `index.html`, nas tags `canonical`, `og:` e no JSON-LD)
