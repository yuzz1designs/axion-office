# AXION — novo design do website

Protótipo do novo site da AXION (scroll reveal, feixe de luz em WebGL, minimalista).
Está aqui apenas para a equipa ver e comentar — não faz parte da app AXION OFFICE.

## Páginas

- `index.html` — página inicial: hero, serviços (anel 3D), secção branca, método, portfólio, números e orçamento com pop-up
- `servicos.html` — página de serviços com SEO (6 áreas, perguntas frequentes, dados estruturados)

## Como ver

Os ficheiros são estáticos e não precisam de instalação.

```bash
cd website-redesign
npx serve .        # ou: python3 -m http.server 8080
```

Depois abrir `http://localhost:3000` (ou `:8080`).

> Abrir o `index.html` com duplo clique também funciona, mas alguns browsers bloqueiam os vídeos fora de um servidor local.

## Notas

- O envio do pedido de proposta é simulado; no site final liga-se ao envio por email já existente.
- Números, nomes de clientes nos cartões e textos de exemplo são ilustrativos e devem ser validados.
- Pensado para desktop; a versão mobile ainda está por afinar.
