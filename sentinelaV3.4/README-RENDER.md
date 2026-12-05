# Sentinela — publicação no Render

## O que foi ajustado
- Removidas URLs fixas `http://localhost:3000` do navegador; as telas agora usam rotas relativas e funcionam no mesmo domínio do Render.
- Corrigido o nome da página `admin.html` e os links que apontavam para `admim.html`.
- Adicionado endpoint de saúde `GET /health`.
- A API agora usa `DATA_DIR` para armazenar o JSON fora da pasta do código e grava o arquivo de forma atômica.
- Removida a configuração específica da Vercel e criado `render.yaml`.
- Removidas dependências não usadas (MySQL e CORS); este projeto atualmente usa arquivo JSON, não MySQL.

## Publicar
1. Envie o conteúdo desta pasta para um repositório GitHub.
2. No Render, escolha **New > Blueprint** e conecte o repositório; o Render lerá `render.yaml`.
3. Confirme a criação do serviço e do disco persistente.
4. Após o deploy, abra `https://SEU-SERVICO.onrender.com/health`. A resposta esperada é `{"status":"ok","service":"sentinela"}`.
5. Abra a página inicial `/`.

O serviço usa disco persistente em `/var/data`. O plano configurado no Blueprint é Starter porque o armazenamento persistente não está disponível no plano gratuito do Render. Não remova o disco: sem ele, o banco JSON pode ser perdido em novo deploy/reinicialização.

## Importante — antes de usar com pacientes reais
Esta versão ainda é um protótipo e **não está pronta para tratar dados reais de saúde**. O login compara senhas em texto puro; as rotas de usuários, pacientes, triagens, consultas e estoque não exigem autenticação; a área administrativa também não tem controle de acesso real. O atalho Ctrl+Alt+A não é segurança. Há ainda gravação em JSON, que não é adequada para acessos simultâneos ou operação hospitalar.

Antes de uso real, é necessário implementar autenticação e autorização por perfil em todas as rotas, hash de senhas, sessões/tokens seguros, trilha de auditoria, banco de dados gerenciado (ex.: PostgreSQL), backups, política de retenção e adequação à LGPD. Não cadastre nomes, CPF, diagnósticos, alergias ou outros dados pessoais/sensíveis de pacientes nesta versão publicada.
