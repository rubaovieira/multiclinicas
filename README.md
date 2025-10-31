# Sistema de Gestão de Clínicas

Sistema de gestão para múltiplas clínicas, desenvolvido em Laravel 11.

## Funcionalidades

### Módulo Master
- **Gestão de Clínicas**
  - CRUD completo de clínicas
  - Ativação/desativação de clínicas
  - Soft delete com restauração
  - Busca por nome

- **Gestão de Administradores**
  - CRUD completo de administradores
  - Atribuição de clínicas aos administradores
  - Ativação/desativação de administradores
  - Soft delete
  - Busca por nome, email ou CPF

### Módulo de Clínicas
- **Pacientes**
  - Cadastro e gestão de pacientes
  - Histórico de atendimentos
  - Ativação/desativação de pacientes

- **Atendimentos**
  - Agendamento de consultas
  - Registro de procedimentos
  - Histórico de atendimentos

- **Procedimentos**
  - Cadastro de procedimentos
  - Associação com convênios
  - Valores e códigos

- **Convênios**
  - Gestão de planos de saúde
  - Configuração de coberturas
  - Valores e descontos

- **Estoque**
  - Controle de estoque
  - Entradas e saídas
  - Gestão de produtos

## Estrutura do Projeto

```
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Master/
│   │   │   │   ├── ClinicaController.php
│   │   │   │   └── AdminUserController.php
│   │   │   └── ...
│   │   └── Middleware/
│   │       └── MasterMiddleware.php
│   └── Models/
│       ├── User.php
│       └── Clinica.php
├── resources/
│   └── views/
│       ├── layouts/
│       │   ├── app.blade.php
│       │   └── menu.blade.php
│       └── master/
│           ├── clinicas.blade.php
│           └── admin-users.blade.php
└── routes/
    ├── web.php
    └── master.php
```

## Requisitos

- PHP 8.2+
- MySQL 5.7+
- Composer
- Node.js e NPM

## Instalação

1. Clone o repositório
2. Instale as dependências:
   ```bash
   composer install
   npm install
   ```
3. Configure o arquivo `.env`
4. Execute as migrações:
   ```bash
   php artisan migrate
   ```
5. Inicie o servidor:
   ```bash
   php artisan serve
   ```

## Deploy em Produção

### Deploy no Railway

Este projeto está configurado para deploy no Railway. Siga os passos:

#### 1. Preparação

```bash
# Clone o repositório
git clone <seu-repositorio>
cd multiclinicas

# Certifique-se que o .env.example existe
ls -la .env.example
```

#### 2. Configurar Banco de Dados no Railway

1. Acesse [Railway](https://railway.app/)
2. Crie um novo projeto
3. Adicione um serviço MySQL/PostgreSQL
4. Anote as credenciais geradas

#### 3. Configurar Variáveis de Ambiente no Railway

No painel do Railway, adicione as seguintes variáveis de ambiente:

```bash
# Aplicação
APP_NAME="MultiClínicas"
APP_ENV=production
APP_KEY=base64:XXXXXXXXXXXX  # Gerar com: php artisan key:generate --show
APP_DEBUG=false
APP_URL=https://seu-app.railway.app

# Banco de Dados (copie do serviço MySQL do Railway)
DB_CONNECTION=mysql
DB_HOST=containers-us-west-xxx.railway.app
DB_PORT=3306
DB_DATABASE=railway
DB_USERNAME=root
DB_PASSWORD=XXXXXXXXXXXXXXXX

# Cache e Sessão
CACHE_STORE=database
SESSION_DRIVER=database
QUEUE_CONNECTION=database

# Logs
LOG_CHANNEL=stderr
LOG_LEVEL=error

# Email (Configure seu provedor SMTP)
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=seu_username
MAIL_PASSWORD=sua_senha
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS="noreply@multiclinicas.com"
MAIL_FROM_NAME="${APP_NAME}"

# Logo personalizado (opcional)
LOGO_URL=https://seu-dominio.com/logo.jpeg
```

#### 4. Deploy

```bash
# Conecte o repositório ao Railway
railway link

# Faça push para deploy
git push railway main
```

Ou conecte diretamente via GitHub no painel do Railway.

#### 5. Verificações Pós-Deploy

Após o deploy, verifique:

```bash
# 1. Health Check
curl https://seu-app.railway.app/health

# Resposta esperada:
# {
#   "status": "healthy",
#   "database": "connected",
#   "timestamp": "2024-01-01T00:00:00+00:00",
#   "app": "MultiClínicas"
# }

# 2. Página inicial (requer login)
curl https://seu-app.railway.app/
```

### Deploy em Outros Serviços

#### Requisitos Mínimos

- **PHP**: 8.2 ou superior
- **Node.js**: 20.x LTS
- **Banco de Dados**: MySQL 5.7+ ou PostgreSQL 13+
- **Memória**: Mínimo 512MB, recomendado 1GB+
- **Disco**: Mínimo 1GB

#### Dockerfile

O projeto inclui um `Dockerfile` otimizado que:
- ✅ Instala PHP 8.2 com extensões necessárias
- ✅ Instala Node.js 20.x para build de assets
- ✅ Executa `composer install --no-dev`
- ✅ Executa `npm install && npm run build`
- ✅ Roda migrations automaticamente
- ✅ Configura permissões corretas
- ✅ Usa porta configurável via `$PORT`

#### Variáveis de Ambiente Obrigatórias

As seguintes variáveis são **obrigatórias** para o funcionamento:

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `APP_KEY` | Chave de criptografia | `base64:xxxxx` |
| `APP_URL` | URL da aplicação | `https://app.com` |
| `DB_CONNECTION` | Driver do banco | `mysql` |
| `DB_HOST` | Host do banco | `localhost` |
| `DB_DATABASE` | Nome do banco | `multiclinicas` |
| `DB_USERNAME` | Usuário do banco | `root` |
| `DB_PASSWORD` | Senha do banco | `senha123` |

### Health Check

O sistema possui um endpoint de health check em `/health` que:
- ✅ Verifica conexão com banco de dados
- ✅ Retorna status HTTP 200 se saudável
- ✅ Retorna status HTTP 503 se com problemas
- ✅ Útil para monitoramento e load balancers

### Primeiro Acesso

Após o deploy, você precisará criar o primeiro usuário Master:

```bash
# SSH no container ou execute via Railway CLI
php artisan tinker

# Criar usuário master
$user = new App\Models\User();
$user->name = 'Administrador';
$user->email = 'admin@multiclinicas.com';
$user->password = bcrypt('senha_segura_aqui');
$user->tipo = 'master';
$user->active = true;
$user->save();
```

### Solução de Problemas

#### Erro 500 após deploy
```bash
# Verifique os logs
railway logs

# Problemas comuns:
# 1. APP_KEY não configurada
# 2. Banco de dados inacessível
# 3. Migrations não executadas
```

#### Banco de dados não conecta
```bash
# Teste a conexão manualmente
php artisan tinker
DB::connection()->getPdo();
```

#### Assets não carregam
```bash
# Limpe caches
php artisan config:clear
php artisan view:clear
php artisan cache:clear
```

## Perfis de Usuário

- **Master**: Acesso total ao sistema, pode gerenciar clínicas e administradores
- **Admin**: Acesso à clínica específica, pode gerenciar equipe e configurações
- **Médico**: Acesso a pacientes e atendimentos
- **Equipe Multidisciplinar**: Acesso a pacientes e procedimentos

## Segurança

- Autenticação com Laravel Sanctum
- Middleware de proteção por perfil
- Soft delete para registros importantes
- Validação de dados em todas as operações

## Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
