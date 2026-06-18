# CanelSystem Homelab

Servidor doméstico montado para estudar infraestrutura, Linux, Docker, redes e self-hosting na prática.

---

##  Objetivo

Criar um ambiente real para aprender administração de servidores, containers, acesso remoto, monitoramento e hospedagem de serviços — sem depender só de cursos teóricos.

---

##  Hardware

| Componente | Especificação |
|---|---|
| CPU | Intel Xeon E5-2682 v4 (16 cores / 32 threads) |
| RAM | 16 GB DDR4 |
| Armazenamento | SSD SATA 240 GB |
| Rede | Switch Gigabit 5 portas |
| IP local | Reservado via DHCP (192.168.1.69) |
| OS | Ubuntu Server 24.04 LTS |

---

##  Stack

- **Containers:** Docker + Portainer
- **Acesso remoto:** SSH
- **Tunelamento externo:** playit.gg
- **OS:** Ubuntu Server 24.04 LTS

---

##  Serviços em execução

- Bot Discord (Node.js) — container isolado
- Servidor Minecraft Java/Bedrock — container isolado

---

## O que aprendi montando isso

- Instalação e configuração do Ubuntu Server
- Acesso remoto seguro via SSH
- Criação e gerenciamento de containers com Docker
- Gerenciamento visual de containers via Portainer
- Configuração de IP local fixo via reserva DHCP
- Tunelamento de serviços sem IP público com playit.gg
- Troubleshooting de rede e exposição de portas UDP/TCP
- Tentativa de integração com Cloudflare Tunnel (porta 80 inviabilizou para o caso de uso)

---

##  Próximos passos

- [ ] Monitoramento com Grafana + Prometheus
- [ ] Pi-hole para DNS local
- [ ] Backups automatizados
- [ ] Documentar configurações de rede
