# INSTALAR.md: instruções para o Claude

Este arquivo é para o Claude ler durante a instalação. O aluno não precisa abrir.

Regras gerais:
- Peça permissão antes de instalar qualquer coisa e explique cada passo em português simples.
- Avise antes de qualquer passo que peça senha do computador ou clique numa janela. Nunca digite senhas.
- Mac: use Homebrew. Windows: use winget, e no PowerShell use `npm.cmd` e `npx.cmd` no lugar de `npm` e `npx`.
- Nas pastas abaixo, `~` é a pasta do usuário (no Windows, `%USERPROFILE%`).
- Se uma skill com o mesmo nome já existir em `~/.claude/skills`, pergunte antes de substituir.
- Nada deste pacote precisa de conta no GitHub: todos os repositórios são públicos.
- **Nunca peça nem digite chaves de API, tokens ou senhas das contas de anúncio.** As skills trabalham com relatórios exportados, prints ou números que o aluno cola na conversa.

## 1. Programas

| Programa | Mac | Windows |
|---|---|---|
| Node.js LTS (22 ou mais novo) | `brew install node` | `winget install --id OpenJS.NodeJS.LTS -e` |
| Python 3.12 | `brew install python@3.12` | `winget install --id Python.Python.3.12 -e` |
| Git | `brew install git` | `winget install --id Git.Git -e` |

No Windows, feche e abra o PowerShell depois de instalar, para os programas aparecerem.

**Se no Mac o Python do Homebrew der erro ao criar ambiente** (`ensurepip` falha, ou erro com `libexpat`): instale o uv (`brew install uv`) e crie os ambientes com `uv venv --python 3.12 <pasta>` e `uv pip install --python <pasta>/bin/python <pacotes>`.

## 2. Pacote de marketing (Corey Haines)

53 skills de marketing e vendas: copy, oferta, preço, página de vendas, lançamento, e-mails, anúncios, SEO e mais.

1. `npx skills add coreyhaines31/marketingskills -g -a claude-code --skill '*' -y`
2. Esse pacote traz uma skill chamada `ads` que tem o mesmo nome da skill principal do Claude Ads (passo 3). Remova a dele antes de seguir: `npx skills remove ads -g -y`. Confira que `~/.claude/skills/ads` não existe mais.

## 3. Claude Ads (AgriciDaniel)

Auditoria, planejamento, criação e acompanhamento de campanhas em 12 plataformas (Google, Meta, YouTube, TikTok, LinkedIn, Microsoft, Apple, Amazon, Reddit, Pinterest, Snapchat e X). Instala cerca de 34 skills (`ads` e `ads-*`) e os agentes `audit-*`.

1. Clone numa pasta temporária: `git clone https://github.com/AgriciDaniel/claude-ads.git`
2. Dentro da pasta:
   - Mac: `bash install.sh --source=local`
   - Windows (PowerShell): `.\install.ps1 -Source local`
3. O instalador cria um ambiente de Python próprio e exige Python 3.11 ou 3.12. Se ele falhar por causa do Python, rode de novo só com as skills: `bash install.sh --source=local --no-deps` (Windows: `.\install.ps1 -Source local -NoDeps`) e avise o aluno de que as funções extras (captura de páginas e PDF do Claude Ads) ficaram de fora.
4. Apague a pasta temporária no fim.

## 4. Marketing Skills (Ryze)

49 skills de análise para gestor de tráfego: auditoria de Google, Meta, LinkedIn e Reddit Ads, gasto desperdiçado, fadiga de criativo, previsão de ROAS, termos de busca, UTMs, relatórios.

1. `npx skills add irinabuht12-oss/marketing-skills -g -a claude-code --skill '*' -y`
2. **Não** adicione o conector (MCP) do Ryze, mesmo que alguma skill sugira. Ele é um serviço pago de outra empresa e pede acesso às contas de anúncio. Explique ao aluno que ele é opcional e que as skills funcionam com relatórios exportados.
3. Este repositório não tem licença declarada pelo autor: por isso ele é instalado direto da fonte e não vem copiado neste pacote.

## 5. Skills deste repositório: AI Ads Strategist

16 skills de estratégia e criação (`ai-ads` e `ai-ads-*`) e 5 agentes. São do projeto ai-ads-claude, de Zubair Trabzada (MIT), com os nomes trocados de `ads` para `ai-ads`, para não brigar com o Claude Ads.

1. Baixe este repositório numa pasta temporária: `git clone https://github.com/academiadeiasoficial-lab/trafego-pago-e-vendas.git`
2. Copie todas as pastas de `skills/` para `~/.claude/skills/`.
3. Copie os arquivos de `agents/` para `~/.claude/agents/` (crie a pasta se não existir).
4. Crie o ambiente do relatório em PDF:
   - Mac: `python3.12 -m venv ~/.ads-env` e `~/.ads-env/bin/python -m pip install reportlab`
   - Windows: `py -3.12 -m venv "$env:USERPROFILE\.ads-env"` e `& "$env:USERPROFILE\.ads-env\Scripts\python.exe" -m pip install reportlab`
5. Teste: rode o gerador em modo de demonstração numa pasta temporária (`~/.ads-env/bin/python ~/.claude/skills/ai-ads/scripts/generate_ads_pdf.py --demo`; no Windows, o mesmo com o Python de `.ads-env\Scripts\python.exe`). Tem que aparecer um PDF de exemplo. Apague-o depois.
6. Apague a pasta temporária.

## 6. Pasta de trabalho

Crie na Área de Trabalho a pasta `Meus anúncios`. É nela que o aluno abre o Claude para trabalhar com campanhas e onde ele coloca os relatórios exportados das plataformas.

## 7. Conferência final

Diga ao aluno:
- o que foi instalado e o que já estava instalado;
- se algum passo deu erro, e o que fazer;
- como começar: abrir o Claude na pasta `Meus anúncios` e pedir, por exemplo, "monta uma estratégia de anúncios para o meu produto" ou "analisa essa campanha" (anexando o relatório exportado);
- que ele nunca precisa colar senhas nem chaves das contas de anúncio na conversa.

## Atualizar

Quando o aluno pedir para atualizar:
- Pacote de marketing e Marketing Skills: `npx skills update -g` (depois, confira de novo que a skill `ads` do pacote de marketing não voltou; se voltou, remova e reinstale o Claude Ads).
- Claude Ads: clone de novo e rode o instalador como no passo 3.
- AI Ads Strategist: baixe a versão nova deste repositório, mostre o que mudou e substitua só depois que o aluno confirmar.
