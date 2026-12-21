# TLC Software — Homepage

Site institucional estático em português, com identidade visual inspirada nas homepages dos anos 1990. HTML e CSS em um único arquivo, sem dependências, fontes externas, JavaScript, anúncios ou rastreadores.

## Visualizar

Abra `index.html` no navegador, ou execute `python -m http.server 8000` na pasta do projeto e visite http://localhost:8000.

## Conteúdo

Catálogo de TLC-CIV, Coelho Happidoh e Ship War; conexões com OurPlace, pesquisa em IoT e Virtude; princípios da iniciativa e projetos futuros. Os links apontam para os repositórios, sem prometer executáveis ou versões não verificadas.

## Capturas dos jogos

Os três blocos `.screen` são espaços explicitamente identificados para capturas reais. Ao receber as imagens, salve-as em `images/` e substitua cada bloco por uma imagem com texto alternativo descritivo. Use largura de 100%, altura automática e carregamento `lazy`. Não use arte conceitual como se fosse captura de gameplay.

## Publicação

O site pode ser servido por qualquer hospedagem estática. Para GitHub Pages: em Settings → Pages, selecione Deploy from a branch, branch `main`, pasta `/ (root)`. A configuração de hospedagem não é feita por este código.

## Manutenção

Atualize as descrições com base na documentação atual dos projetos. Evite números de versão no catálogo para reduzir desatualização. O layout se adapta ao celular e inclui navegação por teclado e preferência por movimento reduzido.

## Licença

O código desta homepage é distribuído sob a licença MIT, em `LICENSE`. Essa licença não se aplica automaticamente aos jogos, ao universo Virtude ou a materiais de outros repositórios; consulte os avisos de cada projeto.
