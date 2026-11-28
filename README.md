# Deck Obs Control

[![Versão mais recente](https://img.shields.io/github/v/release/generson-a-silva/deck-obs-control-releases?label=vers%C3%A3o&color=2563eb)](https://github.com/generson-a-silva/deck-obs-control-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/generson-a-silva/deck-obs-control-releases/total?label=downloads)](https://github.com/generson-a-silva/deck-obs-control-releases/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4)
![Linux](https://img.shields.io/badge/Linux-.deb%20%7C%20.rpm%20%7C%20Flatpak%20%7C%20AppImage-f9a825)

**Deck de botões e painel de controle do OBS Studio, no computador e no celular.**

Com o Deck Obs Control, você troca cenas, liga e desliga fontes, controla o áudio, inicia a transmissão e mostra overlays na tela com um toque, pelo computador ou por qualquer celular e tablet da mesma rede, sem instalar nada neles.

> **[⬇ Baixar a versão mais recente](https://github.com/generson-a-silva/deck-obs-control-releases/releases/latest)**

![Deck de botões do Deck Obs Control, com cenas, transmissão, gravação, slider de volume e medidor de áudio](screenshots/deck.png)

Este repositório guarda só os instaladores e as notas de cada versão. O código-fonte não é público.

---

## Para quem é

- **Igrejas e ministérios** que transmitem cultos com equipes de voluntários, sem experiência técnica: o deck mostra só os botões que cada um precisa.
- **Streamers e criadores de conteúdo** que querem um controle por botões sem comprar um equipamento dedicado. O celular ou o tablet que já estão na mesa fazem esse papel.
- **Escolas, eventos e pequenas produções** em que uma pessoa opera o OBS e outra cuida dos letreiros, do placar ou do áudio, cada uma no próprio aparelho.

## O que ele faz

**Deck de botões**

- Botões para cenas, fontes, áudio, transmissão, gravação, replay, câmera virtual, filtros, transições e atalhos do OBS.
- Botões com ícones (todos os do Lucide, com busca em português), imagens, emojis, cores e textos com variáveis, como a cena atual ou o tempo da mídia.
- O botão mostra o estado do OBS: muda de cor e de ícone quando a cena está no ar ou a fonte está visível.
- Sliders de volume do sistema, de um aplicativo ou de uma fonte do OBS, e medidores de áudio em tempo real.
- Perfis e páginas, várias grades, seleção e movimentação de vários botões, e desfazer.
- Macros com várias ações em sequência e atalhos de teclado globais.
- Ações do sistema: controle de mídia, abrir programa, pasta ou arquivo, e executar comando.

**Celulares e tablets**

- O mesmo deck e o mesmo painel abrem no navegador de qualquer aparelho da rede local. Basta ler o QR code e digitar o PIN.
- Cada aparelho tem suas permissões e sua página inicial: o voluntário da câmera vê só os botões de câmera.
- Pode ser adicionado à tela inicial do celular como um app.

**Painel do OBS**

- Cenas com prévia e programa, mixer de áudio, transições e estatísticas da transmissão (quadros perdidos, CPU, bitrate).
- Parar transmissão, gravação, replay e câmera virtual pede um segundo toque, para evitar acidentes.

**Overlays para a transmissão**

- Lower thirds (nome e cargo), textos, placar e contador, cronômetro, letreiro, logotipo e overlays personalizados.
- Instalação guiada no OBS, prévia antes de ir ao ar e cores da sua identidade visual.

**No dia a dia**

- Backup automático e restauração completa ou por partes.
- Identidade visual com nome, logotipo e cor da sua igreja ou do seu canal.
- Abre junto com o sistema e pode ficar só na bandeja, com os celulares e os atalhos funcionando.
- Atualizações automáticas, que nunca reiniciam o app no meio de uma transmissão.

## Telas

**Painel do OBS**: transmissão, gravação, cenas com prévia e programa, fontes e mixer de áudio.

![Painel do OBS com transmissão e gravação em andamento, modo estúdio, cenas e mixer de áudio](screenshots/painel.png)

**Overlays**: lower third, placar, contagem regressiva e letreiro na saída do OBS, com prévia no próprio app.

![Tela de overlays com a prévia de um lower third, um placar, uma contagem regressiva e um letreiro](screenshots/overlays.png)

**Editor de botão**: texto com variáveis, ações em sequência, atalho e aparência.

![Editor de botão com o texto, a ação de trocar de cena e as abas de atalho e aparência](screenshots/editor.png)

**No tablet e no celular**: o mesmo deck, pelo navegador. No celular em pé, a grade se vira para os botões ficarem maiores.

<p>
  <img src="screenshots/tablet.png" alt="Deck aberto no navegador de um tablet" width="66%">
  <img src="screenshots/celular.png" alt="Deck aberto no navegador de um celular em pé, com a grade virada" width="28%">
</p>

## Compatibilidade

|                         | Requisito                                                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Windows**             | Windows 10 ou 11, 64 bits (x64)                                                                                                             |
| **Linux**               | Distribuição atual de 64 bits (x64), como Ubuntu 22.04+, Debian 12+, Fedora, Linux Mint, Arch e derivadas (.deb, .rpm, Flatpak ou AppImage) |
| **macOS**               | Ainda não disponível                                                                                                                        |
| **OBS Studio**          | Versão 28 ou mais nova, que já traz o obs-websocket 5                                                                                       |
| **Celulares e tablets** | Android, iPhone e iPad com um navegador atual (Chrome, Safari, Firefox, Edge), na mesma rede do computador                                  |
| **Rede**                | Wi-Fi ou cabo, com IPv4 ou IPv6. Não precisa de internet para usar                                                                          |

O OBS pode estar no mesmo computador ou em outro da mesma rede.

## Instalação

### Windows

1. Baixe o `Deck-Obs-Control-Setup-X.Y.Z.exe` da [versão mais recente](https://github.com/generson-a-silva/deck-obs-control-releases/releases/latest).
2. Abra o instalador e aceite o termo de licença.
3. Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo**. O aviso aparece porque o instalador ainda não tem assinatura digital.

### Linux

Baixe da [versão mais recente](https://github.com/generson-a-silva/deck-obs-control-releases/releases/latest) o pacote do seu sistema. Na primeira abertura, aceite o termo de licença.

**Ubuntu, Debian, Linux Mint e derivadas (.deb):** baixe o `deck-obs-control_X.Y.Z_amd64.deb` e instale pela loja de aplicativos (clique duas vezes no arquivo) ou no terminal:

```bash
sudo apt install ./deck-obs-control_*_amd64.deb
```

**Fedora, openSUSE e derivadas (.rpm):** baixe o `deck-obs-control-X.Y.Z.x86_64.rpm` e instale no terminal:

```bash
sudo dnf install ./deck-obs-control-*.x86_64.rpm      # Fedora
sudo zypper install ./deck-obs-control-*.x86_64.rpm   # openSUSE
```

O app aparece no menu de aplicativos. As versões novas se instalam pelo próprio app, que pede a senha do computador.

**Flatpak (qualquer distribuição com Flatpak):** baixe o `Deck-Obs-Control-X.Y.Z.flatpak` e abra pela loja de aplicativos (clique duas vezes no arquivo) ou no terminal:

```bash
flatpak install --user Deck-Obs-Control-*.flatpak
```

Se o Flatpak pedir, deixe adicionar o Flathub, de onde vem a base do app. O app avisa quando sair versão nova; para atualizar, instale o arquivo da versão nova do mesmo jeito (os dados continuam).

**Outras distribuições (AppImage):** baixe o `Deck-Obs-Control-X.Y.Z.AppImage`, dê permissão de execução (botão direito → Propriedades → Permitir executar, ou `chmod +x Deck-Obs-Control-*.AppImage` no terminal) e abra o arquivo. Se ele não abrir, instale o FUSE (`sudo apt install libfuse2` no Ubuntu e no Debian). Para as atualizações automáticas funcionarem, abra sempre o app pelo próprio arquivo AppImage.

## Primeiros passos

1. No OBS, abra **Ferramentas → Configurações do servidor WebSocket** e marque **Habilitar servidor WebSocket**. Se usar senha, copie-a.
2. No Deck Obs Control, abra **Ajustes → OBS**, informe o endereço (`127.0.0.1` se o OBS estiver no mesmo computador), a porta (padrão `4455`) e a senha, e conecte.
3. Para usar no celular, abra **Ajustes → Dispositivos → Novo dispositivo**, leia o QR code com a câmera do celular e digite o PIN que aparece na tela.

## Atualizações

O app procura versões novas ao abrir e a cada 6 horas. Em **Ajustes → Atualizações**, você escolhe:

- **Baixar e instalar automaticamente** (padrão): a versão nova entra quando você fechar o app.
- **Só baixar e instalar depois**: você clica em "Instalar" quando for um bom momento.
- **Baixar e instalar manualmente**: o app só avisa que há versão nova.
- **Desativar atualizações**: o app não procura sozinho.

O app nunca reinicia sozinho no meio de uma transmissão. As novidades de cada versão aparecem no próprio app e na [lista de versões](https://github.com/generson-a-silva/deck-obs-control-releases/releases).

## Privacidade e segurança

- O app funciona no seu computador e **não envia dados pessoais, de uso ou de diagnóstico** a ninguém. A única conexão com a internet é a procura por atualizações neste repositório do GitHub, que pode ser desligada.
- Celulares e tablets só entram com um PIN de uso único e podem ser removidos a qualquer momento. Cada um tem permissões próprias.
- A senha do OBS fica guardada com o cofre de senhas do sistema.
- Um registro em **Ajustes → Segurança** mostra quem acionou o quê, e de qual aparelho.

## Suporte

Dúvidas, problemas ou sugestões: abra **Ajustes → Suporte** no app. Ele abre um e-mail para o desenvolvedor já com a versão e um resumo do sistema, que você pode apagar se preferir.

## Licença

O Deck Obs Control é gratuito para uso pessoal e comercial, inclusive em transmissões com fins lucrativos, em quantos computadores você quiser. O instalador mostra o termo de licença completo antes de instalar.

A distribuição é feita só por aqui: compartilhe o link desta página, e não os instaladores, para que todos recebam versões originais e atualizadas.

O Deck Obs Control é independente e não é afiliado ao OBS Project nem endossado por ele. "OBS" e "OBS Studio" são marcas de seus titulares.

© Generson Avelino da Silva
