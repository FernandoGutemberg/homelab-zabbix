# 02 - Zabbix Server e Agent 2: diagnóstico e correção

Nesta etapa instalei o Zabbix 8.0 na VM `srv-zbx01` (Ubuntu Server 26.04.1 LTS, IP `192.168.15.200`) e resolvi o primeiro problema que apareceu no painel.

## Ambiente

| Item | Valor |
|---|---|
| SO | Ubuntu Server 26.04.1 LTS |
| Hostname / IP | `srv-zbx01` / `192.168.15.200` |
| Zabbix | 8.0.0 (Server + Frontend + Agent 2) |
| Frontend | `http://192.168.15.200/zabbix` (login padrão `Admin` / `zabbix`) |

[PRINT 1: login no Ubuntu Server]

## Problema

O frontend abriu, mas o painel mostrava **"O servidor Zabbix está em execução: Não"**, o host aparecia como desconhecido e os gráficos estavam sem dados.

[PRINT 2: painel com "Não"]

## O que eu fiz

**1. Reiniciei o servidor e o Apache, e conferi o status:**

```bash
sudo systemctl restart zabbix-server apache2
sudo systemctl status zabbix-server
```

O serviço estava `active (running)`, mas `disabled`, ou seja, não subia sozinho no boot.

**2. Habilitei os serviços no boot:**

```bash
sudo systemctl enable zabbix-server apache2
```

Ao tentar habilitar o agente, recebi `Unit zabbix-agent.service does not exist`. Descobri que a instalação usa o **Zabbix Agent 2**, que tem outro nome de serviço.

[PRINT 3: status do zabbix-server e erro do agente]

**3. Ativei o agente correto:**

```bash
sudo apt install zabbix-agent2
sudo systemctl enable --now zabbix-agent2
sudo systemctl status zabbix-agent2
```

O agente ficou `active (running)` e `enabled`, com `Hostname: Zabbix server`, igual ao host cadastrado no frontend.

[PRINT 4: status do zabbix-agent2]

## Resultado

O host **Zabbix server** ficou verde (ZBX disponível) e passou a coletar dados de CPU, memória e rede.

[PRINT 5: painel depois da correção]

## Referência rápida

| Comando | Para que serve |
|---|---|
| `systemctl status` | Mostra se o serviço está rodando e se sobe no boot |
| `systemctl start` / `restart` | Inicia / reinicia agora |
| `systemctl enable` | Faz subir no boot |
| `systemctl enable --now` | Habilita no boot e já inicia |
| `tail -f /var/log/zabbix/*.log` | Acompanha os logs em tempo real |

- Configuração: `/etc/zabbix/` (`zabbix_server.conf`, `zabbix_agent2.conf`)
- Logs: `/var/log/zabbix/`
- Portas: **10050** (servidor consulta o agente) e **10051** (agente envia para o servidor)

## Lições aprendidas

- Frontend no ar não significa servidor no ar. São componentes separados.
- `active (running)` não basta: o serviço também precisa estar `enabled`.
- "does not exist" geralmente é nome de serviço errado (`zabbix-agent` x `zabbix-agent2`).
- O `Hostname` do agente precisa ser igual ao nome do host no frontend.

## Próximos passos

- [ ] Trocar a senha do usuário Admin
- [ ] Monitorar um host Windows
- [ ] Criar alertas
