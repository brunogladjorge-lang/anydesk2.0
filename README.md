# Acesso Remoto

Programa **gratuito e de código aberto** para ver e controlar outro computador **Windows**, parecido com o AnyDesk. É um único `.exe`, sem instalação e sem conta. Funciona na **rede local** e também pela **internet**, por meio de um servidor intermediário simples que você mesmo pode hospedar.

> ⚠️ Projeto experimental, feito para uso pessoal entre pessoas que se conhecem. Não passou por auditoria de segurança. Leia a seção [Segurança](#segurança) antes de usar.

---

## Índice

- [Recursos](#recursos)
- [Como funciona (visão geral)](#como-funciona-visão-geral)
- [Começando](#começando)
- [Usando o programa](#usando-o-programa)
- [Segurança](#segurança)
- [Detalhes técnicos](#detalhes-técnicos)
- [Servidor intermediário próprio](#servidor-intermediário-próprio)
- [Compilando o programa](#compilando-o-programa)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Limitações](#limitações)
- [Problemas comuns](#problemas-comuns)
- [Uso responsável e licença](#uso-responsável-e-licença)

---

## Recursos

- Controle completo de **mouse** (cliques, botão direito, rolagem) e **teclado** (inclui Tab, setas, Ctrl, Alt, Win e teclas de função)
- **Imagem em HD**, na resolução original da tela, com modo **Rápida** para conexões lentas
- Suporte a **vários monitores**: um botão por monitor na barra superior
- **Copiar e colar de texto** nos dois sentidos (Ctrl+C / Ctrl+V), que pode ser desligado
- **Tela cheia** (F11)
- **Conexão criptografada de ponta a ponta**, com chave derivada de uma senha nova a cada sessão
- Pela internet **sem abrir porta no roteador**: o PC acessado só faz conexão de saída
- Aviso fixo na tela de quem é acessado, com botão **Encerrar acesso**, e confirmação (Sim/Não) a cada pedido
- Impede o Windows de **suspender** enquanto o acesso está ligado, para a conexão não cair
- Um arquivo só, usa apenas o .NET Framework que já vem no Windows 10 e 11

---

## Como funciona (visão geral)

Existem dois papéis:

- **PC acessado** (host): clica em **Permitir acesso**. O programa gera uma senha e, se a opção de internet estiver marcada, um **ID de sala**.
- **PC que acessa** (viewer): digita o IP (rede local) ou o ID (internet) e a senha, e conecta.

O mesmo `.exe` faz os dois papéis.

### Na rede local

Os dois PCs se falam diretamente, pela porta TCP **50505**:

```mermaid
flowchart LR
    V["PC que acessa<br/>(viewer)"] <-->|"TCP 50505<br/>criptografado"| H["PC acessado<br/>(host)"]
```

### Pela internet

Os dois PCs se conectam a um **servidor intermediário** (relay). Ele junta os dois na mesma "sala" e **só repassa bytes**. Como tudo já chega criptografado com a chave da senha, o servidor não consegue ler a tela nem o que é digitado.

```mermaid
flowchart LR
    V["PC que acessa<br/>(viewer)"] -->|"WebSocket<br/>(saída)"| S["Servidor<br/>intermediário"]
    H["PC acessado<br/>(host)"] -->|"WebSocket<br/>(saída)"| S
    V -. "criptografia de ponta a ponta (senha)" .- H
```

### Passo a passo de uma conexão

```mermaid
sequenceDiagram
    participant H as PC acessado
    participant S as Servidor
    participant V as PC que acessa
    H->>H: Permitir acesso (gera senha e ID da sala)
    H->>S: entra na sala como "host" e espera
    V->>S: entra na sala (ID) como "viewer"
    S-->>H: ready
    S-->>V: ready
    H->>V: 16 bytes aleatórios
    V->>H: 16 bytes aleatórios
    Note over H,V: Cada lado deriva as chaves a partir da senha e dos 32 bytes
    V->>H: "ola4" (criptografado)
    Note over H: Se a senha estiver errada, a verificação falha e a conexão cai
    H->>H: Pergunta "Sim / Não" ao dono do PC
    H->>V: imagens da tela (criptografadas)
    V->>H: mouse, teclado, copiar/colar (criptografados)
```

---

## Começando

### Requisitos

- Windows 10 ou 11 (ou Windows Server 2012 ou mais novo). O .NET Framework já vem instalado, **não precisa instalar .NET nem C++**.
- Para usar pela **internet**, é necessário Windows 8 ou mais novo (usa WebSocket) e um servidor intermediário (veja [Servidor intermediário próprio](#servidor-intermediário-próprio)).
O aplicativo usa o meu servidor como padrão. Caso não tenha um servidor não é necessario configurar o servidor no aplicativo.

### Baixar

Baixe o `AcessoRemoto.exe` na aba **Releases** deste repositório e coloque em qualquer pasta. Não precisa instalar.

> **Aviso do Windows:** o arquivo não tem assinatura digital, então o Windows pode mostrar *"O Windows protegeu o computador"*. Clique em **Mais informações → Executar assim mesmo**. Alguns antivírus podem marcar o programa como suspeito, o que é comum em qualquer programa de acesso remoto que captura a tela e controla o mouse. Se preferir, [compile você mesmo](#compilando-o-programa).

### Na rede local (mesmo Wi-Fi ou roteador)

1. Abra o `AcessoRemoto.exe` nos dois PCs.
2. No PC que será acessado, clique em **Permitir acesso**. Se o firewall perguntar, permita apenas em **redes privadas**.
3. Anote o **IP** e a **senha** que aparecem (ou use **Copiar dados de acesso**).
4. No outro PC, digite o IP e a senha e clique em **Conectar**.
5. No PC acessado, clique em **Sim** no pedido de acesso.

### Pela internet

1. No PC que será acessado, marque **Permitir também pela internet** e clique em **Permitir acesso**.
2. Passe para a outra pessoa o **ID da sala** (9 números) e a **senha**.
3. No outro PC, digite o **ID no mesmo campo onde iria o IP**, mais a senha, e clique em **Conectar**.
4. No PC acessado, clique em **Sim**.

O programa decide sozinho: se o texto digitado tiver **9 números**, é um ID de sala e a conexão vai pelo servidor; se for um endereço (como `192.168.0.xxx`), a conexão é direta pela rede local.

> O `.exe` publicado já vem configurado com um servidor padrão mantido pelo autor, **sem garantia de disponibilidade**. Você pode usar o seu próprio servidor com o botão **Servidor**.

---

## Usando o programa

### Tela inicial

| Área | O que faz |
|---|---|
| **Este computador** | Mostra IP, senha e ID da sala. O botão **Permitir acesso** liga e desliga. |
| **Permitir também pela internet** | Liga o modo internet (gera o ID e conecta ao servidor). Só pode ser alterado com o acesso desligado. |
| **Copiar dados de acesso** | Copia IP, ID e senha para a área de transferência, prontos para enviar. |
| **Acessar outro computador** | Campo de IP ou ID, campo de senha e botão **Conectar**. |
| **Servidor** | Define outro servidor intermediário. Em branco, usa o padrão do programa. |

O indicador de status mostra **Desligado**, **Aguardando** ou **Sem servidor** (não foi possível alcançar o servidor intermediário).

### Janela de controle (quem acessa)

| Botão | Função |
|---|---|
| **Qualidade: HD / Rápida** | Alterna entre resolução original (JPEG 92) e imagem reduzida a no máximo 1280×720 (JPEG 55), mais leve para internet lenta. |
| **Copiar/colar: ligado/desligado** | Liga ou desliga o envio de texto entre os dois PCs. |
| **Tela cheia** | Também pelo atalho **F11**. A tecla F11 não é enviada ao outro PC. |
| **Desconectar** | Encerra a sessão. |
| **Monitor 1, 2…** | Aparece quando o PC acessado tem mais de um monitor. Escolhe qual tela ver e controlar. |

### Copiar e colar

Funciona para **texto** (até 1.000.000 de caracteres). O texto copiado no PC que acessa é enviado ao ativar a janela ou ao apertar Ctrl+V; o texto copiado no PC acessado durante a sessão é enviado para quem controla. Arquivos e imagens **não** são copiados.

### Modo teste no mesmo PC

Se você conectar no próprio computador, o programa entra em **modo somente ver**, para o mouse não ficar controlando a si mesmo em círculos.

---

## Segurança

### O que o programa faz para proteger

- **Senha nova a cada vez** que o acesso é ligado, gerada com gerador aleatório criptográfico (10 caracteres hexadecimais na rede local, **12 pela internet**).
- **O dono do PC precisa aceitar** cada pedido. O botão padrão do aviso é **Não**.
- **Aviso permanente** na tela do PC acessado (sempre por cima), com o botão **Encerrar acesso**.
- **Criptografia de ponta a ponta**: AES-256 com verificação de integridade (HMAC-SHA256). O servidor intermediário nunca vê o conteúdo.
- **Rede local: só aceita endereços privados** (`10.x`, `172.16–31.x`, `192.168.x`, `127.x`). Conexões vindas da internet pública pela porta direta são recusadas.
- **Limite de tentativas**: após **5 tentativas falhas**, o acesso é desligado automaticamente, com 2 segundos de espera a cada falha.
- Teclas e botões do mouse **pressionados são soltos** quando a sessão termina, para nada ficar "preso".
- O arquivo de log **não grava senhas nem o que foi digitado**.

### Pontos de atenção (leia)

- **Projeto não auditado.** Usa algoritmos padrão (AES, HMAC-SHA256, PBKDF2), mas o protocolo foi montado pelo projeto, sem revisão de especialistas. Não use para acessar sistemas críticos ou dados muito sensíveis.
- **A segurança depende da senha.** A chave é derivada da senha. Quem conseguir capturar o início de uma conexão pode tentar adivinhar a senha offline. Por isso ela é aleatória, curta de validade (muda toda sessão) e mais longa no modo internet. Não reutilize nem divulgue o ID e a senha.
- **O servidor intermediário não lê o conteúdo, mas vê metadados**: endereços IP de quem se conecta, IDs de sala, horários e volume de dados. Se isso importa, hospede o seu.
- **Qualquer pessoa que souber o endereço do servidor pode abrir uma sala vazia.** Para entrar no seu PC, ela precisaria do ID **e** da senha **e** de você clicar em Sim.
- **Janelas de administrador:** para controlar janelas com permissão elevada, o programa precisa ser executado como administrador (veja [Problemas comuns](#problemas-comuns)). Isso dá a quem está conectado controle total do PC, então só faça com quem você confia.

---

## Detalhes técnicos

### Visão do código

Todo o programa está em **um único arquivo C#** (`AcessoRemoto.cs`), com Windows Forms e as bibliotecas padrão do .NET Framework 4.5 ou mais novo. As partes principais:

| Componente | Responsabilidade |
|---|---|
| `Canal` | Conexão criptografada sobre qualquer fluxo (TCP direto ou WebSocket). |
| `RelayStream` | Faz o WebSocket do servidor intermediário se comportar como um fluxo comum. |
| `App` | Janela inicial, aceitar conexões, captura de tela e execução de mouse/teclado. |
| `Visor` | Janela de controle de quem acessa: desenha a tela remota e envia mouse/teclado. |
| `Config` | Guarda o servidor escolhido em `%APPDATA%\AcessoRemoto\servidor.txt`. |
| `Registro` | Escreve `AcessoRemoto-log.txt` na Área de Trabalho (sem dados sensíveis). |

### Criptografia (`Canal`)

1. Cada lado gera **16 bytes aleatórios** e envia ao outro. O sal é a concatenação `aleatório_do_host ‖ aleatório_do_viewer`.
2. A senha e o sal passam por **PBKDF2 (100.000 iterações)**, gerando **4 chaves de 32 bytes**: uma de cifra e uma de autenticação para cada direção.
3. Cada mensagem é cifrada com **AES-256-CBC** com um **IV aleatório novo**, e autenticada com **HMAC-SHA256** (cifrar e depois autenticar).
4. O HMAC cobre o **número da mensagem** (um contador por direção) mais o IV e o texto cifrado. Isso impede reenviar, remover ou reordenar mensagens.
5. Se a senha estiver errada, a verificação da primeira mensagem falha e a conexão é encerrada ("senha incorreta").

Formato de cada mensagem no fluxo:

```
[ tamanho (4 bytes) ][ IV (16 bytes) ][ texto cifrado ][ HMAC (32 bytes) ]
```

O tamanho máximo aceito por mensagem é de 10.000.000 de bytes.

### Mensagens dentro do canal

Depois do handshake, cada mensagem decifrada começa por um tipo:

| Origem | Mensagem | Significado |
|---|---|---|
| viewer → host | `ola4` | Primeira mensagem, confirma que a senha está certa. |
| host → viewer | `F` + JPEG | Quadro da tela (enviado só quando a imagem muda, no máximo ~20 por segundo). |
| host → viewer | `T` + n | Quantidade de monitores. |
| ambos | `C` + UTF-8 | Texto da área de transferência. |
| viewer → host | `M x y 0` | Mover o mouse. |
| viewer → host | `D x y b` / `U x y b` | Botão do mouse pressionado / solto. |
| viewer → host | `R n` | Rolagem. |
| viewer → host | `P vk` / `S vk` | Tecla pressionada / solta (código virtual do Windows). |
| viewer → host | `N n` | Trocar de monitor. |
| viewer → host | `Q 0/1` | Qualidade Rápida / HD. |
| viewer → host | `K 0/1` | Copiar/colar desligado / ligado. |

As coordenadas do mouse são normalizadas de 0 a 10000, então funcionam em qualquer resolução e escala de tela.

### Captura e controle (no PC acessado)

- **Captura:** `Graphics.CopyFromScreen` no monitor escolhido, comprimida em JPEG (qualidade 92 em HD, ou 55 e no máximo 1280×720 em Rápida). Uma imagem idêntica à anterior não é reenviada.
- **Entrada:** `mouse_event` e `keybd_event` da API do Windows.
- O programa se declara **consciente de DPI** (por monitor), então as coordenadas ficam certas mesmo com escala de 125%, 150% etc.
- Enquanto o acesso está ligado, usa `SetThreadExecutionState` para o Windows **não suspender** nem apagar a tela.

### Protocolo do servidor intermediário

O servidor é um servidor **WebSocket** simples:

```
GET /ws?room=<9 dígitos>&role=<host|viewer>   (upgrade para WebSocket)
```

- Cada **sala** tem no máximo **1 host e 1 viewer**.
- Quando os dois estão presentes, o servidor envia a mensagem de texto `ready` a ambos.
- Mensagens **binárias** de um lado são repassadas ao outro, sem alteração. Mensagens de texto dos clientes são ignoradas.
- Quando um lado sai, o servidor encerra o outro lado. O host reconecta sozinho e volta a esperar na mesma sala.
- Recusas usam códigos de fechamento: `4404` (sala não encontrada, porque o host não está esperando) e `4409` (sala ocupada).
- Cada mensagem enviada pelo programa tem no máximo 256 KB (quadros maiores são divididos em pedaços e remontados do outro lado).
- Um host novo **substitui** uma conexão de host antiga que ficou presa (PC que caiu sem avisar), exceto no meio de um acesso.
- Há um *heartbeat* (ping) periódico para derrubar conexões que sumiram.

---

## Servidor intermediário próprio

Só é necessário para acesso **pela internet**. Existem duas implementações com o mesmo protocolo.

### Opção A: sua própria VPS (Node.js)

Funciona em Windows ou Linux. Precisa do **Node.js 18 ou mais novo**.

```bash
cd servidor/node
npm install
node relay.js            # porta padrão 1111
# ou outra porta:
PORT=9000 node relay.js  # no Windows (cmd): set PORT=9000 && node relay.js
```

1. **Libere a porta TCP** escolhida no firewall do servidor **e** no painel do provedor, se houver.
2. Teste abrindo `http://IP_DO_SERVIDOR:1111` no navegador. Deve aparecer *"Servidor do Acesso Remoto ativo."*
3. **Mantenha rodando:**
   - Linux: crie um serviço `systemd` (`ExecStart=/usr/bin/node relay.js`, `Restart=always`).
   - Windows Server: crie uma tarefa agendada que execute `node.exe relay.js` na inicialização, como `SYSTEM`:

     ```
     schtasks /create /tn "AcessoRemoto" /tr "\"C:\Program Files\nodejs\node.exe\" C:\AcessoRemoto\relay.js" /sc onstart /ru SYSTEM /rl HIGHEST /f
     ```

4. No programa, clique em **Servidor** e digite `ws://IP_DO_SERVIDOR:1111`.

Com um domínio e HTTPS (por exemplo, atrás do Caddy ou Nginx com `reverse_proxy`), use `wss://seudominio.com`. O conteúdo já é criptografado de ponta a ponta mesmo com `ws://`, mas HTTPS esconde o tipo de tráfego da rede.

Formatos aceitos no campo **Servidor**: `ws://IP:porta`, `wss://dominio`, `https://dominio` ou apenas `dominio` (usa `wss://`).

### Opção B: Cloudflare Workers (sem VPS)

Usa Workers e Durable Objects (confira os limites do plano gratuito no painel da Cloudflare).

```bash
cd servidor/cloudflare
npx wrangler login
npx wrangler deploy
```

O comando mostra o endereço `https://acesso-remoto.SEUNOME.workers.dev`. Use `acesso-remoto.SEUNOME.workers.dev` no campo **Servidor** do programa.

---

## Compilando o programa

O programa usa apenas o .NET Framework (Windows Forms), sem pacotes externos.

### No Windows

No Prompt de Comando, na pasta do código:

```
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /codepage:65001 /target:winexe /out:AcessoRemoto.exe /r:System.Windows.Forms.dll /r:System.Drawing.dll AcessoRemoto.cs
```

### No Linux (Mono)

Compile contra as **bibliotecas de referência do .NET 4.5**, não contra as do Mono. Assim o `.exe` só usa funções que existem no Windows (compilar com as bibliotecas do Mono pode gerar chamadas inexistentes no Windows, como `TrimEnd(char)`, e dar o erro *"Método não encontrado"* no PC do usuário).

```bash
sudo apt install mono-devel
R=/usr/lib/mono/4.5-api
mcs -codepage:utf8 -nostdlib -noconfig -target:winexe -out:AcessoRemoto.exe \
  -r:$R/mscorlib.dll -r:$R/System.dll -r:$R/System.Core.dll \
  -r:$R/System.Windows.Forms.dll -r:$R/System.Drawing.dll AcessoRemoto.cs
```

---

## Estrutura do repositório

```
.
├── AcessoRemoto.cs        # o programa inteiro
├── build.sh               # compilação no Linux (Mono, contra .NET 4.5)
├── servidor/
│   ├── node/              # servidor intermediário em Node.js
│   │   ├── relay.js
│   │   ├── package.json
│   │   └── iniciar.bat    # atalho para Windows
│   └── cloudflare/        # servidor intermediário em Cloudflare Workers
│       ├── worker.js
│       └── wrangler.toml
└── README.md
```

---

## Limitações

| Limitação | Detalhe |
|---|---|
| Só Windows | O programa usa a API do Windows para capturar a tela e injetar mouse e teclado. |
| Janelas de administrador | Só respondem se o programa no PC acessado for executado **como administrador**. |
| Telas protegidas | A tela de permissão do Windows (UAC) e a tela de bloqueio **não são capturadas nem controladas**: o Windows protege essas telas. Quem está no PC acessado precisa agir nelas. |
| Só um monitor por vez | Dá para trocar entre monitores, mas não ver todos juntos. |
| Copiar e colar | Somente texto. Sem arquivos e imagens. |
| Sem transferência de arquivos | E sem áudio. |
| Uma pessoa por vez | Cada PC aceita uma sessão por vez. |
| Internet exige servidor | O programa só conecta pela internet por meio de um servidor intermediário (próprio ou o padrão). |
| Vídeo em JPEG | Imagem de boa qualidade, mas não tão eficiente quanto um codec de vídeo. Em redes lentas, use a qualidade **Rápida**. |

---

## Problemas comuns

**"Sem servidor" (em vermelho, no PC acessado)**
O programa não conseguiu falar com o servidor intermediário. Confira a internet, se o servidor está ligado e se a porta está liberada no firewall do servidor e do provedor. O acesso pela rede local continua funcionando.

**"Não foi possível chegar ao servidor"**
Mesmo motivo, mas visto por quem tenta conectar.

**"Sala não encontrada"**
O PC acessado precisa estar com **Permitir acesso** ligado e **Permitir também pela internet** marcado. Confira se o ID está igual ao da tela dele. O ID muda toda vez que o acesso é ligado.

**"O ID da sala tem 9 números"**
Você digitou números a mais ou a menos. Para um IP da rede local, use os pontos (`192.168.0.10`).

**"Senha incorreta ou acesso recusado"**
Confira a senha (ela muda toda vez que o acesso é ligado) e se o dono do PC clicou em **Sim**.

**"Normalmente é permitido apenas uma utilização de cada endereço de soquete"**
A porta `50505` já está em uso, normalmente porque o Acesso Remoto já está aberto em outra janela ou em segundo plano. Feche-o no Gerenciador de Tarefas. Se você só quer acesso pela internet, marque **Permitir também pela internet**: nesse modo a porta da rede local não é necessária.

**A imagem aparece, mas não consigo mexer em algumas janelas (por exemplo, Visualizador de Eventos)**
São janelas de administrador. No PC acessado, feche o programa e abra de novo com **botão direito → Executar como administrador**. Janelas de permissão do Windows (UAC) e a tela de bloqueio continuam fora do alcance.

**A conexão cai do nada**
O Windows pode estar entrando em suspensão. Versões recentes do programa evitam isso enquanto o acesso está ligado. Se continuar, veja o `AcessoRemoto-log.txt` na Área de Trabalho do PC acessado (procure a linha *"Controle encerrado"*). Atenção para não clicar, na tela remota, no aviso vermelho **Encerrar acesso**, que fica visível e pode ser clicado.

**O Windows ou o antivírus bloqueou o arquivo**
O `.exe` não é assinado digitalmente. Veja [Baixar](#baixar). Se não confia no binário, compile você mesmo.

**"Método não encontrado: …" ao conectar**
Use um `.exe` compilado contra as bibliotecas do .NET Framework (veja [Compilando o programa](#compilando-o-programa)).

---

## Uso responsável e licença

Use este programa **somente em computadores seus ou com a permissão de quem os usa**. Acessar o computador de alguém sem autorização é crime em muitos países. O programa foi feito para ser transparente (pergunta antes de conectar e mostra um aviso permanente) e **não deve ser modificado para funcionar escondido**.

O software é fornecido **"como está"**, sem garantias de qualquer tipo. Os autores não se responsabilizam por danos decorrentes do uso.

Licença: **MIT**
