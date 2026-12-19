**[English](README.md)** | Português (Brasil)

# Mods

Esta pasta não distribui mods no momento.

## O mod quickbar foi removido

Até a versão 0.28.0-android-3, este repositório trazia o mod `quickbar`, uma barra de atalhos para jogar sem teclado. A partir da **0.28.0-android-4**, o app tem **botões de teclado nativos e configuráveis** (veja [`../docs/CONTROLS.pt-BR.md`](../docs/CONTROLS.pt-BR.md)), que fazem o mesmo papel sem precisar de mod. Por isso o `quickbar` foi removido.

Quem ainda usa o `quickbar` deve apagar a pasta `quickbar` de `mods/` e tirar `quickbar` da linha `mod.enabledmods` do `user.cfg`:

```
mod.enabledmods = "mod public"
```

## Por que os botões nativos são melhores

Um mod muda os dados do jogo, e **numa partida online todos os jogadores precisam ter os mesmos mods**. Quem joga no PC teria que instalar um mod só para jogar com alguém no Android. Os botões nativos ficam no app, não alteram o jogo e funcionam com qualquer jogador.

## Instalar ou criar seu próprio mod

Mods de terceiros **não têm suporte oficial** deste projeto, mas podem ser usados. Modelos 3D em Collada (`.dae`) são suportados a partir da 0.28.0-android-4.

### 1. Copiar a pasta para o device

Copie a **pasta** do mod, não um arquivo `.zip`, para a pasta `mods/` dos dados do jogo. Se você usa os dados no local padrão:

```
adb push meu-mod/ /sdcard/0ad/data/mods/meu-mod/
```

Se você escolheu **usar uma pasta de jogo existente**, use a pasta `mods/` dela.

### 2. Verificar a estrutura

```
/sdcard/0ad/data/mods/meu-mod/mod.json   → OK
/sdcard/0ad/data/mods/meu-mod.zip        → ZIP, não carrega
```

### 3. Habilitar o mod

Edite `/sdcard/0ad/appdata/config/user.cfg` e adicione o mod no final da lista `mod.enabledmods`:

```
mod.enabledmods = "mod public meu-mod"
```

### 4. Reiniciar o jogo

Feche o app completamente e abra de novo.

## Partidas online

Os jogadores de uma partida online precisam ter **os mesmos mods, com a mesma versão**. Use mods apenas em partidas locais ou combine o mod com todos os participantes. Se não tiver certeza, deixe os mods desativados.

## Mapas próprios

Mapas não precisam de mod. Veja `docs/CONTROLS.pt-BR.md` e o `README.pt-BR.md` para saber onde colocar os arquivos de um mapa criado no PC.
