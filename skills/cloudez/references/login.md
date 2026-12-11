# Login

Quando usar: verificar se há um token da Cloudez salvo e, se não houver, criar a conta ou conduzir o usuário até o token no painel.

Use o retorno de `cloudez_auth_status`, que o SKILL.md já chamou (se não
chamou, chame agora). Ela é quem responde pelo estado da autenticação — o MCP é
o único que usa o token contra a API.

**`authenticated: true`** — diga de onde veio o token (`source`: `file` ou `env`)
e pare. Se `verified` for `false`, avise que não foi possível confirmar o token
com a API (o campo `warning` explica) — não trate como erro, mas não afirme que
está tudo certo. Se o usuário pediu para trocar o token, não pare: siga para o
passo 2, com o mesmo painel.

**`authenticated: false`** — há dois caminhos, e eles não se parecem. Quem já tem
conta entra com um token que ele mesmo gera no painel. Quem não tem conta se
cadastra aqui mesmo, e aí é você quem executa quase tudo.

**Não anuncie o resultado da checagem** ("não há autenticação salva", "sem
token ainda") — isso é mecanismo interno, não informação para o usuário. Vá
direto para o passo 1.

**Não comece pelo que você não faz.** Nada de "não consigo entrar no painel por
você", nem de explicar por que o token não passa pela conversa. Gerar o token no
painel é o jeito normal de entrar, e não uma limitação a justificar: o usuário
pediu para entrar, e a resposta é o próximo passo dele, já na primeira linha.

## 1. Qual é o painel dele?

**Se `cloudez_auth_status` já trouxe `panel_host`, não pergunte nada.** Ele já
entrou por esse painel nesta máquina, então tem conta: vá direto ao link do token,
em "Se tem conta". Reperguntar o que já se sabe é o tipo de atrito que faz o
usuário achar que nada fica salvo.

Sem `panel_host`, faça uma pergunta só, em texto: o endereço do painel que ele
usa para entrar, e, se ainda não tem conta, que diga, que você cria uma. Por
exemplo: "Qual o endereço do painel da Cloudez que você usa para entrar? Se
ainda não tem conta, me avise que eu crio uma para você." Não mencione
`panel_host` nem diga que nada foi salvo ainda.

- Respondeu com um endereço: siga "Se tem conta".
- Disse que não tem conta: siga "Se não tem conta".

Não presuma painel nenhum: a Cloudez é white-label, e cada revenda tem o seu
domínio. `cloud.configr.com` é o da Configr, não "o" painel; inventar um manda o
usuário para um site que não é o dele. Se ele não souber qual é, o endereço está
no e-mail de boas-vindas da revenda, ou é o que ele usa para entrar todo dia.

### Se tem conta

Com o `panel_host` que veio do `cloudez_auth_status`, pule para a mensagem
abaixo. Com o endereço que ele acabou de dar, **confira com `cloudez_panel_info`
antes de mandá-lo para lá.** Ele vai colar o
que estiver na barra de endereços — `https://painel.exemplo.com/sites/123`, ou só
`painel.exemplo.com` —, e a tool aceita as duas formas e devolve o host limpo em
`panel_host`. Use esse valor, e não o que ele colou: concatenar em cima do que
veio produz `.../sites/123/account?tab=token`, que não existe.

Se vier `panel_not_found`, o endereço está errado. Diga isso e peça de novo, em
vez de mandá-lo abrir uma página que não vai carregar. Confirmado com sucesso,
o painel já fica gravado nesta máquina sozinho — não é preciso chamar mais
nada para isso.

Então, com o `panel_host`:

```
Abra: https://<panel_host>/account?tab=token
Gere o token e copie (Ctrl+C / Cmd+C).
Me avise quando tiver copiado o token.
```

Se `cloudez_auth_status` trouxe `panel_host_alt`, a linha do link vira duas:

```
Abra: https://<panel_host>/account?tab=token
(se não abrir, use https://<panel_host_alt>/account?tab=token)
```

O alternativo é o endereço `*.cloudez.app` da revenda: há parceiro que não
aponta o DNS do domínio principal, e aí só ele abre o painel.

**Mande só isso.** Não repita de volta qual painel ele escolheu — ele acabou de
dizer —, e não antecipe telas que ele talvez nem veja. Se o painel pedir alguma
coisa antes do token, como validar o telefone, ele conta e você responde na hora.
Explicar de antemão o que *pode* acontecer transforma três linhas num parágrafo
que ninguém pediu, e enterra a única frase que importa: você está esperando o
token.

O "me avise quando tiver copiado" acima pressupõe que **você** vai capturar o
token pelo clipboard (passos 2.1 ou 2.2), que é o caso comum. Decida o caminho do
passo 2 **antes** de escrever a mensagem: com a tool `cloudez_login_from_clipboard`
disponível, a mensagem é a de cima. Sem ela e sem como montar o pipe do 2.2, quem
executa é o usuário, e a mensagem vira esta:

```
Abra: https://<panel_host>/account?tab=token
Gere o token e copie. Depois rode o comando abaixo no terminal e cole o token
quando ele pedir (o que você colar não aparece na tela):

node "<caminho absoluto da skill>/scripts/cloudez-login"

Me avise quando terminar.
```

Se o agente oferece ao usuário um jeito de rodar um comando no terminal da
própria sessão, acrescente uma frase dizendo qual é. Não diga por que o
clipboard não foi usado ("não há ferramenta nesta máquina"): é mecanismo, e não
muda nada no que ele faz.

Errar isso custa uma ida e volta boba: ele copia, avisa, e só então descobre que
ainda falta rodar alguma coisa.

**Siga para o passo 2.**

### Se não tem conta

**A conta nasce sempre na Configr**, em `cloud.configr.com`. Não pergunte se
ele veio por alguma revenda, e não peça o domínio de painel nenhum aqui: quem
precisar de conta numa revenda entra pelo ramo "Se tem conta", com o painel
dela.

#### Colete os dados, um por vez

Pergunte **em texto, uma pergunta por mensagem**, nesta ordem: nome completo,
e-mail, telefone com DDD. Três campos numa mensagem só voltam pela metade, e aí
falta justo o que trava o cadastro.

**Não faça essas três como pergunta com opções.** Nome, e-mail e telefone são
texto livre, e a ferramenta de pergunta com opções de alguns agentes recusa a
chamada sem opções: você perde um turno até cair na pergunta em texto. Opções
servem nas escolhas de verdade deste procedimento, como "já tem conta?" e "os
dados estão certos?", e só nelas.

Não peça senha, e não aceite se ele oferecer. O cadastro não tem esse campo: a
conta nasce com uma senha aleatória que ninguém conhece, e ele define a dele pelo
e-mail que chega no fim deste fluxo. Senha colada aqui ficaria no transcript da
sessão sem ter servido para nada.

#### Confirme antes de cadastrar

Repita os três de volta e espere ele confirmar. É a última parada antes de uma
conta existir de verdade, e o telefone é onde isso importa mais: sem código de
país, um número de 10 ou 11 dígitos é lido como **brasileiro**. Para quem está em
Portugal, isso está errado, e ele só descobriria quando o SMS não chegasse.

Se ele corrigir alguma coisa, refaça a confirmação com o valor novo.

#### Cadastre

Chame `cloudez_signup` com `panel_host: "cloud.configr.com"`, `full_name`,
`email` e `phone`. Ela cria a conta, guarda o token desta máquina e dispara o
SMS. **Não rode o `cloudez-login`, e não vá para o passo 2**: o token já foi
salvo pela tool, e não passou por aqui em momento nenhum.

Quando falhar, o código diz o que fazer:

| `code` | O que fazer |
|---|---|
| `email_already_registered` | Ele tinha conta e não sabia. Volte ao ramo "Se tem conta", com `cloud.configr.com`. **Não diga que a conta foi criada agora** — ela é anterior, e nenhum SMS saiu desta tentativa |
| `phone_already_used` | A Cloudez aceita um telefone por conta. Peça outro número |
| `signup_rejected` | Mostre a recusa, corrija o campo apontado e chame de novo. A conta **não** foi criada |
| `signup_incomplete` | A conta **foi** criada. **Não chame de novo** — leia abaixo |
| `already_authenticated` | Apareceu um token válido no meio do caminho. Pare e confirme com o usuário antes de trocar de conta |
| `panel_not_found` ou `register_disabled` | Inesperado para `cloud.configr.com` — não é a revenda errada, é falha da própria Configr. Mostre o erro ao usuário em vez de tentar outro painel |

O `signup_incomplete` é o único que engana. Ele parece um erro de "não deu
certo", mas significa que a conta existe e uma etapa posterior falhou. Repetir só
devolve `email_already_registered` e deixa o usuário achando que não tem conta
nenhuma. O caminho é o que o `hint` diz: definir a senha pelo link de recuperação
do painel e pegar o token por lá.

#### Confirme o SMS

Com `code_sent: true`, peça os seis dígitos e chame `cloudez_confirm_phone` com o
`phone_id` do retorno. Não afirme que o SMS chegou: o que a tool observou é que a
Cloudez aceitou enviar, e a entrega ela não vê.

- **não chegou** — `cloudez_resend_phone_code` com o mesmo `phone_id`;
- **`sms_code_invalid`** — o código não bate. Confira os dígitos com ele; se
  desconfiar que leu um SMS antigo, reenvie e peça o novo;
- **`code_sent: false` no signup** — o `warning` diz o que houve. Tente o reenvio
  antes de pedir qualquer código.

#### Feche

Com `phone_verified: true`, a conta está ativa e o token já está salvo. Chame
`cloudez_get_trial_plan` com `panel_host: "cloud.configr.com"` — o mesmo do
cadastro. Sem `trial_ia_plan_id` no retorno, a Configr não tem plano trial
configurado: **não chame `cloudez_setup_trial_cloud`**, siga direto para a
frase de fechamento abaixo — é o caso "sem trial disponível", não "trial
falhou".

Com o `trial_ia_plan_id`, chame `cloudez_setup_trial_cloud` passando esse
mesmo id, para contratar o cloud de teste grátis da conta. **A contratação do
teste é sempre feita por esta tool — nunca é algo que o cliente faz por conta
própria no painel.** Diferente da contratação paga (ver
[hire-cloud.md](hire-cloud.md)), que é deliberadamente manual porque envolve
dinheiro e escolha de plano do usuário, o teste grátis não tem opção manual
equivalente neste fluxo: se a tool não conseguir, o caminho é o suporte da
Cloudez, não o painel.

**Não repita a chamada se ela falhar.** Não é idempotente: se o provisionamento
tiver ocorrido apesar do erro reportado, uma segunda chamada cria um SEGUNDO
cloud.

- **`cloud_setup_unconfirmed`** — a chamada falhou DEPOIS de enviada (visto na
  prática: provisionar demora, e um timeout não significa que nada foi criado).
  Chame `cloudez_list_clouds` antes de dizer qualquer coisa ao usuário: se o
  cloud já aparecer lá, trate como sucesso; se ele realmente não existir, trate
  como o caso "trial falhou" da frase de fechamento abaixo.
- **`trial_already_exists`** — a conta já tem um cloud. Chame `cloudez_list_clouds`
  e trate como sucesso: não é erro, é a conta já pronta para o próximo passo.
- **`cloud_limit_reached`** — limite de clouds da conta. Não é algo que se
  resolve por aqui: diga ao usuário para contatar o suporte da Cloudez.

**Feche em uma ou duas frases curtas, não numeradas.** O usuário não precisa do
passo a passo interno — só do que muda para ele. **Não lidere com o painel nem
com definir senha** — uma conta recém-criada, no caminho feliz, não precisa de
nenhum dos dois para o que vem a seguir, que é ter um site publicado. No
caminho feliz:

> Sua conta foi criada com sucesso, com uma cloud de teste já pronta. Quer que
> eu continue e configure o deploy da sua aplicação agora?

Se ele topar, siga [setup.md](setup.md). Não é preciso mencionar
`company_name` nem o cloud/servidor separadamente quando os dois passos deram
certo: "conta criada com sucesso" já cobre.

O e-mail para definir a senha do painel só entra na conversa quando o usuário
precisar de fato acessar o painel — não como parte do fechamento padrão.

Só acrescente algo além do fechamento padrão quando um dos dois **não** deu
certo:

- `password_email_sent: false` — aqui sim mencione o e-mail: diga que esse
  passo falhou e que ele usa "esqueci minha senha" no painel para definir a
  dele;
- sem `trial_ia_plan_id` (esta revenda não tem plano trial configurado) —
  diga que não há teste grátis disponível, e que para ter um cloud é preciso
  contratar um plano em `https://cloud.configr.com/clouds/create`. Isso é
  contratação paga, não o teste — a distinção importa porque é a única vez
  neste procedimento em que mandar o cliente ao painel é a resposta certa;
- `cloudez_setup_trial_cloud` falhou e `cloudez_list_clouds` confirmou que o
  cloud não existe — diga que a conta foi criada mas o teste grátis não pôde
  ser provisionado, e peça para ele contatar o suporte da Cloudez. **Não**
  mande para o painel: contratar o teste não é algo que o cliente faz sozinho.

## 2. Capturar o token

**Este passo é só de quem já tinha conta.** Quem se cadastrou pelo passo 1 já
está autenticado.

A razão de cada trava daqui em diante é a mesma: **o token não passa pelo seu
contexto em nenhum dos caminhos.**

São três caminhos, nesta ordem. Em todos, **espere o usuário dizer que copiou**
antes de ler o clipboard: ler antes é ler o que mais ele tiver copiado, e esse
conteúdo iria à API da Cloudez como candidato a token.

### 2.1. Pela tool `cloudez_login_from_clipboard`

É o caminho principal. A tool lê o clipboard no processo do MCP, confere o token
com a API e o grava, sem ele passar pela conversa e sem comando no shell. Por
rodar fora do seu shell, ela funciona mesmo quando o agente executa comandos numa
sandbox que não deixa ler o clipboard ou gravar fora do projeto
([por quê](#por-que-a-tool-vem-antes-do-pipe)).

Peça só uma coisa ao usuário: que copie o token e avise. Confirmado, chame a tool
e leia o retorno:

- **`authenticated: true`:** pronto. Siga para o passo 3.
- **`clipboard_empty` ou `clipboard_not_token`:** o clipboard tinha outra coisa, ou
  nada. Peça para ele copiar de novo só o token e chame mais uma vez; se falhar de
  novo, vá para o 2.3.
- **`token_invalid`:** a Cloudez recusou o token. Ele gera outro na mesma página do
  passo 1, copia, e você chama de novo.
- **`clipboard_unavailable` ou `token_write_failed`:** não há como fazer por aqui.
  Vá direto para o 2.3, sem tentar o 2.2: o pipe esbarraria no mesmo limite.

Sem a tool na lista (um MCP de versão antiga), siga o 2.2.

#### Por que a tool vem antes do pipe

O pipe do 2.2 roda no seu shell, e há agentes que executam todo comando numa
sandbox. Num teste real, num agente assim no Windows, o `Get-Clipboard` leu o
token e a gravação falhou com `EPERM`: a sandbox só deixava escrever na pasta do
projeto, e o token mora em `~/.cloudez`. O MCP é um processo à parte, e nesse mesmo teste respondeu
normalmente.

### 2.2. Pelo pipe no shell, executado por você

Só quando a tool do 2.1 não existe. Os comandos usam `<skill>`, a pasta desta
skill (a que tem o `SKILL.md`). Troque pelo caminho absoluto e mantenha as aspas:
no Windows, a pasta do usuário costuma ter espaço no nome. Monte o comando pelo
sistema operacional:

- **macOS:**
  `pbpaste | node "<skill>/scripts/cloudez-login" --stdin`
- **Windows:**
  `powershell -NoProfile -Command Get-Clipboard | node "<skill>/scripts/cloudez-login" --stdin`
- **Linux:** o primeiro destes que existir, nesta ordem:
  - `wl-paste | node "<skill>/scripts/cloudez-login" --stdin`
  - `xclip -o -selection clipboard | node "<skill>/scripts/cloudez-login" --stdin`
  - `xsel --clipboard --output | node "<skill>/scripts/cloudez-login" --stdin`
  - no WSL, o clipboard é o do Windows:
    `powershell.exe -NoProfile -Command Get-Clipboard | node "<skill>/scripts/cloudez-login" --stdin`

  Confira antes, numa chamada só, com
  `command -v wl-paste xclip xsel powershell.exe`. Isso só lista os que existem e
  não lê o clipboard. Sem nenhum deles, vá para o 2.3.

Só vale quando você roda na mesma máquina que o usuário e tem um shell para
executar. Num sandbox remoto, o clipboard lido não é o dele: vá para o 2.3.

Se o `cloudez_auth_status` trouxe `clipboard_command`, é o mesmo pipe já montado
pelo MCP, apontando para a cópia do script que ele encontrou. Pode usá-lo como
veio, mas prefira o montado a partir de `<skill>`, que é a cópia que acompanha
estas instruções.

**Não mostre o comando a ele.** Exibir o `pbpaste | ... --stdin` faz parecer que
ele é que deve rodá-lo, e aí ou ele executa sem precisar, ou fica esperando para
ver quem vai primeiro. A instrução tem de terminar em "me avise quando tiver
copiado o token" e mais nada — o pipe é assunto seu.

Confirmado, rode o comando como montado, sem reescrever o caminho nem acrescentar
nada ao pipe. Leia o JSON: `invalid_token` ou `empty_token` quase sempre é o
clipboard com outra coisa, ou vazio. Peça para ele copiar de novo só o token e
rode uma vez mais; se falhar de novo, ou se o comando nem chegar a rodar, vá para
o 2.3.

### 2.3. No terminal do usuário

Sem clipboard disponível, ou se o 2.1 e o 2.2 falharem, quem roda é o usuário,
no terminal dele. O script pede o token num prompt que não ecoa. Mostre o
comando com o caminho absoluto já trocado:

```
node "<caminho absoluto da skill>/scripts/cloudez-login"
```

Se o agente oferece ao usuário um jeito de rodar um comando no terminal da
própria sessão, onde existe TTY, diga qual é: poupa a troca de janela.

Não tente o modo interativo pelo seu shell: ali não há terminal de controle, e o
script responde `no_tty`. Se você já recebeu esse erro, ele traz
`terminal_command` com o caminho absoluto montado; repasse esse comando.

O `hint` do `cloudez_auth_status` pode dizer só "rode cloudez-login no terminal".
Não repasse o nome puro: ele não está no PATH de ninguém. Mostre sempre o comando
com `node` e o caminho absoluto.

**Nunca monte o pipe com o token.** `echo "<token>" | node .../cloudez-login --stdin`
só é possível se você conhece o token — e se conhece, ele já vazou para o
contexto e para o transcript. O `--stdin` é seguro porque quem executa não vê o
valor: use o clipboard do passo 2.2, um arquivo, ou `$CLOUDEZ_TOKEN`, nunca um
literal.

O token vem do painel da Cloudez — é a única forma de autenticar quem já tem
conta. Se ele pedir login com e-mail e senha, diga que foi descontinuado
(`--password` responde `password_login_disabled`).

**Nunca peça o token na conversa.** Nem "cole aqui que eu salvo", nem em pedaços,
nem "só os últimos caracteres". O que passa por aqui fica no meu contexto e no
transcript da sessão — um lugar que o usuário não controla e não consegue limpar.
O prompt do `cloudez-login` roda no terminal dele, não ecoa o que é digitado, e
salva com permissão 0600.

Vale para a senha do painel também, com ainda mais força: ela não tem uso nenhum
neste fluxo. Se ele oferecer, recuse e siga para o token.

## 3. Confirmar

Com o 2.1, o retorno da tool já é a confirmação: não chame mais nada. Depois que
o script rodar (por você no 2.2, ou por ele no 2.3, quando disser que fez), chame
`cloudez_auth_status` de novo. O MCP relê o token a cada chamada,
então não é preciso reiniciar nada. Se continuar falhando:

- `authenticated: false` com `message` sobre recusa — a Cloudez rejeitou o token.
  Errado, expirado ou revogado: ele gera outro na mesma página do passo 1. Você
  não resolve isso;
- `authenticated: false` com `source: none` — nada foi salvo. Vale conferir se
  ele rodou o comando e se terminou sem erro.
