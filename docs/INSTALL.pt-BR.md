**[English](INSTALL.md)** | Português (Brasil)

# Instalacao - 0 A.D. para Android

Guia completo de instalacao do port Android ARM64.

## Pre-requisitos

- Dispositivo Android ARM64 (arm64-v8a)
- Android 5.0+ (API 21+)
- 6 GB de RAM recomendado
- ~4 GB de espaco livre para os dados do jogo (download de ~1,3 GB, dados extraídos e cache)
- GPU com OpenGL ES 2.0+
- Cabo USB (para instalacao via ADB) ou gerenciador de arquivos no device
- (Android 11+) Permissao de armazenamento total obrigatoria

## Passo 1 - Baixar o APK

Baixe o APK mais recente na aba Releases deste repositorio.

Verifique o tamanho esperado:

- Tamanho esperado: ~30 MB
- Se estiver muito diferente, o download pode estar corrompido

## Passo 2 - Instalar o APK

### Opcao A - Via ADB (recomendado)

    adb install -r 0ad-release.apk

### Opcao B - Manualmente no device

1. Copie o .apk para o device (via USB, Bluetooth, ou download direto)
2. Abra o gerenciador de arquivos
3. Toque no .apk
4. Se pedir, permita instalar de fontes desconhecidas

## Passo 3 - Conceder permissao de armazenamento

Isto e obrigatorio no Android 11+.

O 0 A.D. precisa ler os dados do jogo em /sdcard/0ad/, que fica fora
do sandbox do app. Sem permissao total, o jogo crasha ao iniciar.

### Como conceder

Opcao A - Manualmente:

1. Configuracoes do Android
2. Apps -> 0 A.D.
3. Permissoes -> Arquivos e midia
4. Selecione Permitir gerenciamento de todos os arquivos

Opcao B - Via ADB:

    adb shell appops set com.sabino.play0ad MANAGE_EXTERNAL_STORAGE allow

### Verificar se foi concedida

    adb shell dumpsys package com.sabino.play0ad | grep MANAGE_EXTERNAL_STORAGE

Esperado: granted=true

## Passo 4 - Dados do jogo

O APK não inclui os dados do jogo (texturas, sons, modelos). Na primeira
abertura, sem dados instalados, o app mostra uma tela com duas opções.

### Opção A - Baixar os dados oficiais (recomendado)

Toque em **Baixar dados**. O app baixa cerca de **1,3 GB** do site oficial
do 0 A.D. e extrai só o necessário (`public.zip`, `mod.zip` e
`default.cfg`) em `/sdcard/0ad/data`. Os arquivos oficiais não são
modificados.

A tela mostra a velocidade e o tempo restante.

> **Mantenha o app aberto nesta tela.** Se você fechar o app ou mudar de
> tela, o download é cancelado e recomeça do zero.

Prefira Wi-Fi e deixe a tela ligada.

### Opção B - Usar uma pasta de jogo que você já tem

Toque em **Usar uma pasta existente** e escolha a pasta que contém
`mods/public/public.zip` (e `mods/mod/mod.zip`). O app a usa **no lugar,
sem copiar nada**. Serve para uma instalação que você já tinha no
aparelho, inclusive no cartão SD. O app procura os arquivos até alguns
níveis de subpasta.

Se a pasta estiver num local que o app não consegue usar diretamente, ele
copia os arquivos para `/sdcard/0ad/data` (leva mais tempo e espaço).

### Opção C - Copiar à mão (avançado)

Se preferir, copie os dados por ADB. Obtenha-os do pacote oficial:

    wget https://releases.wildfiregames.com/0ad-0.28.0-unix-data.tar.xz
    tar -xJf 0ad-0.28.0-unix-data.tar.xz

Você precisa de:

    0ad-0.28.0/binaries/data/mods/public/public.zip
    0ad-0.28.0/binaries/data/mods/public/mod.json
    0ad-0.28.0/binaries/data/mods/mod/mod.zip

Estrutura necessária no device:

    /sdcard/0ad/
    |-- data/
        |-- mods/
            |-- mod/
                |-- mod.zip
            |-- public/
                |-- public.zip
                |-- mod.json
    |-- appdata/          (criado automaticamente)

Comandos:

    adb shell mkdir -p /sdcard/0ad/data/mods/public
    adb shell mkdir -p /sdcard/0ad/data/mods/mod
    adb push public.zip /sdcard/0ad/data/mods/public/
    adb push mod.zip    /sdcard/0ad/data/mods/mod/

O arquivo `config/default.cfg` **não precisa** ser copiado: o app o coloca
sozinho quando falta.

Verificar:

    adb shell ls -la /sdcard/0ad/data/mods/public/
    adb shell ls -la /sdcard/0ad/data/mods/mod/

## Passo 5 - Mods (opcional)

O app não precisa de mods para ter controles de toque: os botões de
teclado na tela são nativos (veja CONTROLS.pt-BR.md). Se quiser instalar um mod
de terceiros, veja [`../mods/README.pt-BR.md`](../mods/README.pt-BR.md).

Numa partida online, todos os jogadores precisam ter os mesmos mods.

## Passo 6 - Abrir o jogo

Toque no icone 0 A.D. na tela inicial do Android.

Primeira execucao: pode demorar 30-60 segundos (carregamento de
shaders, cache).

Esperado: voce ve o menu principal do 0 A.D.

## Problemas comuns

| Sintoma | Causa provavel | Solucao |
|---|---|---|
| App fecha ao abrir | Falta MANAGE_EXTERNAL_STORAGE | Ver Passo 3 |
| INSTALL_FAILED_INVALID_APK | APK corrompido | Baixe o APK novamente |
| Tela preta | Dados do jogo faltando | Ver Passo 4 |
| Download recomeça do zero | O app foi fechado ou saiu da tela | Manter o app aberto durante o download |
| "Pasta inválida" ao escolher a pasta | A pasta não contém `mods/public/public.zip` | Escolher a pasta que contém `mods/` |
| Sem audio | Configuracao de audio | Ver TROUBLESHOOTING |
| Crash ao selecionar unidade | Bug do port | Reportar com logs |

Mais problemas em TROUBLESHOOTING.pt-BR.md

## Desinstalar

    adb uninstall com.sabino.play0ad

Nota: os dados em /sdcard/0ad/ nao sao removidos. Se quiser limpar
tudo:

    adb shell rm -rf /sdcard/0ad/

## Proximos passos

Depois de instalar e rodar o jogo:

- Veja CONTROLS.pt-BR.md para aprender os controles de toque
- Veja TROUBLESHOOTING.pt-BR.md se algo der errado
- Configure seus botões de teclado na tela (CONTROLS.pt-BR.md)
- Para mods de terceiros, veja ../mods/README.pt-BR.md
