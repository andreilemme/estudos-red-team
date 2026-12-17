# Reconhecimento passivo: o que dá para saber de um domínio sem tocar nele

Estudo feito a partir da sala **Passive Reconnaissance** do TryHackMe, na trilha Jr Penetration Tester, concluída em dezembro de 2026.

Reconhecimento passivo é coletar informação sobre um alvo usando só fontes públicas, sem enviar nenhum pacote para ele. O alvo não vê log, não recebe alerta e não sabe que foi mapeado. É por isso que essa etapa vem antes de qualquer scan em um teste de invasão autorizado, e é também por isso que ela importa para quem defende.

## Escopo e limites

- Fontes públicas apenas: registros WHOIS/RDAP, DNS público, bancos de dados de terceiros.
- Nenhum contato direto com o alvo nesta etapa.
- Dado passivo envelhece: subdomínio em certificado antigo não prova serviço ativo, e banner indexado não prova vulnerabilidade.
- Em trabalho real, isso só é feito com autorização e escopo definidos.

## Ferramentas e o que cada uma entrega

### WHOIS / RDAP

Mostra quem registrou o domínio, datas de criação e expiração, registrar e name servers. Hoje muita informação pessoal fica escondida por privacidade de registro, mas a estrutura continua visível: quando o domínio nasceu, quem gerencia o DNS e quando ele expira.

Leitura prática: domínio recém-criado imitando marca conhecida é sinal clássico de phishing. Para defesa, monitorar registros parecidos com o seu domínio é uma medida barata e eficaz.

### DNS com dig

Consultas aos registros públicos do domínio:

- **A**: para onde o domínio aponta.
- **MX**: quem recebe o e-mail da empresa, o que revela o provedor usado.
- **TXT**: onde moram SPF, DKIM e DMARC, ou seja, dá para saber se a empresa protege o próprio domínio contra falsificação de e-mail.
- **NS**: quem gerencia o DNS.

Leitura prática: um TXT sem SPF ou sem DMARC é convite para spoofing. Isso é achado de verdade em avaliação de segurança, sem tocar em nada.

### DNSDumpster

Mapa de subdomínios e registros a partir de bases públicas, com gráfico de relações. Mostra a superfície que a empresa expõe sem perceber: subdomínio de teste, painel antigo, serviço esquecido.

### crt.sh e Certificate Transparency

Todo certificado TLS emitido fica registrado publicamente. Buscar no crt.sh revela subdomínios que receberam certificado, inclusive os que nunca foram divulgados. Comparar DNSDumpster e crt.sh mostra que nenhuma fonte sozinha enxerga tudo.

Leitura prática: certificado emitido para subdomínio sensível aparece em log público na hora. Quem defende pode monitorar os próprios domínios nesses logs e descobrir exposição nova antes do atacante usar.

### Shodan

Banco de dados de serviços expostos na internet, indexados por terceiros. Dá para ver portas, serviços e banners de um IP sem fazer scan próprio.

Leitura prática: o que o Shodan mostra, qualquer pessoa vê. Serviço administrativo exposto ali é problema de exposição, não de invasão.

## Leitura nas três lentes

**Red Team:** com esse mapa, um engajamento autorizado começa sabendo onde estão e-mail, DNS, subdomínios e serviços expostos, sem ter gerado um único alerta.

**Infraestrutura e Redes:** o mapa revela a arquitetura: provedor de e-mail, DNS gerenciado, CDN, serviços publicados. É o inventário que toda empresa deveria ter de si mesma.

**Blue Team / SOC:** não dá para detectar reconhecimento passivo no log, porque ele não toca o alvo. O que dá para fazer é reduzir o que vaza: monitorar Certificate Transparency, revisar exposição no Shodan, manter SPF, DKIM e DMARC corretos e aposentar subdomínio esquecido.

## MITRE ATT&CK

Reconhecimento passivo se relaciona principalmente com a tática **Reconnaissance**, em especial técnicas de coleta de informações sobre a vítima a partir de fontes abertas, como domínios, infraestrutura e presença online.

## O que eu aprendi

- A fase mais silenciosa do ataque é também uma das mais informativas.
- Nenhuma fonte pública sozinha conta a história inteira; cruzar WHOIS, DNS, certificados e Shodan é o que monta o mapa.
- Para defesa, a pergunta certa não é "como detecto isso", e sim "o que estamos expondo sem perceber".

## Próximos passos

- Repetir o método no meu próprio domínio e documentar a comparação entre fontes.
- Avançar na trilha Jr Penetration Tester para reconhecimento ativo, já em ambiente de laboratório.
