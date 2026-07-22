# Elementa Login

Uma tela de login experimental inspirada no equilíbrio entre os elementos **fogo** e **água**. O projeto combina efeitos visuais em WebGL com animações de interface para criar uma experiência interativa e atmosférica.

> [!IMPORTANT]
> Este projeto está em fase inicial de desenvolvimento e adaptação. Foi criado apenas para fins educativos, experimentação e curiosidade sobre recursos visuais na web. A tela não possui autenticação real, integração com banco de dados ou backend e não deve ser utilizada em produção no estado atual.

## Demonstração

A interface apresenta um card de login sobre um cenário animado, permitindo alternar entre três estados visuais:

- **Fire:** destaca os tons quentes, as chamas e as brasas;
- **Balance:** equilibra os dois elementos no cenário;
- **Water:** destaca os tons frios, o movimento da água e as bolhas.

O fundo reage ao movimento do cursor ou ao toque. O formulário também inclui validação demonstrativa de e-mail e senha, exibição da senha e feedback animado ao envio.

## Tecnologias

- **HTML5 e CSS3** — estrutura, responsividade e efeito de vidro do card;
- **JavaScript** — interações e validação local do formulário;
- **Three.js r128** — renderização WebGL, shaders e sistemas de partículas;
- **Anime.js 3.2.2** — animações de entrada, transições e feedback visual;
- **Google Fonts** — famílias Cinzel, Outfit e JetBrains Mono.

## Como executar

Clone ou baixe este repositório e abra o arquivo `ElementaLogin.html` em um navegador moderno:

```bash
git clone <URL-DO-REPOSITORIO>
cd ElementaLogin
```

Você pode abrir o HTML diretamente ou iniciar um servidor local. Com Python, por exemplo:

```bash
python -m http.server 8000
```

Depois, acesse `http://localhost:8000/ElementaLogin.html`.

> É necessário estar conectado à internet para carregar o Three.js, o Anime.js e as fontes, pois essas dependências são importadas por CDN.

## Recursos atuais

- Cenário de fogo e água renderizado em tempo real;
- Shaders personalizados e partículas de brasas e bolhas;
- Alternância animada entre fogo, equilíbrio e água;
- Interação do cenário com mouse e toque;
- Layout responsivo;
- Suporte à preferência de redução de movimento do sistema;
- Validação básica do formulário somente no navegador.

## Limitações e próximos passos

Como estudo em evolução, o projeto ainda pode receber melhorias de acessibilidade, desempenho, compatibilidade entre navegadores e organização do código. Uma autenticação funcional exigiria a implementação segura de um backend, armazenamento apropriado e tratamento completo dos dados do usuário.

## Objetivo

O objetivo deste protótipo é explorar a integração entre **Three.js** e **Anime.js** em uma interface cotidiana, investigando como shaders, partículas e microinterações podem enriquecer a experiência visual de uma tela de login.
