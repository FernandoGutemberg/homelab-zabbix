Hoje avancei no meu laboratório de Zabbix: coloquei um Windows 11 para ser monitorado por um servidor Ubuntu.

Os hosts apareciam ativados, mas sem nenhum dado. Testei por partes:

✅ O agente no Windows respondia

✅ A rede e o firewall estavam ok

✅ O MySQL estava rodando

❌ O Zabbix Server não conseguia entrar no banco

O log mostrou a causa: "Access denied (using password: NO)". Faltava configurar a senha do banco no arquivo do servidor. Corrigi, reiniciei o serviço e a coleta voltou.

Maior lição: serviço "active (running)" nem sempre está funcionando. O log conta o resto da história.

Próximo passo: configurar mais hosts e depois alertas no Telegram. 
<img width="1237" height="732" alt="image" src="https://github.com/user-attachments/assets/3af61be3-09e0-4e07-8c2d-f7d0c1ad757a" />
