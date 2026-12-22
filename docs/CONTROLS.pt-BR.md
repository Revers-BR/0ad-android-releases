**[English](CONTROLS.md)** | Português (Brasil)

# Controles de toque

Guia dos controles de toque do 0 A.D. para Android.

## Gestos básicos

| Gesto | Ação | Equivalente no PC |
|---|---|---|
| 1 dedo — toque | Selecionar unidade, clicar na UI | Clique esquerdo |
| 1 dedo — pressionar e segurar | Mover, atacar, construir | Clique direito |
| 1 dedo — pressionar, segurar e arrastar | Define a direção da formação ao soltar | Clique direito + arrastar |
| 1 dedo — arrastar | Seleção por retângulo | Clique e arrastar |
| 1 dedo — arrastar na vertical, nos menus | Rolar listas (mapas, lobby, opções) | Roda do mouse |
| 2 dedos — arrastar | Mover a câmera | Setas do teclado |
| 2 dedos — pinçar | Zoom | Roda do mouse |
| 2 dedos — girar (torcer) | Rotacionar a câmera | Q / E |
| Botão Voltar do Android | Esc (menu do jogo, cancelar construção) | Esc |

## Seleção

- **Uma unidade:** toque nela.
- **Várias unidades:** arraste com 1 dedo; ao soltar, as unidades dentro do retângulo são selecionadas.
- **Adicionar à seleção:** use um botão **Shift** na tela (modo *segurar*) e selecione com a outra mão.
- **Por tipo ou ociosas:** use botões de teclado na tela com as teclas do jogo (por exemplo, `.` para o próximo trabalhador ocioso, `I` para só ociosos).

## Câmera

- **Mover:** 2 dedos, arrastar.
- **Zoom:** 2 dedos, pinçar. Os limites vêm de `view.zoom.min` e `view.zoom.max`.
- **Rotação:** 2 dedos, girar como se torcesse um parafuso. Só começa depois de passar uma pequena zona morta, para não girar sem querer ao pinçar ou arrastar. Se o sentido parecer invertido, use `touch.rotateinvert = true`.
- **Reiniciar a rotação:** botão de teclado na tela com a tecla `R`.
- **Ir ao último ataque:** botão com a tecla `Space`.

O deslocamento por borda da tela fica desligado quando o toque está ativo, para a câmera não andar sozinha.

## Ações

- **Mover:** selecione e pressione e segure no destino; solte. Arraste antes de soltar para escolher a direção da formação.
- **Atacar:** selecione e pressione e segure sobre o inimigo.
- **Construir:** selecione o construtor, escolha o prédio no HUD e coloque em dois passos (veja *Colocar construções*).
- **Coletar recursos:** selecione o civil e pressione e segure sobre o recurso.

## Colocar construções

*(Disponível a partir da versão 0.28.0-android-7.)*

Um toque não coloca mais a construção na hora. Depois de escolher o prédio no HUD:

1. **Toque no chão** para pôr o contorno da construção (o fantasma) ali. Nada é construído ainda.
2. **Arraste o fantasma** com um dedo para movê-lo. Dá para pegar em qualquer parte do corpo dele, inclusive o telhado. Soltar não coloca.
3. **Gire:** mantenha um dedo sobre o fantasma e arraste um segundo dedo **para cima** (horário) ou **para baixo** (anti-horário) em qualquer lugar da tela. Cada passo gira 15°.
4. **Confirme:** toque num ponto livre, longe do fantasma. A construção é colocada **onde o fantasma está**, não onde você tocou.

Toques em botões e painéis funcionam como sempre, então você ainda pode escolher outro prédio ou cancelar (pressionar e segurar, ou o botão Voltar do Android). Ajustes avançados no `user.cfg`: `touch.ghostgrabradius` (área de pegar nos lados e embaixo, padrão 160 px), `touch.ghostgrabup` (em cima, padrão 380 px) e `touch.ghostrotatestep` (pixels por passo de 15°, padrão 40).

## Interface (HUD)

- **Produzir unidades:** selecione um prédio e toque no botão da unidade. Para produzir em lote, segure um botão **Shift** na tela e toque na unidade.
- **Tecnologias:** selecione o prédio, abra a aba e toque na tecnologia.
- **Menus:** arraste na vertical para rolar listas.
- **Chat:** ao tocar no campo de texto, o teclado do Android aparece.

