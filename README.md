<div align="center">
  <img src="app/static/icons/icon-512x512.png" alt="Logo do VigiaDF" width="130">

  # VigiaDF

  **Plataforma colaborativa para registro, acompanhamento e análise de problemas urbanos no Distrito Federal.**

  <p>
    <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white" alt="Python 3.12">
    <img src="https://img.shields.io/badge/Flask-2.3.2-000000?logo=flask&logoColor=white" alt="Flask 2.3.2">
    <img src="https://img.shields.io/badge/SQLite-Banco%20de%20dados-003B57?logo=sqlite&logoColor=white" alt="SQLite">
    <img src="https://img.shields.io/badge/IA-OpenAI-412991?logo=openai&logoColor=white" alt="OpenAI">
    <img src="https://img.shields.io/badge/Status-MVP%20em%20desenvolvimento-F5A623" alt="Status do projeto">
  </p>
</div>

---

## Sobre o projeto

O **VigiaDF** é uma aplicação web criada para aproximar cidadãos e órgãos responsáveis pela infraestrutura urbana. Por meio da plataforma, uma pessoa pode registrar uma ocorrência, informar a localização do problema, adicionar uma descrição e enviar uma fotografia.

Cada registro recebe um protocolo próprio e pode ser acompanhado pelo usuário. A aplicação também oferece uma área administrativa com indicadores, filtros, mapas e gerenciamento do andamento das ocorrências.

O projeto foi desenvolvido como um MVP para hackathon, com foco em segurança, cidadania, georreferenciamento e uso responsável de inteligência artificial.

## Problema

Problemas como buracos, falhas na iluminação pública, lixo acumulado e vazamentos nem sempre chegam rapidamente ao órgão responsável. Além disso, o cidadão frequentemente não possui uma forma simples e centralizada de registrar a situação e acompanhar sua resolução.

## Solução proposta

O VigiaDF centraliza esse processo em uma plataforma que permite:

- registrar ocorrências urbanas com descrição, categoria, localização e fotografia;
- gerar automaticamente um código de protocolo;
- visualizar ocorrências em um mapa interativo;
- acompanhar o status dos registros enviados;
- direcionar a ocorrência ao órgão relacionado à categoria;
- validar fotografias com inteligência artificial, quando o recurso estiver habilitado;
- fornecer um dashboard administrativo para análise e gerenciamento dos dados.

## Funcionalidades

### Área do cidadão

- Cadastro e autenticação de usuários;
- Login separado por tipo de perfil;
- Registro de novas ocorrências;
- Seleção da localização por mapa ou geolocalização do dispositivo;
- Upload ou captura de fotografia;
- Seleção da categoria do problema;
- Geração automática de protocolo no formato `CDF-AAMM-0001`;
- Dashboard com estatísticas pessoais;
- Mapa das ocorrências registradas;
- Histórico e acompanhamento de status.

### Área do analista

- Dashboard analítico;
- Visualização de ocorrências recentes;
- Filtros por período, categoria, status e órgão;
- Gráficos de tendência e distribuição;
- Mapa com a localização dos registros;
- Consulta dos detalhes de cada ocorrência;
- Atualização do status das solicitações;
- Apoio à revisão de resultados produzidos pela IA.

### Inteligência artificial

Quando habilitada, a aplicação utiliza um modelo com visão computacional para analisar a imagem enviada e verificar se ela corresponde à categoria selecionada. O resultado pode incluir:

- validade da imagem;
- nível de confiança;
- elementos identificados;
- breve análise do problema;
- indicação de necessidade de revisão humana.

A validação por IA é **opcional**. O sistema pode ser executado normalmente sem uma chave de API.

## Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Python | Linguagem principal do projeto |
| Flask | Backend e rotas da aplicação |
| Flask-SQLAlchemy | Integração com o banco de dados |
| SQLite | Persistência local dos dados |
| Jinja2 | Renderização das páginas HTML |
| HTML, CSS e JavaScript | Interface da aplicação |
| Leaflet | Mapas e georreferenciamento |
| OpenStreetMap | Camada de mapas |
| Chart.js | Gráficos do dashboard administrativo |
| OpenAI API | Validação opcional das fotografias |
| Docker Compose | Execução alternativa em contêiner |

