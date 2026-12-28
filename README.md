# Monitoramento de Infraestrutura com Zabbix 7.0 e Docker

Laboratório prático de monitoramento de infraestrutura criado com **Docker Compose**, utilizando **Zabbix 7.0**, **PostgreSQL 16** e **Zabbix Agent 2**.

O objetivo deste projeto é simular um ambiente real de observabilidade: subir a stack de monitoramento, conectar hosts, acompanhar métricas em tempo real e validar alertas através de triggers personalizadas.

## Arquitetura do Ambiente

O `docker-compose.yml` provisiona 4 serviços conectados em uma rede bridge isolada (`zabbix-net`):

- **PostgreSQL 16 (`zabbix-postgres`):** armazenamento de dados, histórico e configurações.
- **Zabbix Server (`zabbix-server`):** processamento de métricas e avaliação de triggers (porta `10051`).
- **Zabbix Web (`zabbix-web`):** interface web via Nginx (porta `8080`).
- **Zabbix Agent 2 (`zabbix-agent`):** coleta de métricas do sistema (porta `10050`).


## Como executar localmente

Clone o repositório e acesse a pasta do projeto:
   git clone [https://github.com/kodercod/zabbix-docker-lab.git](https://github.com/kodercod/zabbix-docker-lab.git)
   cd zabbix-docker-lab

## Comandos Docker para subir os containers:
    docker compose up -d

## Verificar os serviços ativos:
   docker compose ps  

## Acesse a interface web em http://localhost:8080 com as credenciais padrão:
Usuário: Admin
Senha: zabbix


1. Host configurado e Agent ativo (ZBX verde)
<img width="1537" height="162" alt="image" src="https://github.com/user-attachments/assets/57b35b53-9d4a-4509-ac89-097d61487cb4" />

2. Coleta de métricas e gráficos
<img width="1601" height="679" alt="image" src="https://github.com/user-attachments/assets/f0475898-d9d8-47de-88b8-cd637df0c3d8" />
<img width="1578" height="585" alt="image" src="https://github.com/user-attachments/assets/9e1911b4-5338-4ad1-bed8-a348de2a6d49" />
<img width="1591" height="711" alt="image" src="https://github.com/user-attachments/assets/345d274e-c2e8-4728-ada7-29767457c027" />

3. Trigger personalizada e alerta em Problems
<img width="1569" height="177" alt="image" src="https://github.com/user-attachments/assets/82d1db8b-e6e5-4be5-b046-0305cb991a7c" />

Desenvolvido por Luís Henrique
