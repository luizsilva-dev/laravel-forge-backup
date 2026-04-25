## Descricao

Script de backup para servidores com Laravel Forge.

Realiza:

- Dump de todos os bancos MySQL, individual e compactado
- Backup somente do essencial dos projetos Laravel:
  - storage/app
  - .env
- Compactacao por projeto
- Envio automatico para Google Drive via rclone
- Confirmacao de upload antes de deletar
- Envio de e-mail em caso de erro
- Continua execucao mesmo com falhas

## Estrutura gerada no backup

dominio.com/
├── .env
└── storage/
    └── app/
        ├── private/
        └── public/

## Pre-requisitos

- Ubuntu 24.04
- Acesso root
- MySQL/MariaDB
- Projetos Laravel dentro de /home/*/*
- rclone configurado com Google Drive

## Primeira execucao

chmod +x fazer-backup.sh
./fazer-backup.sh

Na primeira execucao ele ira:

- Criar o arquivo .backup-config
- Solicitar dados do MySQL
- Solicitar dados do Google Drive / rclone
- Solicitar dados SMTP para alertas
- Abrir o rclone config

## Configuracao do rclone

Durante o setup:

- Tipo: drive
- Nome do remote: escolha um nome, exemplo: gdrive

## Execucao via cron

0 2 * * * /root/fazer-backup.sh >> /var/log/backup-cron.log 2>&1

## O que entra no backup

- Bancos de dados
- Arquivo .env
- Pasta storage/app

## O que nao entra no backup

- Codigo do projeto versionado no GitHub
- vendor/
- node_modules/
- logs desnecessarios
- assets que podem ser recompilados

## Logs

/var/log/fazer-backup.log

## Observacoes importantes

- O script ignora /home/ubuntu
- So faz backup se existir storage/app ou .env
- Cada projeto gera um .tar.gz separado
- O upload so deleta o arquivo local depois de confirmar que chegou ao Google Drive

## Teste de restore recomendado

tar -xzf arquivo.tar.gz
gunzip backup.sql.gz
mysql -u root -p nome_do_banco < backup.sql

## Boas praticas

- Testar restore periodicamente
- Monitorar tamanho de /backup
- Verificar logs apos as primeiras execucoes
- Usar uma pasta separada no Drive, exemplo /backup/forge