## Estrutura do projeto

```text
hackathon_seguranca/
├── app/
│   ├── config/              # Configurações complementares
│   ├── integrations/        # Histórico de integração com órgãos
│   ├── models/              # Modelos do banco de dados
│   ├── routes/              # Rotas públicas, autenticação e administração
│   ├── static/              # CSS, JavaScript, ícones, imagens e uploads
│   ├── templates/           # Páginas HTML renderizadas pelo Flask
│   ├── utils/               # Logs, localização e análise de imagens
│   ├── __init__.py          # Inicialização da aplicação
│   └── commands.py          # Criação do usuário administrador
├── notebooks/               # Dados e experimentos de mapas
├── config.py                # Configuração principal e banco SQLite
├── docker-compose.yml       # Configuração para execução com Docker
├── requirements.txt         # Dependências Python
└── run.py                   # Arquivo de inicialização
```

## Pré-requisitos

Antes de começar, tenha instalado:

- **Python 3.12**;
- `pip`;
- Git, caso deseje clonar o repositório;
- navegador atualizado.

> Para utilizar Python 3.12, mantenha `pandas==2.2.3` no arquivo `requirements.txt`. A versão `pandas==2.0.3` pode falhar durante a instalação nessa versão do Python.

## Instalação no Windows

### 1. Clone o repositório

Substitua os dados abaixo pelo seu usuário e pelo nome real do repositório:

```bash
git clone https://github.com/analeliis/VigiaDF
cd VigiaDF
```

Também é possível baixar o projeto como ZIP e abrir o terminal diretamente na pasta que contém `run.py` e `requirements.txt`.

### 2. Crie o ambiente virtual

No Prompt de Comando — CMD:

```cmd
py -3.12 -m venv .venv
```

### 3. Ative o ambiente virtual

```cmd
.venv\Scripts\activate
```

Quando estiver ativo, o terminal mostrará `(.venv)` no início da linha.

### 4. Instale as dependências

```cmd
python -m pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
```

### 5. Configure a execução sem IA

A forma mais simples de testar localmente é iniciar com a validação por IA desativada:

```cmd
set ENABLE_AI_VALIDATION=false
```

### 6. Inicie a aplicação

```cmd
python run.py
```

No mesmo computador em que o sistema está sendo executado, acesse:

```text
http://localhost:5000/
```

ou:

```text
http://127.0.0.1:5000/
```

Como o arquivo `run.py` inicia o Flask com `host="0.0.0.0"`, o sistema também pode ser acessado por outros dispositivos conectados à mesma rede Wi-Fi. Nesse caso, utilize o endereço IPv4 do computador:

```text
http://SEU-ENDERECO-IPV4:5000/
```

Exemplo:

```text
http://192.168.0.69:5000/
```

Para descobrir o IPv4 atual no Windows, execute:

```cmd
ipconfig
```

> O endereço `192.168.x.x` é atribuído pela rede local e pode mudar. Por isso, ele não deve ser tratado como um endereço fixo do projeto.

## Instalação no PowerShell

