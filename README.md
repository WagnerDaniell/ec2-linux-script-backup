# 🖥️ Laboratório AWS: EC2 + Bash Script de Backup Automatizado

Este repositório documenta um **laboratório prático** realizado em uma instância **Amazon EC2 (Linux)**.  
Objetivo: criar um **script Bash** para **automatizar o backup** da pasta `CompanyA`, gerando um arquivo compactado (`.tar.gz`) com data/hora no nome.

---

## 📌 Resumo do que foi feito
- 🚀 Instância **EC2** criada e acessada via SSH.  
- 📝 Criação do script `backup.sh` com variáveis de **data/hora** e caminho de destino.  
- 🔑 Ajuste de permissões para torná-lo executável.  
- 🎯 Execução do script, gerando o arquivo de backup em `/home/ec2-user/backups`.  
- 🔍 Verificação da criação do arquivo compactado.

---

## 🧩 Passo a passo (com imagens)

### 1️⃣ Conexão com a instância EC2
- Conectar via SSH como `ec2-user` usando a chave `.pem`.  
- Confirmar diretório home:  
  - `pwd` → `/home/ec2-user`

---

### 2️⃣ Criar e editar o script de backup
- Criar arquivo vazio: `touch backup.sh`  
- Tornar executável: `sudo chmod 755 backup.sh`  
- Editar com `vi`: `vi backup.sh`  
- No `vi` (modo insert), escrevi o script linha a linha:
  - `#!/bin/bash`
  - `DAY="$(date +%Y_%m_%d_%T_%H_%M)"`
  - `BACKUP="/home/$USER/backups/$DAY-backup-CompanyA.tar.gz"`
  - `mkdir -p /home/$USER/backups`
  - `tar -csvpzf $BACKUP /home/$USER/CompanyA`
  - `echo "Backup concluído: $BACKUP"`
- Salvar e sair: `Esc` → `:wq`

![Script aberto no vi em modo insert](images/vi_insert.jpeg)

---

### 3️⃣ Executar e validar o backup
- Executar: `./backup.sh`  
- Saída típica mostrada pelo `tar` (listagem dos arquivos adicionados):  
  - `tar: Removing leading '/' from member names`
  - `/home/ec2-user/CompanyA/...`
- Verificar o arquivo criado na pasta `backups`:  
  - `ls backups/`
  - Exemplo: `2022_05_18_05:55:28_05_55-backup-CompanyA.tar.gz`

![Saída do ls backups mostrando o arquivo criado](images/ls_backups.jpeg)

---

## 🛠️ Comandos principais
- `pwd`  
- `touch backup.sh`  
- `sudo chmod 755 backup.sh`  
- `vi backup.sh`  
- `./backup.sh`  
- `ls -lh /home/ec2-user/backups`

---

## ✅ Observações finais
- Uso de `date` no nome do arquivo garante backups com timestamp único.  
- `mkdir -p` previne erro caso a pasta `backups` não exista.  
- `tar -csvpzf` cria o `.tar.gz`, preserva permissões e mostra os arquivos sendo incluídos.  
- Esse script pode ser agendado com `cron` para backups regulares e copiado para S3 ou outro destino para redundância.
