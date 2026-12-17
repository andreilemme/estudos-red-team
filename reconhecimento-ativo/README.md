# Reconhecimento ativo: quando você encosta no alvo

Estudo feito a partir da sala **Active Reconnaissance** do TryHackMe, na trilha Jr Penetration Tester, concluída em dezembro de 2026. Continuação direta do [reconhecimento passivo](../reconhecimento-passivo/README.md).

Se no passivo ninguém percebe você, no ativo é o contrário: cada pacote enviado pode virar log, alerta e bloqueio. É a etapa em que o atacante confirma o que o mapa passivo sugeriu, e é também onde a defesa tem chance de enxergar.

## Escopo e limites

- Só em laboratório ou com autorização documentada e escopo definido. Scan em rede de terceiro sem permissão é problema jurídico, não estudo.
- Ferramenta gera ruído: velocidade e tipo de scan mudam o quanto você aparece nos logs.
- Resultado de scan é foto do momento, não verdade permanente.

## Ferramentas e o que cada uma entrega

### Ping e descoberta de hosts

O primeiro contato: o host responde? ICMP echo request e reply dizem se a máquina está viva e dão uma ideia de distância pelo TTL. Firewall bem configurado pode simplesmente não responder, e host silencioso não significa host inexistente.

### Traceroute

Mostra o caminho dos pacotes até o alvo, salto a salto. Revela topologia de rede, pontos de filtragem e onde o tráfego começa a ser bloqueado.

### Telnet e Netcat

Conexão direta em uma porta para ler o banner do serviço. Banner entrega nome e versão do software, e versão antiga conhecida é o começo de muita exploração.

### Nmap

A ferramenta central da enumeração ativa:

- **Scan de portas**: quais portas TCP e UDP estão abertas, fechadas ou filtradas.
- **Detecção de serviço e versão** (`-sV`): o que roda em cada porta aberta.
- **Detecção de sistema operacional** (`-O`): impressão digital da pilha TCP/IP.
- **Scripts NSE**: checagens automatizadas, de enumeração a vulnerabilidades conhecidas.

Leitura prática: porta aberta não é vulnerabilidade. É superfície. O trabalho é cruzar serviço, versão e exposição para decidir o que merece atenção.

## Leitura nas três lentes

**Red Team:** o scan confirma o mapa e aponta a porta de entrada mais promissora, mas cada pacote é uma chance de ser detectado. Ritmo e discrição fazem parte da técnica.

**Infraestrutura e Redes:** inventário de portas e serviços é higiene básica. Se você não sabe o que está aberto na sua rede, o atacante descobre antes.

**Blue Team / SOC:** scan aparece em log de firewall, IDS e SIEM. Varredura de muitas portas em pouco tempo, vinda de uma origem só, é padrão clássico de reconhecimento e merece alerta. No meu lab Wazuh, esse é o tipo de comportamento que regra de detecção pega.

## MITRE ATT&CK

Reconhecimento ativo se relaciona com a tática **Reconnaissance**, em especial a varredura ativa de infraestrutura da vítima, e com **Discovery** quando já dentro da rede, na descoberta de serviços e sistemas.

## O que eu aprendi

- Passivo monta o mapa, ativo confirma o terreno, e cobra o preço de aparecer.
- Banner e versão valem ouro: metade do caminho da exploração começa ali.
- Para defesa, scan detectado cedo é tempo ganho. Quem monitora log de borda vê o ataque nascer.

## Próximos passos

- Reproduzir um scan controlado no meu lab e documentar como o Wazuh enxerga isso do outro lado.
- Avançar na trilha Jr Penetration Tester para enumeração de serviços específicos.
