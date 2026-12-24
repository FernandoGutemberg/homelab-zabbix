# 🖥️ Homelab Zabbix

Laboratório de monitoramento que estou montando do zero para estudar infraestrutura: um servidor **Zabbix 8.0** em uma VM **Ubuntu Server 26.04 LTS** monitorando a própria VM e um notebook **Windows 11**.

Aqui documento cada etapa, os problemas que apareceram e como resolvi.

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?logo=ubuntu&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-8.0-D40000?logo=zabbix&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-banco_de_dados-4479A1?logo=mysql&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-11-0078D4?logo=windows&logoColor=white)

## 🗺️ Topologia

```
            Rede local 192.168.15.0/24
                       │
   ┌───────────────────┴───────────────────┐
   │                                       │
srv-zbx01 (VM Ubuntu)                  FERNANDO (Windows 11)
192.168.15.200                         192.168.15.97
Zabbix Server + Frontend + MySQL       Zabbix Agent 2
Zabbix Agent 2                         porta 10050
```

| Host | Sistema | IP | Função |
|---|---|---|---|
| `srv-zbx01` | Ubuntu Server 26.04.1 LTS | 192.168.15.200 | Zabbix Server, Frontend (Apache), MySQL e Agent 2 |
| `FERNANDO` | Windows 11 | 192.168.15.97 | Host monitorado com Zabbix Agent 2 |

Frontend: `http://192.168.15.200/zabbix`

## 📚 Etapas

| # | Etapa | O que fiz |
|---|---|---|
| 01 | [Instalação do Ubuntu Server](01-ubuntu-server.md) | Criei a VM, instalei o Ubuntu Server e configurei hostname e rede |
| 02 | [Zabbix Server e Agent 2](02-zabbix-server-e-agente.md) | Instalei o Zabbix, habilitei os serviços no boot e ativei o Agent 2 |
| 03 | [Host Windows e conexão com o MySQL](03-host-windows-e-conexao-mysql.md) | Adicionei o Windows e descobri que o servidor não conseguia acessar o banco |

## 🔧 Principais problemas resolvidos

| Sintoma | Causa | Correção |
|---|---|---|
| `Unit zabbix-agent.service does not exist` | A instalação usa o **Agent 2**, que tem outro nome de serviço | `systemctl enable --now zabbix-agent2` |
| Serviço `disabled` | Não subia sozinho depois do reboot | `systemctl enable zabbix-server apache2` |
| "O servidor Zabbix não está em execução" e ZBX cinza, mesmo com o serviço `active (running)` | `DBPassword` vazio no `zabbix_server.conf`, então o servidor não acessava o MySQL | Preenchi o `DBPassword` e reiniciei o serviço |
| Windows sem comunicação | Firewall do Windows bloqueando a porta 10050 | Criei uma regra de entrada para a porta 10050 |

## 🎓 O que aprendi até aqui

- **`active (running)` não significa que está funcionando.** O `systemctl status` mostrava o servidor ativo, mas com só 1 task e 3,5 MB de memória. O log mostrou a causa real.
- **Log primeiro, chute depois.** `/var/log/zabbix/zabbix_server.log` mostrou o erro `Access denied ... (using password: NO)` na hora.
- **Teste por partes.** `zabbix_get -s 192.168.15.97 -k agent.ping` respondendo `1` provou que a rede e o agente estavam ok, e o problema estava no servidor.
- **O nome importa:** o serviço é `zabbix-agent2`, e o `Hostname` do agente tem que ser igual ao host cadastrado no frontend.
- **Sempre use `enable --now`** para o serviço iniciar agora e também depois do reboot.

## 🧰 Comandos que mais usei

```bash
sudo systemctl status zabbix-server                  # estado do serviço
sudo systemctl enable --now zabbix-agent2            # habilita no boot e inicia
sudo tail -f /var/log/zabbix/zabbix_server.log       # log em tempo real
zabbix_get -s 192.168.15.97 -k agent.ping            # testa o agente remoto (1 = ok)
```

Portas: **10050** (servidor consulta o agente) e **10051** (agente envia para o servidor).

## 🚀 Próximos passos

- [ ] Alertas no **Telegram**
- [ ] Trocar a senha padrão do usuário Admin
- [ ] Criar um dashboard próprio com os hosts monitorados
- [ ] Liberar no `ufw` somente as portas necessárias



<img width="1237" height="732" alt="image" src="https://github.com/user-attachments/assets/5ad6e081-ddab-400a-a564-0e0e386d2feb" />
