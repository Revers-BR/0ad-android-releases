**[English](CHANGELOG.md)** | Português (Brasil)

# Changelog

Todas as mudanças notáveis deste projeto são documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/)
e este projeto adere ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

---

## [0.28.0-android-7] — 2026-12-22

### Adicionado

- **Gerenciador com duas abas:** **Dados** (status e versão instalada, download ou pasta) e **Gráficos** (OpenGL ES, Vulkan com o driver do sistema ou um driver customizado).
- **Botão Iniciar jogo.** Com os dados instalados, inicia sozinho após uma contagem de **10 segundos**; tocar na tela, trocar de aba ou sair do app cancela. Depois de baixar ou importar os dados o jogo não inicia mais sozinho.
- **Monitor de desempenho** durante a partida (**Ajustes → Gráficos…**): API gráfica, RAM do jogo e do sistema, CPU, GPU, temperaturas e estado térmico. Você escolhe o que mostrar, a opacidade, a posição e o tamanho. Vem desligado.
- A aba Gráficos mostra o nome do driver customizado salvo, e um aviso explica que o app volta para o OpenGL ES se o jogo falhar com ele.

- **Colocar construções em dois passos:** toque para pôr o fantasma, arraste para mover (pegue em qualquer parte do corpo dele), gire com um segundo dedo arrastando para cima ou para baixo e toque num ponto livre para colocar onde o fantasma está. Um toque não constrói mais na hora.

### Alterado

- **Ajustes → Gráficos…** na partida agora abre o monitor de desempenho. Para mudar a API ou o driver, feche o jogo e use a aba Gráficos do gerenciador.

---

## [0.28.0-android-6] — 2026-12-21

### Adicionado

- **Diálogo de gráficos** antes de iniciar o jogo: verifica a compatibilidade com Vulkan, explica as limitações e permite escolher OpenGL ES ou Vulkan.
- **Driver Vulkan customizado totalmente automático:** selecione o driver como biblioteca `.so` ou pacote `.zip`. O app valida e habilita; sem editar o `user.cfg` à mão e sem criar pasta de drivers.
- **Menu Ajustes** no ícone da borda esquerda, com **Gráficos…** e **Botões de toque…**.

### Alterado

- Se o jogo fechar inesperadamente usando Vulkan, o app volta para o OpenGL ES na próxima vez e avisa.
- Quando o driver gráfico para de responder, o jogo agora fecha com uma mensagem clara no log, em vez de uma queda.

---

## [0.28.0-android-5] — 2026-12-21

### Corrigido

- **Baixar mods** (mod.io) falhava com erro de certificado SSL. Agora usa os certificados do sistema Android.
- **Gráfico Vulkan com o driver do sistema:** o terreno aparecia corrompido (ruído cinza, listras, manchas pretas). Agora renderiza corretamente.
- **Vulkan:** o jogo fechava ao sair do app e voltar. Agora se recupera e continua.
- A lista de teclas no editor de botões na tela quase não rolava.

---

## [0.28.0-android-4] — 2026-12-19

### Adicionado

- **Tela de dados na primeira abertura.** O app baixa os dados oficiais (~1,3 GB, com velocidade e tempo restante) ou usa uma **pasta de jogo existente no lugar, sem copiar**. Os arquivos oficiais não são modificados. Sair do app durante o download o cancela.
- **Botões de teclado configuráveis na tela**, só durante a partida: tecla, nome (apelido), formato (quadrado, retângulo, círculo), modo (segurar ou alternar), posição e tamanho. As teclas seguem o mesmo caminho de um teclado físico, então funcionam em partidas online com jogadores de PC. O layout fica em `/sdcard/0ad/appdata/config/touchkeys.json`.
- **Rotação da câmera com dois dedos** (torcer). Opções no `user.cfg`: `touch.rotate`, `touch.rotatethreshold`, `touch.rotateinvert`.
- **Toque longo com arrasto:** o botão direito fica pressionado até soltar o dedo, então arrastar define a direção da formação.
- **Rolagem de listas nos menus** com um dedo (arrastar na vertical): `touch.menuscroll`, `touch.menuscrollstep`.
- **Modelos 3D Collada (`.dae`)**, por exemplo, em mods, agora abrem normalmente.
- Interface do app em **inglês e português**, conforme o idioma do aparelho.
- Aviso de que o download exige manter o app aberto.

### Modificado

- O toque longo (clique direito) passou de 1 s para 0,6 s (`touch.longpresstime`) e a ordem é dada ao soltar.
- O botão **Voltar** do Android agora é **Esc**, em vez de fechar o jogo.
- O visual das telas do app foi refeito (tela de dados em duas colunas, com fundo rotativo das artes oficiais do 0 A.D.).

### Removido

- O mod **`quickbar`**: os botões de teclado nativos o substituem, sem alterar o jogo nem exigir o mesmo mod de todos numa partida online.

### Corrigido

- Rolagem de borda que continuava sozinha depois de tocar perto da borda da tela.
- Botão esquerdo sintético que ficava preso quando o segundo dedo subia antes do primeiro durante a seleção em retângulo.
- Jogo que não abria quando o `config/default.cfg` não estava na pasta de dados: o app agora o coloca sozinho.

