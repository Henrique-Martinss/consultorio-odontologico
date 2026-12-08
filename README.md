# Odonto Sorriso — Clínica Odontológica

Landing page estática de um consultório odontológico fictício, criada como projeto de estudo e prática de front-end.

> Os dados do site (nome da clínica, telefones, endereço, preços e estatísticas como "+15.000 pacientes") são fictícios e ilustrativos. Não há nenhuma clínica real por trás desta página.

## O que a página tem

- **Hero** em tela cheia com imagem de fundo, chamada para avaliação gratuita e estatísticas
- **Sobre** a clínica, com 3 diferenciais (tecnologia digital, equipe especializada, ambiente acolhedor)
- **Galeria** com 3 fotos da estrutura do consultório
- **Tratamentos** — 8 cards: Limpeza e Prevenção, Clareamento Dental, Implantes Dentários, Ortodontia, Lentes de Contato Dental, Tratamento de Canal, Odontopediatria e Próteses Dentárias
- **Benefícios** — 6 itens
- **Resultados** — 3 cards de resultados de tratamentos
- **Depoimentos** — 4 depoimentos de pacientes
- **FAQ** — 7 perguntas e respostas em acordeão
- **Contato** — endereço, telefone e botão de WhatsApp (o número usado é um placeholder)

## Tecnologias

- HTML5 semântico
- CSS3 puro (sem frameworks), com 3 breakpoints responsivos (`@media`)
- JavaScript puro (sem bibliotecas), com:
  - menu mobile (hambúrguer)
  - rolagem suave para as âncoras, descontando a altura do header fixo
  - acordeão do FAQ
  - efeito de sombra no header ao rolar a página
  - animações de entrada dos cards com `IntersectionObserver`
- Imagens externas do Unsplash (não há arquivos de imagem no repositório)

Não há back-end, build nem dependências: o site é 100% estático. Também não há formulário de contato — o contato é feito pelos links de WhatsApp e telefone exibidos na página.

## Estrutura

```
consultorio-odontologico/
├── index.html   # toda a estrutura da página
├── style.css    # toda a estilização
└── script.js    # interações (menu, FAQ, animações)
```

## Como rodar localmente

Basta abrir o arquivo `index.html` no navegador.

Ou, se preferir um servidor local simples:

```bash
python3 -m http.server 8000
```

E acessar `http://localhost:8000`.

## Demonstração

Acesse a versão publicada no GitHub Pages:

https://henrique-martinss.github.io/consultorio-odontologico/
