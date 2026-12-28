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
2. Coleta de métricas e gráficos
3. Trigger personalizada e alerta em Problems

Desenvolvido por Luís Henrique