## Botões de teclado na tela

Os botões de teclado são **nativos do app**, não um mod. Eles enviam as teclas do mesmo jeito que um teclado físico, então funcionam em partidas online com jogadores de PC, sem nenhum mod. Aparecem **só durante a partida**, nunca nos menus.

### Abrir o editor

Durante uma partida, toque no ícone de três linhas na borda esquerda. Ele abre os **Ajustes**, com **Gráficos…** (o monitor de desempenho, veja o README) e **Botões de toque…**. O menu de botões de toque tem:

- **Adicionar botão**
- **Editar layout** (mover, redimensionar, editar)
- **Mostrar/ocultar botões**
- **Remover todos**

### Criar e editar um botão

Para cada botão você escolhe:

| Campo | Opções |
|---|---|
| Tecla | Letras, números, F1–F12, Shift/Ctrl/Alt, setas, Espaço, Enter, Esc, Tab, Delete, Home/End, PgUp/PgDn, pontuação, teclado numérico |
| Nome (apelido) | Texto exibido no botão (por exemplo, "Ocioso" no lugar de "."). |
| Formato | Quadrado, retângulo ou círculo |
| Modo | **Segurar** (a tecla fica pressionada enquanto o dedo está no botão) ou **Alternar** (toque liga, toque desliga) |

No modo de edição, arraste um botão para movê-lo, arraste o canto amarelo para redimensioná-lo e toque nele para editar. **Concluir** sai da edição.

Você pode apertar vários botões ao mesmo tempo, e tocar fora dos botões continua controlando o jogo normalmente. Cada tecla fica pressionada por pelo menos 80 ms, para o jogo não perder um toque rápido.

### Exemplos de uso

| Botão | Tecla | Modo | Para quê |
|---|---|---|---|
| Lote | Shift | Segurar | Treinar unidades em lote; adicionar à seleção; enfileirar ordens |
| Ociosos | `.` | Segurar | Selecionar o próximo trabalhador ocioso |
| Ctrl | Ctrl | Alternar | Atacar em movimento; gravar grupos de controle com 1–9 |
| Grupos | `1`…`9` | Segurar | Selecionar um grupo de controle |
| Recentrar | R | Segurar | Reiniciar a rotação da câmera |
| Ataque | F | Segurar | Forçar ataque |
| Pausa | Pause | Segurar | Pausar o jogo |

### Onde ficam salvos

O layout é gravado em `/sdcard/0ad/appdata/config/touchkeys.json`. Você pode fazer backup ou copiar o arquivo para outro aparelho. Para voltar ao início, use **Remover todos** ou apague o arquivo.

## Configurações relevantes

Opções de toque em `/sdcard/0ad/appdata/config/user.cfg`:

| Config | Padrão | Descrição |
|---|---|---|
| touch.dragthreshold | 40 | Distância mínima (em pixels) para considerar um gesto como arrasto |
| touch.onefingerpan | false | Se true, 1 dedo arrasta a câmera em vez de selecionar |
| touch.rotate | true | Liga a rotação da câmera com dois dedos |
| touch.rotatethreshold | 8 | Zona morta do giro, em graus |
| touch.rotateinvert | false | Inverte o sentido da rotação |
| touch.longpresstime | 0.6 | Tempo (segundos) para o toque longo virar clique direito |
| touch.menuscroll | true | Rolar listas dos menus arrastando |
| touch.menuscrollstep | 30 | Pixels de arrasto por passo de rolagem |
| gui.scale | 1.5 | Escala da interface (aumentar para telas pequenas) |

> Os padrões acima refletem a versão atual. Se algum valor divergir no seu `default.cfg`, vale o do arquivo.

## Limitações conhecidas

- Sem suporte a gamepad (planejado).
- Teclado físico: as teclas funcionam, mas não há mapeamento próprio de atalhos.
- Editor de cenário indisponível (veja TROUBLESHOOTING.pt-BR.md).
- Multiplayer online: a conexão ao lobby funciona; criar e entrar em partidas pelo lobby ainda não foi testado.

## Feedback

Encontrou algo confuso ou faltando? Abra uma issue em
https://github.com/SEU_USUARIO/0ad-android-releases/issues
