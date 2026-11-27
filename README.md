# Fôlego · Clínica Médica

Site conceito de uma clínica médica fictícia em Porto Alegre, feito como peça de portfólio.
Site no ar: https://vinisvinig.github.io/clinica-folego/

- **5 páginas**: Início, Sobre, Especialidades, Equipe e Contato (+ página 404).
- **Conceito "respira"**: um círculo coral que respira no ritmo de 6 respirações por minuto. Ele aparece em todas as páginas e se transforma quando você troca de página (View Transitions, no Chrome e Edge).
- **Agendamento pelo WhatsApp**: botões e formulário montam a mensagem pronta para a recepção. Sem login, agenda integrada ou pagamentos.
- **Fácil de atualizar**: textos, médicos, especialidades, telefone e horários ficam em `conteudo/*.json`. O layout não precisa ser tocado.
- **SEO básico**: título e descrição por página, Open Graph, schema.org `MedicalClinic` com endereço, horários e equipe, `sitemap.xml` e `robots.txt`.
- **Celular primeiro**: barra fixa de agendamento, menu em tela cheia, carrosséis com rolagem por toque.
- HTML, CSS e JavaScript puros, sem frameworks. Fontes Bricolage Grotesque e Figtree hospedadas junto do site.

Clínica, médicos, CRMs, RQEs e endereço são fictícios. Fotos: [Pexels](https://www.pexels.com).

## Como atualizar

```
conteudo/clinica.json         nome, endereço, telefone, WhatsApp, horários, diretora técnica
conteudo/especialidades.json  especialidades (nome, sala, descrição, "quando procurar")
conteudo/equipe.json          médicos (foto, CRM, RQE, formação, especialidade)
conteudo/paginas.json         textos e SEO de cada página
assets/img/                   fotos dos médicos (recorte em PNG/WebP com fundo transparente)
```

Neste repositório, o código-fonte está em `fonte/`. Depois de editar, rode `python3 fonte/src/build.py` e copie o conteúdo de `fonte/site/` para a raiz (precisa de Python 3 com `jinja2` e `Pillow`). A pasta `site/` sai pronta para publicar em qualquer hospedagem estática (GitHub Pages, Netlify, Hostinger etc.).

Para ligar o WhatsApp de verdade, preencha `"whatsapp"` em `conteudo/clinica.json` (só dígitos, ex.: `5551999999999`). Vazio, os botões mostram um aviso de demonstração.

## Publicidade médica (CFM)

O layout já prevê o que a Resolução CFM 2.336/2023 pede: nome do diretor técnico com CRM e RQE no rodapé, e cada médico com CRM e RQE junto da especialidade. Não há preços, promessas de resultado nem fotos de antes e depois.

## Lighthouse (celular, servidor local sem compressão)

Desempenho 92 a 99, acessibilidade 96 a 100, boas práticas 100, SEO 100. A frase da página inicial que acende palavra por palavra começa apagada de propósito, e é isso que tira os 4 pontos de acessibilidade.
