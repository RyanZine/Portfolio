<p align="center">
  <img src="img/marca.png" alt="Ryan Zinedine — Desenvolvedor Front-end" width="820">
</p>

<p align="center">
  <a href="https://portfolio-ryanzine.vercel.app/"><strong>portfolio-ryanzine.vercel.app</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/ryan-zinedine-rodrigues-de-sousa-pereira-8b63b3314">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:zinedinepereira07@gmail.com">E-mail</a>
</p>

---

## Sobre

Meu portfólio pessoal: quem eu sou, o que já construí e como me encontrar.
Uma página só, em HTML, CSS e JavaScript — sem framework, sem build, sem
dependência para instalar. Publicada na Vercel. O conteúdo e a direção de design
são meus; o código foi escrito com apoio de IA (veja "Autoria e uso de IA").

## O que tem dentro

| Seção | Conteúdo |
| --- | --- |
| **Sobre** | Quem eu sou e a stack, num grid de cartões |
| **Experiência** | Assistente de TI na Mindloop (jul–out/2026) e Jovem Aprendiz no RH do Grupo SNS |
| **Projetos** | Classifier em destaque; Browncke, Pequenos Programadores, Brasa Viva e Coffe Peace em "projetos de estudo"; bloco "Quem escreveu o quê" |
| **Trajeto** | Formação, cursos e marcos, do mais recente ao começo |
| **Contato** | E-mail e redes |

## Autoria e uso de IA

Este portfólio diz onde usei IA, e o repositório também:

- **Escrevi eu:** parte da estrutura do Pequenos Programadores e a organização do
  repositório, o front-end do Brasa Viva e a landing page inicial do Coffe Peace.
- **Com apoio de IA:** o Classifier, a evolução do Coffe Peace (cardápio, carrinho,
  balcão, painel), duas páginas da SmartRanch na Mindloop e o código desta página.
- **Estudando agora:** lógica e estruturas de dados, JavaScript a fundo sem IA
  escrevendo por mim, SQL e modelagem. A meta é conseguir reescrever sozinho o que
  hoje foi feito com apoio de IA.

## Decisões técnicas

As decisões abaixo foram tomadas e implementadas com apoio de IA; estou estudando
cada uma para conseguir explicá-la.

**Logo autoral em SVG.** Monograma RZ sólido com um corte diagonal atravessando
as duas letras, em degradê azul → violeta. O corte é a assinatura da marca: ele
se dissolve no tamanho de favicon e reaparece quando ela cresce. Favicon, ícone
de iOS e capa social saem todos do mesmo desenho.

**Tudo num sprite SVG.** Ícones de interface, marca e logotipos das tecnologias
([Simple Icons](https://simpleicons.org/), CC0) ficam num único `<svg>` com
`<symbol>`/`<use>` no topo do documento. Nenhuma requisição extra, nitidez em
qualquer tela e cor controlada pelo CSS.

**Cor como informação.** Cada tecnologia aparece na cor da própria marca; o que
não tem marca fica em cinza. As cores oficiais escuras demais para fundo preto
foram clareadas até passarem no contraste — todas acima de 4,5:1.

**150 KB de imagem, não 10 MB.** Os previews dos projetos são WebP capturados
dos sites publicados, entre 24 e 48 KB cada. A versão anterior usava GIFs que
somavam 10,5 MB.

**Animação de entrada só com o JS vivo.** A classe `.js` entra pelo script antes
de o CSS poder esconder qualquer coisa — se o arquivo não carregar, a página
aparece inteira em vez de ficar invisível.

**Vidro sem quebrar o menu.** `backdrop-filter` transforma o elemento em
containing block de qualquer filho `position: fixed`. Por isso a pílula do topo
é opaca no celular: com o blur ligado, o menu abria dentro dela.

**Movimento é opcional.** `prefers-reduced-motion` desliga transições, o brilho
que segue o cursor e a animação de entrada. O brilho também só existe onde há
mouse de verdade (`hover: hover`).

## Estrutura

```
index.html          página inteira, com o sprite de ícones
style.css           tokens, layout e responsividade
script.js           menu mobile, pílula do topo e entrada das seções
img/                logo, favicon, foto e capa social
img/projetos/       previews em WebP
```

## Rodando localmente

```bash
git clone https://github.com/RyanZine/Portfolio.git
cd Portfolio
```

Abrir o `index.html` no navegador já basta — não há build.

## Licença

Código sob [MIT](LICENSE). A logo, a foto e os textos são meus.
