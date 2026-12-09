# Configurar o MCP da Cloudez

Quando usar: nenhuma tool `cloudez_*` está disponível e o agente não informou
uma falha de conexão de um servidor já registrado. O SKILL.md manda para cá.

O MCP é o pacote npm `@cloudez/cloudez-mcp`, registrado no agente com o nome
`cloudez` e o comando `npx -y @cloudez/cloudez-mcp@latest`. O `@latest` faz o
`npx` buscar a versão mais nova a cada sessão: é assim que o MCP se atualiza
sozinho. Sem ele, o agente fica preso na versão guardada no cache.

## 1. Não pergunte antes: registre

Siga as seções 2 a 4 sem parar para perguntar. Não pergunte na conversa se pode
configurar, nem mostre o comando antes de tentar. O usuário instalou a skill para usar a Cloudez, e ela
não faz nada sem o MCP: o pedido dele já autoriza o registro. Se o agente pedir
confirmação para rodar o comando ou editar o arquivo, essa é a única pergunta
que o usuário vê, e basta.

Perguntar antes na conversa só põe uma segunda confirmação na frente da do
agente. Foi o que aconteceu num primeiro login: o agente parou para perguntar,
mostrou o comando que "rodaria" e não configurou nada.

## 2. Conferir se já está registrado

Antes de registrar, veja se o agente já tem um servidor `cloudez`: pelo comando
de listagem dele, quando houver (`claude mcp get cloudez`, `codex mcp list`,
`gemini mcp list`), ou lendo o arquivo de configuração indicado na seção 3.

- **Registrado com `npx -y @cloudez/cloudez-mcp@latest`:** ele existe e só não
  carregou nesta sessão. Não registre de novo nem remova; vá para a seção 6.
- **Registrado com outro comando:** corrija o comando dessa entrada, sem criar
  uma segunda, e siga para a seção 4.
- **Não registrado:** siga para a seção 3.

## 3. Registrar

Use o jeito do agente em que você está rodando. Todos registram para o usuário
inteiro, e não só para este projeto: a skill está instalada para todos os
projetos, e o MCP precisa estar também.

| Agente | Como registrar |
| --- | --- |
| Claude Code | `claude mcp add cloudez -s user -- npx -y @cloudez/cloudez-mcp@latest` |
| Codex | `codex mcp add cloudez -- npx -y @cloudez/cloudez-mcp@latest` |
| Gemini CLI | `gemini mcp add -s user cloudez npx -y @cloudez/cloudez-mcp@latest` |
| Grok | `grok mcp add cloudez -- npx -y @cloudez/cloudez-mcp@latest` |
| VS Code (Copilot) | `code --add-mcp '{"name":"cloudez","type":"stdio","command":"npx","args":["-y","@cloudez/cloudez-mcp@latest"]}'` |
| Copilot CLI | entrada em `~/.copilot/mcp-config.json` (formato `mcpServers`, com `"type": "stdio"`) |
| Cursor | entrada em `~/.cursor/mcp.json` (formato `mcpServers`) |
| Windsurf / Devin Desktop | entrada em `~/.config/devin/mcp_config.json` (Windows: `%APPDATA%\devin\mcp_config.json`); em versões antigas do Windsurf, `~/.codeium/windsurf/mcp_config.json`. Use o que existir (formato `mcpServers`) |
| Antigravity | entrada em `~/.gemini/config/mcp_config.json` (formato `mcpServers`) |
| Zed | entrada em `context_servers` no arquivo de configurações do Zed |
| OpenCode | entrada em `~/.config/opencode/opencode.json` (formato `mcp`) |
| Kilo Code | entrada em `~/.config/kilo/kilo.json` (formato `mcp`) |

Formato `mcpServers` (Cursor, Windsurf/Devin, Antigravity; no Copilot CLI,
acrescente `"type": "stdio"`):

```json
{
  "mcpServers": {
    "cloudez": { "command": "npx", "args": ["-y", "@cloudez/cloudez-mcp@latest"] }
  }
}
```

Zed, em `context_servers`:

```json
{
  "context_servers": {
    "cloudez": { "command": "npx", "args": ["-y", "@cloudez/cloudez-mcp@latest"], "env": {} }
  }
}
```

Formato `mcp` (OpenCode e Kilo Code). Os dois esperam as tools só 5 segundos por
padrão. Na primeira vez o `npx` ainda está baixando o pacote, e o servidor
falharia por tempo; por isso o `timeout`:

```json
{
  "mcp": {
    "cloudez": {
      "type": "local",
      "command": ["npx", "-y", "@cloudez/cloudez-mcp@latest"],
      "enabled": true,
      "timeout": 60000
    }
  }
}
```

Ao editar um desses arquivos:

- **acrescente** a entrada `cloudez` e preserve o que já existe. O arquivo pode
  ter outros servidores do usuário;
- se já houver uma entrada `cloudez`, não crie outra: corrija o comando dela, se
  estiver diferente;
- se o arquivo não existir, crie com só esse conteúdo.

Se o agente não estiver na tabela, procure na documentação dele como adicionar
um servidor MCP local (stdio) para o usuário, com o nome `cloudez` e o comando
`npx -y @cloudez/cloudez-mcp@latest`.

Se o comando responder que já existe um servidor `cloudez`, ele já está
registrado e só não carregou nesta sessão: não registre de novo nem remova o
que existe. Vá para a seção 6.

## 4. Conferir o registro

Só diga que o servidor foi configurado depois de conferir, do mesmo jeito da
seção 2, que a entrada `cloudez` existe com o comando
`npx -y @cloudez/cloudez-mcp@latest`. O comando de registro ter voltado sem erro
não basta.

Na primeira vez, a listagem pode mostrar o servidor como falho ou desconectado
enquanto o `npx` baixa o pacote. O que se confere aqui é a entrada existir, e não
a conexão. Se a entrada não aparece, siga a seção 5.

## 5. Se não conseguir registrar

Se o usuário recusou a confirmação do agente, ou se você não tem permissão para
rodar o comando ou editar o arquivo, não tente de novo. Diga que o registro
precisa da autorização dele, mostre o comando ou o trecho de JSON exato da seção
3 e peça para ele aplicar. É o mesmo registro; só muda quem executa.

Vale também quando o próprio agente bloqueou a ação, por exemplo num modo
automático que não deixa o agente mudar a própria configuração. Não contorne o
bloqueio por outro caminho, como editar à mão o arquivo de configuração no lugar
do comando: o bloqueio é uma proteção do agente, e só o usuário decide passar
por ela.

## 6. Depois de registrar

A maioria dos agentes só carrega um servidor MCP novo numa sessão nova. Diga ao
usuário:

1. que o servidor da Cloudez foi configurado, ou já estava, conforme a
   conferência da seção 2 ou da 4;
2. que é preciso abrir uma sessão nova (ou reconectar os servidores MCP, se o
   agente permitir) e repetir o pedido;
3. que, na primeira vez, o servidor pode aparecer como falho por alguns
   segundos enquanto o pacote é baixado; tentar de novo resolve.

Não siga com a operação nesta sessão: as tools `cloudez_*` ainda não existem
aqui, e qualquer passo adiante falharia.