### Conhecido (limitações)

- **Editor de cenário (Atlas) indisponível.** O editor do 0 A.D. (Atlas) é um programa de computador, sem versão para Android. O botão do menu mostra um aviso. Mapas feitos no PC podem ser copiados para o aparelho.
- **Mods de terceiros não têm suporte oficial.** Numa partida online, todos os jogadores precisam ter os mesmos mods.
- **Multiplayer local funcionando.** Entre Android, Windows, Steam Deck usando IP do host.
- **Multiplayer online.** A conexão ao lobby funciona. Criar e entrar em partidas pelo lobby ainda não foi testado.
- **Shaders customizados não suportados.** Apenas shaders do `public.zip` são usados.
- **Drivers Vulkan customizados ainda em fase de testes.**

---

## [0.28.0-android-3] — 2026-11-14

### Adicionado

- **Conexão ao lobby multiplayer online.** Agora é possível conectar ao lobby de jogos online.

### Conhecido (limitações)

- **Multiplayer local funcionando.** Entre Android, Windows, Steam Deck usando IP do host.
- **Multiplayer Online.** A conexão ao lobby funciona. Criar e entrar em partidas pelo lobby ainda não foi testado.
- **Mods não suportados oficialmente.** Não testado; apenas o `quickbar` é mantido.
- **Shaders customizados não suportados.** Apenas shaders do `public.zip` são usados.
- **Drivers Vulkan customizados ainda em fase de testes.** A compatibilidade varia por GPU (Adreno 6xx/7xx/8xx) e por build do Turnip/PurpleVK.

---

## [0.28.0-android-2] — 2026-11-05

### Adicionado

- **Suporte a drivers Vulkan customizados.**
  - Carregamento de drivers customizados a partir de `/sdcard/0ad/drivers/<nome>/`.
  - Configuração via `user.cfg`: `rendererbackend.vulkan.library = "<nome>"`.
- Suporte a `rendererbackend = "vulkan"` com driver customizado, com fallback automático para o driver Vulkan do sistema em caso de falha.

### Conhecido (limitações)

- **Multiplayer local funcionando.** Entre Android, Windows, Steam Deck usando IP do host.
- **Multiplayer Online.** O lobby e a conexão multiplayer não foram adaptados.
- **Mods não suportados oficialmente.** Não testado; apenas o `quickbar` é mantido.
- **Shaders customizados não suportados.** Apenas shaders do `public.zip` são usados.
- **Drivers Vulkan customizados ainda em fase de testes.** A compatibilidade varia por GPU (Adreno 6xx/7xx/8xx) e por build do Turnip/PurpleVK. Recomenda-se testar com diferentes versões do driver e, se necessário, usar `TU_DEBUG=sysmem` para contornar problemas de renderização.

---

## [0.28.0-android-1] — 2026-10-15

### Adicionado

- Primeira release pública do port Android ARM64 do 0 A.D. 0.28.0.
- APK release assinado (~32 MB).
- Mod auxiliar `quickbar` — barra de atalhos expansível para jogar sem teclado.
- Documentação completa: `INSTALL.pt-BR.md`, `CONTROLS.pt-BR.md`, `TROUBLESHOOTING.pt-BR.md`, `REPORTING.pt-BR.md`.

### Características

- Engine compilando e executando em Android ARM64.
- Controles de toque: toque, pressionar e segurar, arrastar, pinçar.
- Áudio funcional (música e efeitos sonoros).
- GUI renderizando corretamente.

### Corrigido

- Crash ao abrir o jogo no Android 11+ por falta da permissão de armazenamento.
- Erro de instalação do APK (`INSTALL_FAILED_INVALID_APK`).

### Otimizado

- APK final bem menor (142 MB → 32 MB).

### Conhecido (limitações)

- **Multiplayer local funcionando.** Entre Android, Windows, Steam deck usando ip do host.
- **Multiplayer Online.** O lobby e a conexão multiplayer não foram adaptados.
- **Mods não suportados oficialmente.** Não testado, Apenas o `quickbar` é mantido.
- **Shaders customizados não suportados.** Apenas shaders do `public.zip` são usados.
- **Sem suporte a teclado físico ou gamepad.** Não testado

---

## Formato do changelog

### Tipos de mudança

- `Adicionado` — novas funcionalidades
- `Modificado` — mudanças em funcionalidades existentes
- `Descontinuado` — funcionalidades que serão removidas
- `Removido` — funcionalidades removidas
- `Corrigido` — correções de bugs
- `Segurança` — correções de vulnerabilidades

### Versionamento

Este projeto segue o padrão `MAJOR.MINOR.PATCH-variante`:

- **MAJOR/MINOR/PATCH** — versão do 0 A.D. base (ex: `0.28.0`)
- **variante** — número do port (ex: `android-1`, `android-2`)

Exemplo: `0.28.0-android-2` significa "segunda versão do port para Android baseada no 0 A.D. 0.28.0".