# 01 - Instalação e preparação do Ubuntu Server

## Ambiente
| Item | Valor |
|---|---|
| Virtualização | VirtualBox |
| Sistema | Ubuntu Server 26.04 LTS |
| Hostname | srv-zbx01 |
| Recursos | 4 GB RAM, 2 vCPU, 25 GB disco |
| Rede | Placa em modo Bridge, IP fixo 192.168.15.200/24 |

## 1. Instalação
- Instalação manual (sem unattended install)
- Tipo: Ubuntu Server (padrão)
- Disco inteiro com LVM
- OpenSSH Server habilitado

## 2. Expansão do disco (LVM)
O instalador usa apenas metade do disco por padrão.
```bash
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
df -h /
```

## 3. IP fixo com Netplan
Arquivo `/etc/netplan/50-cloud-init.yaml`:
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.1.200/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [192.168.1.1, 8.8.8.8]
```
```bash
sudo chmod 600 /etc/netplan/50-cloud-init.yaml
sudo netplan apply
```

## 4. Ajustes finais
```bash
sudo apt update && sudo apt upgrade -y
sudo timedatectl set-timezone America/Sao_Paulo
```

## Problemas encontrados e soluções
| Problema | Causa | Solução |
|---|---|---|
| VM com IP 10.0.2.15, inacessível pelo Windows | Rede em modo NAT | Alterado para Placa em modo Bridge |
| Disco com apenas 11 GB de 25 GB | Padrão do LVM no instalador | `lvextend` + `resize2fs` |
| SSH caiu após `netplan apply` | Troca de IP encerra a sessão | Reconectar no IP novo / usar `netplan try` |
| Sem rede após IP fixo | IP e gateway de outra faixa de rede | Ajustado para a faixa 192.168.15.0/24 |
| Ping no google.com falhando | DNS resolvia para IPv6 sem rota | Teste com `ping -4` (rede OK) |
| Aviso "permissions too open" | Arquivo netplan legível por todos | `chmod 600` |

## Aprendizados
- Diferença entre NAT e Bridge no VirtualBox
- Gerenciamento de volumes com LVM
- Configuração de rede com Netplan (IP, gateway, DNS)
- Diagnóstico em camadas: IP > gateway > DNS
