# Acesso Remoto

Programa gratuito e de código aberto para ver e controlar outro computador **Windows** pela **rede local**, parecido com o AnyDesk. É um único `.exe`, sem instalação e sem conta. Usa só o que já vem no Windows 10 e 11.

## Recursos

- Controle de mouse e teclado do outro PC
- Imagem em HD (resolução original), com modo "Rápida" para redes lentas
- Suporte a vários monitores, com troca pela barra superior
- Copiar e colar de **texto** nos dois sentidos (Ctrl+C / Ctrl+V)
- Tela cheia (F11)
- Visual escuro e simples

## Como usar

1. Baixe o `AcessoRemoto.exe` em **Releases** e abra nos dois PCs, que devem estar na mesma rede.
2. No PC que será acessado, clique em **Permitir acesso**. Aparecem o IP e uma senha, que muda a cada vez.
3. No outro PC, digite o IP e a senha e clique em **Conectar**.
4. No PC acessado, clique em **Sim** para aceitar. Se o firewall perguntar, permita só em **redes privadas**.

## Segurança

- Senha nova a cada vez que o acesso é ligado
- O dono do PC precisa aceitar cada conexão
- Aviso fixo na tela enquanto alguém controla, com o botão **Encerrar acesso**
- Conexão criptografada (AES + HMAC-SHA256, chave derivada da senha com PBKDF2)
- Só aceita conexões de endereços de rede local (10.x, 172.16–31.x, 192.168.x)
- Bloqueia após 5 tentativas com senha errada

> Não abra a porta (50505) no roteador para acessar pela internet. O programa foi feito para rede local.

## Limitações

- Só Windows e só rede local (sem acesso pela internet)
- Copiar e colar funciona apenas com texto, sem arquivos ou imagens
- Não captura a tela de bloqueio nem as telas de administrador (UAC)
- Sem transferência de arquivos e sem áudio
- O `.exe` não é assinado digitalmente, então o Windows pode mostrar "O Windows protegeu o computador" (clique em **Mais informações → Executar assim mesmo**) e alguns antivírus podem desconfiar de programas que capturam a tela e controlam o mouse. Se preferir, compile você mesmo.


## Aviso

Use apenas em computadores seus ou com permissão de quem os usa. O projeto é experimental.

## Licença

MIT