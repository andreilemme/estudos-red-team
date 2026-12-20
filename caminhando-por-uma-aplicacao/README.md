# Caminhando por uma aplicação: o que o navegador entrega

Estudo feito a partir da sala **Walking an Application** do TryHackMe, na trilha Jr Penetration Tester, concluída em 19 de dezembro de 2026. A aplicação de laboratório é a Acme IT Support, um site fictício de suporte de TI.

Depois do reconhecimento passivo e ativo, esta sala muda o olhar: em vez de atacar a rede, você anda pela aplicação como um usuário comum, mas inspecionando tudo que o navegador recebe. A lição central é simples e desconfortável: muita coisa que parece protegida só está escondida na tela, e quem controla o navegador controla a inspeção.

![Página inicial da Acme IT Support](imagens/01-pagina-inicial-acme.png)

## Escopo e limites

- Só em laboratório ou aplicação com autorização documentada. Inspecionar o próprio navegador é técnica legítima de teste; usar o que se encontra fora do escopo autorizado não é.
- Sem flags, respostas ou gabarito neste documento. As capturas têm os valores sensíveis do laboratório cobertos.
- O foco é método: onde olhar, o que cada achado significa e como a defesa evita.

## O que eu encontrei andando pela aplicação

### Comentário no código-fonte

A primeira descoberta veio lendo o código-fonte da página. Comentário HTML é nota que o desenvolvedor deixa para a equipe, mas o navegador entrega o arquivo inteiro para qualquer visitante. Se a nota contém caminho interno, credencial de teste ou qualquer segredo, ela vira informação gratuita para o atacante.

Regra prática: comentário em produção é publicação. O que não pode ser lido por estranho não pode estar no HTML.

### Conteúdo premium escondido só no cliente

Um artigo marcado como exclusivo para clientes premium era entregue completo pelo servidor e apenas coberto por uma camada visual no navegador, uma div de bloqueio posicionada sobre o texto.

![Bloqueio visual de conteúdo premium inspecionado no DevTools](imagens/02-bloqueio-premium-cliente.png)

Remover a camada no DevTools revela o artigo inteiro. Isso não é controle de acesso, é cortina. Controle de verdade acontece no servidor, que nem deveria enviar o conteúdo para quem não tem permissão.

Leitura de SOC: esse acesso nem aparece como invasão em log, porque a página foi entregue normalmente. A falha é de desenho da aplicação, não de perímetro.

### Elemento que some em milissegundos e código ofuscado

Em outra página, um elemento aparecia e desaparecia quase instantaneamente. O JavaScript responsável estava ofuscado, com nomes embaralhados, e removia o elemento num temporizador curtíssimo.

![Depurador pausado na linha que remove o elemento](imagens/03-depurador-flash.png)

Com um breakpoint no depurador, a execução congela exatamente antes da remoção e o conteúdo fica visível. Ofuscação dificulta a leitura, mas não protege nada que roda no navegador do visitante: quem controla a execução controla o resultado.

### Resposta de API com campo que a tela não mostra

Ao enviar o formulário de contato, a interface mostrava apenas a confirmação de envio. Na aba Rede do DevTools, a resposta da requisição AJAX trazia um campo extra que a tela ignorava.

![Resposta AJAX inspecionada na aba Rede, valor sensível coberto](imagens/04-resposta-ajax.png)

A resposta da API é parte da superfície de ataque. Campo que o front-end não exibe continua visível para quem inspeciona o tráfego. Segredo não pode viajar em resposta só porque a interface finge que ele não existe.

## Leitura nas três lentes

**Red Team:** antes de ferramenta pesada, andar pela aplicação com DevTools aberto já entrega mapa, vazamento e falha de lógica. É reconhecimento manual barato e silencioso.

**Infraestrutura e Desenvolvimento:** controle de acesso é decisão do servidor. Esconder no CSS, ofuscar JavaScript ou confiar que ninguém abre a aba Rede são três formas da mesma ilusão.

**Blue Team / SOC:** essas falhas quase não geram alerta, porque o tráfego parece navegação normal. A defesa mora em revisão de código, teste de aplicação e monitoramento de comportamento, não só em firewall e EDR.

## MITRE ATT&CK e OWASP

A exploração manual de aplicação web se relaciona com a tática **Reconnaissance** e com técnicas de coleta a partir de fontes acessíveis. No OWASP Top 10, os achados conversam com **Broken Access Control**, pelo conteúdo premium entregue sem autorização real, e com exposição de dados sensíveis em comentários e respostas de API.

## O que eu aprendi

- O navegador é território do visitante. Tudo que chega nele pode ser lido, pausado, alterado e removido.
- Esconder não é proteger. Se o servidor entregou, o acesso já aconteceu.
- DevTools é ferramenta de segurança: Elements, Sources com depurador e Network contam a história que a interface tenta resumir.
- Para defesa, o conserto é no servidor: autorização antes de entregar, resposta de API mínima e nenhum segredo em comentário ou campo oculto.

## Próximos passos

- Avançar na trilha Jr Penetration Tester para enumeração e exploração de serviços web.
- Reproduzir a leitura defensiva no meu lab: registrar requisições de uma aplicação de teste e pensar quais acessos gerariam alerta útil.
