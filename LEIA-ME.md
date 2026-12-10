# De Pana Idiomas: site completo (guia para publicar)

## O que tem nesta pasta

| Arquivo / pasta | Para que serve |
|---|---|
| `index.html` | Portada, pacotes e teste de nível |
| `professor/index.html` | Professor virtual (chat, leitura, vídeos, falar e livros) |
| `api/chat.js` | Função do servidor que chama a IA com a sua chave |
| `livros/` | Os três livros em PDF (STARTER, RUNNER UP, WINNER) |
| `privacidade.html` | Modelo de política de privacidade (precisa completar) |
| `.env.example` | Lista das variáveis que você vai configurar na Vercel |

## Passo a passo

### 1. Criar as contas (todas têm opção gratuita ou de entrada)
- **GitHub** (github.com): guarda o projeto.
- **Vercel** (vercel.com): publica o site e a função do servidor. Entre com a conta do GitHub.
- **Anthropic Console** (console.anthropic.com): gera a chave da IA. Exige adicionar crédito para usar a API.

### 2. Gerar a chave da IA e proteger seu gasto
1. Na Anthropic Console, crie uma **API key** e copie.
2. Em *Settings > Limits*, defina um **limite mensal de gasto** (comece baixo, por exemplo, um valor que você aceita perder).
3. Nunca coloque a chave em nenhum arquivo do projeto nem a envie por WhatsApp ou e-mail.

### 3. Subir o projeto para o GitHub
1. Crie um repositório novo (pode ser privado).
2. Envie todos os arquivos desta pasta, mantendo a estrutura (arrastar e soltar funciona em "Add file > Upload files").
3. Não envie nenhum arquivo `.env`.

### 4. Publicar na Vercel
1. Em vercel.com, clique em **Add New > Project** e escolha o repositório.
2. Antes de publicar, abra **Environment Variables** e crie:
   - `ANTHROPIC_API_KEY`: a chave do passo 2.
   - `ACCESS_CODES`: os códigos dos alunos, separados por vírgula. Exemplo: `ALUNO-001,ALUNO-002,ALUNO-003`
   - (opcional) `CLAUDE_MODEL`: por padrão usa `claude-haiku-5-5`, o mais econômico. Para respostas mais ricas, teste `claude-sonnet-5-5`.
   - (opcional) `DAILY_LIMIT`: mensagens por dia por código (padrão: 150).
   - (opcional) `ALLOWED_ORIGIN`: o endereço do seu site, por exemplo `https://www.seudominio.com.br`.
3. Clique em **Deploy**. Em um ou dois minutos você recebe um endereço como `seu-projeto.vercel.app`.

### 5. Testar antes de abrir para os alunos
- Abra `seu-projeto.vercel.app` e faça o teste de nível até o fim.
- Abra `/professor/`, digite um código de `ACCESS_CODES`, escolha um nível e converse.
- Teste as quatro abas e a aba do livro: o PDF deve abrir na página da unidade.
- Teste um código errado: a página deve recusar.
- Teste no celular e no computador. O microfone funciona melhor no Chrome.

### 6. Domínio próprio
1. Registre o domínio em registro.br (por exemplo, `.com.br`).
2. Na Vercel: *Settings > Domains* > adicione o domínio e siga as instruções de DNS.
3. Depois, atualize `ALLOWED_ORIGIN` com o endereço final e publique de novo.

## Códigos de acesso
- Crie um código por aluno ou por turma e entregue junto com o pacote de aulas.
- Para tirar o acesso de alguém: remova o código de `ACCESS_CODES` na Vercel e clique em *Redeploy*.

## Custos e limites
- **A IA é cobrada por uso**, direto na sua conta da Anthropic. Confira os preços atuais na documentação da Anthropic antes de definir o valor dos pacotes.
- O **limite mensal de gasto** na Anthropic Console é a sua proteção principal.
- O `DAILY_LIMIT` do projeto é aproximado: o contador reinicia quando o servidor reinicia. Para um controle exato por aluno, seria preciso um banco de dados (por exemplo, Upstash ou Supabase), numa etapa futura.

## Antes de abrir ao público
1. Complete o `privacidade.html` (data, e-mail de contato, nome da hospedagem) e peça revisão a um profissional jurídico (LGPD).
2. Para alunos menores de 18 anos, peça autorização dos responsáveis.
3. Combine com os alunos que não devem escrever dados pessoais no professor virtual.

## Como mudar coisas depois
- **Preços, textos, perguntas do teste:** edite `index.html`.
- **Instruções do professor virtual:** edite as funções `instr()` e `talkSys()` em `professor/index.html`. As regras de segurança ficam em `api/chat.js`.
- **Novos livros ou edições:** troque os PDFs em `livros/` mantendo os nomes (`starter.pdf`, `runner-up.pdf`, `winner.pdf`). Se as páginas das unidades mudarem, atualize a lista `BOOKS` em `professor/index.html`.
- Cada mudança enviada ao GitHub é publicada de novo automaticamente pela Vercel.

## O que ainda não está incluído
- Contas individuais de alunos e painel para você acompanhar o progresso de cada um.
- Pagamento automático (Pix, Mercado Pago, Hotmart).
- Estatísticas de visitas.
