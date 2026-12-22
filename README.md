# Lab de Rede: Linux + Windows 11 no VirtualBox

Rede virtual entre duas máquinas no VirtualBox, com IP fixo e teste de comunicação via ping.

## Topologia

| Máquina | Sistema | IP |
| --- | --- | --- |
| VM 1 | Linux | 10.10.10.10 |
| VM 2 | Windows 11 | 10.10.10.20 |

## O que foi feito

- Criação e instalação das VMs Linux e Windows 11 no VirtualBox
- Configuração das duas na mesma rede virtual
- IP fixo nas duas máquinas, na mesma faixa 10.10.10.x
- Teste de ping nos dois sentidos

## Testes

Windows para Linux:

    ping 10.10.10.10

Linux para Windows:

    ping -c 4 10.10.10.20

## Problema encontrado

O ping do Linux para o Windows retornava **100% packet loss**, mesmo com a rede configurada certa.

Causa: o firewall do Windows bloqueia ping (ICMP) por padrão.

Solução, no Prompt de Comando como administrador:

    netsh advfirewall firewall add rule name=PingLab protocol=icmpv4:8,any dir=in action=allow

Depois disso: **4 received, 0% packet loss**.

## O que aprendi

- IP fixo e comunicação entre máquinas na mesma faixa
- Ping como ferramenta de teste de rede
- Firewall bloqueando ICMP e como liberar via terminal
- TTL identifica o sistema: 64 no Linux, 128 no Windows