A ativação do ambiente virtual é diferente no PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
$env:ENABLE_AI_VALIDATION="false"
python run.py
```

Caso a execução de scripts esteja bloqueada:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

## Variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto para centralizar as configurações:

```env
SECRET_KEY=adicione-uma-chave-segura
ENABLE_AI_VALIDATION=false
OPENAPI_API_KEY=
ADMIN_USER=admin
ADMIN_PASS=admin
```

### Executando com a validação por IA

Para ativar a análise de imagens:

```env
ENABLE_AI_VALIDATION=true
OPENAPI_API_KEY=sua-chave-da-api
```

> O nome utilizado atualmente pelo código é `OPENAPI_API_KEY`. Não publique sua chave no GitHub e não remova o arquivo `.env` do `.gitignore`.

## Acesso administrativo

Na primeira abertura da página de login, o sistema cria automaticamente um usuário analista padrão caso ele ainda não exista.

```text
Usuário: admin
Senha: admin
```

Depois de abrir a aplicação, a área administrativa fica disponível na rota:

```text
/admin/
```

Exemplos de acesso:

```text
http://localhost:5000/admin/
http://SEU-ENDERECO-IPV4:5000/admin/
```

> As credenciais acima são somente para desenvolvimento. Antes de publicar ou demonstrar o sistema, defina `ADMIN_USER` e `ADMIN_PASS` com valores seguros e crie um banco de dados novo.

## Principais rotas

| Rota | Descrição |
|---|---|
| `/` | Página inicial |
| `/signup` | Cadastro de usuário |
| `/login` | Autenticação |
| `/dashboard` | Dashboard do cidadão |
| `/report_issue` | Registro de nova ocorrência |
| `/view_issues` | Consulta de ocorrências |
| `/admin/` | Dashboard administrativo |
| `/admin/issues` | Gerenciamento das ocorrências |

## Executando com Docker

Com Docker e Docker Compose instalados:

```bash
docker compose up
```

No mesmo computador, a aplicação ficará disponível em:

```text
http://localhost:5000/
```

Para acessar por outro dispositivo da mesma rede, utilize o IPv4 do computador:

```text
http://SEU-ENDERECO-IPV4:5000/
```

Para encerrar:

```bash
docker compose down
```

## Fluxo básico da aplicação

```mermaid
flowchart LR
    A[Cidadão cria uma conta] --> B[Registra uma ocorrência]
    B --> C[Informa categoria e localização]
    C --> D[Envia descrição e fotografia]
    D --> E{IA habilitada?}
    E -- Sim --> F[Imagem é analisada]
    E -- Não --> G[Registro segue sem análise automática]
    F --> H[Ocorrência é salva]
    G --> H
    H --> I[Analista acompanha pelo dashboard]
    I --> J[Status é atualizado]
    J --> K[Cidadão acompanha a solicitação]
```

## Banco de dados

O projeto utiliza SQLite. O banco é criado automaticamente na primeira execução dentro da pasta:

```text
instance/site.db
```

As tabelas principais representam:

- usuários;
- ocorrências;
- feedback de revisão das análises de IA.

O banco local não deve ser enviado para o GitHub. A pasta `instance/` já deve permanecer no `.gitignore`.

## Categorias de ocorrência

A versão atual trabalha principalmente com categorias relacionadas a:

- buracos e danos em vias;
- iluminação pública;
- lixo e entulho;
- vazamentos de água ou esgoto;
- outros problemas de infraestrutura urbana previstos pela interface administrativa.


## Segurança e boas práticas

Antes de publicar o repositório, verifique se não estão sendo enviados:

- arquivo `.env`;
- chaves de API;
- banco SQLite local;
- logs da aplicação;
- imagens enviadas pelos usuários;
- ambientes virtuais como `.venv`;
- credenciais reais.

Também é recomendado substituir as credenciais administrativas padrão e desativar o modo de depuração em ambientes de produção.

## Melhorias futuras

- Autenticação baseada em sessão com proteção mais robusta das rotas;
- Recuperação de senha completa;
- Controle de permissões por perfil;
- Integração real com órgãos públicos;
- Notificações sobre mudanças de status;
- Validação e limitação dos formatos de arquivos enviados;
- Testes automatizados;
- API REST documentada;
- Deploy em ambiente de produção;
- Melhorias de acessibilidade e responsividade;
- Histórico completo das alterações de cada ocorrência;
- Aprimoramento dos prompts e da revisão humana da IA.

## Como contribuir

1. Faça um fork do projeto;
2. Crie uma branch para sua melhoria:

```bash
git checkout -b feature/minha-melhoria
```

3. Faça o commit:

```bash
git commit -m "feat: adiciona minha melhoria"
```

4. Envie a branch:

```bash
git push origin feature/minha-melhoria
```

5. Abra um Pull Request.

---

<div align="center">
  Desenvolvido com tecnologia, colaboração e compromisso com a melhoria das cidades.
</div>
