**[English](README.md)** | Português (Brasil)

# 0 A.D. para Android ARM64 — Releases

Este repositório distribui **builds não-oficiais do 0 A.D. 0.28.0 para Android ARM64** e a documentação para a versão móvel.

> **Aviso:** este é um **port não-oficial**. O 0 A.D. é desenvolvido pela Wildfire Games e pela comunidade. Este projeto **não altera o código-fonte original nem os dados do jogo** — apenas o adapta para rodar em Android ARM64. Os recursos para toque (botões de teclado na tela, gestos) são nativos do app e não são mods, então funcionam em partidas online com jogadores de PC.

---

## 📥 Download

Os APKs estão disponíveis na aba [**Releases**](../../releases) deste repositório.

| Versão | Data | Tamanho | Novidades |
|---|---|---|---|
| 0.28.0-android-7 | 2026-12-22 | ~35 MB | Gerenciador com abas Dados e Gráficos, botão Iniciar, monitor de desempenho, colocação de construções em dois passos |
| 0.28.0-android-6 | 2026-12-21 | ~35 MB | Diálogo de gráficos, driver Vulkan customizado automático, menu Ajustes |
| 0.28.0-android-5 | 2026-12-21 | ~35 MB | Correções: download de mods, gráfico Vulkan e volta do segundo plano |
| 0.28.0-android-4 | 2026-12-19 | ~33 MB | Download dos dados pelo app, botões de teclado configuráveis, rotação com dois dedos, modelos `.dae` |
| 0.28.0-android-3 | 2026-11-14 | ~32 MB | Conexão ao lobby multiplayer online |
| 0.28.0-android-2 | 2026-11-05 | ~32 MB | Suporte a drivers Vulkan customizados |
| 0.28.0-android-1 | 2026-10-15 | ~32 MB | Primeira release pública |

**Requisitos:**
- Android 5.0+ (API 21+) com ARM64 (arm64-v8a)
- 6 GB de RAM recomendado
- ~4 GB de espaço livre para os dados do jogo
- GPU com OpenGL ES 2.0+
- Testado em: POCO F3 (Adreno 650)

---

## 🎥 Vídeos de teste

Testes de jogabilidade e demonstrações do port em execução no dispositivo real podem ser vistos no perfil do autor:

- [**reddit.com/user/Revers1987**](https://www.reddit.com/user/Revers1987/)

---

## 🚀 Instalação rápida

### 1. Instalar o APK

    adb install -r 0ad-release.apk

Ou copie o `.apk` para o device e abra.

### 2. Conceder permissão de armazenamento

No **Android 11+**, o app **precisa** de permissão total de armazenamento. Na primeira abertura, o app leva você à tela de permissão do Android; ou faça manualmente:

**Configurações → Apps → 0 A.D. → Permissões → Arquivos e mídia → Permitir gerenciamento de todos os arquivos**

Ou via ADB:

    adb shell appops set com.sabino.play0ad MANAGE_EXTERNAL_STORAGE allow

> ⚠️ **Sem essa permissão, o app não consegue acessar os dados do jogo.**

### 3. Dados do jogo

Os dados do 0 A.D. **não estão incluídos no APK**. Ao abrir o app sem os dados, uma tela oferece duas opções:

- **Baixar dados oficiais** — cerca de **1,3 GB** baixados do site oficial do 0 A.D., com velocidade e tempo restante. Os arquivos oficiais não são modificados. **Mantenha o app aberto nesta tela durante o download:** se você sair do app ou mudar de tela, o download é cancelado e recomeça do zero.
- **Usar uma pasta de jogo existente** — escolha a pasta que contém `mods/public/public.zip` (por exemplo, uma instalação que você já tinha). Ela é usada **no lugar, sem copiar nada**.

O app também cuida do arquivo `config/default.cfg`. Quem preferir pode copiar os dados à mão; veja [`docs/INSTALL.pt-BR.md`](docs/INSTALL.pt-BR.md).

### 4. Abrir o jogo

Toque no ícone **0 A.D.** na tela inicial.

---

## 🎮 Controles de toque

| Gesto | Ação |
|---|---|
| 1 dedo — toque | Selecionar unidades |
| 1 dedo — pressionar e segurar | Clique direito (mover, atacar). A ordem sai ao soltar; arrastar antes de soltar define a direção da formação |
| 1 dedo — arrastar | Seleção por retângulo |
| 1 dedo — arrastar na vertical, nos menus | Rolar listas (mapas, lobby, opções) |
| 2 dedos — arrastar | Mover câmera |
| 2 dedos — pinçar | Zoom |
| 2 dedos — girar (torcer) | Rotacionar a câmera |
| Botão Voltar do Android | Esc (abre o menu do jogo, cancela construção) |

### Botões de teclado na tela

Durante uma partida, um ícone de três linhas na borda esquerda abre os **Ajustes**; **Botões de toque…** abre o editor de botões. Você escolhe uma tecla do teclado, dá um **nome** a ela (por exemplo, "Mover para cima" em vez de "W"), define o **formato** (quadrado, retângulo ou círculo) e o **modo**:

- **Segurar** — a tecla fica pressionada enquanto o dedo está no botão.
- **Alternar** — um toque liga, outro desliga.

Os botões podem ser movidos e redimensionados, e só aparecem durante a partida, nunca nos menus. Um botão **Shift** (modo segurar ou alternar) permite, por exemplo, treinar unidades em lote ou adicionar à seleção. Mais detalhes em [`docs/CONTROLS.pt-BR.md`](docs/CONTROLS.pt-BR.md).

---

## 🧩 Mods, editor de cenário e mapas

- **Mods:** o mod `quickbar` foi removido, porque os botões de teclado nativos o substituem. Você pode instalar ou criar outros mods; veja [`mods/README.pt-BR.md`](mods/README.pt-BR.md). Numa partida online, todos os jogadores precisam ter os mesmos mods.
- **Modelos 3D `.dae` (Collada):** suportados a partir da versão 0.28.0-android-4.
- **Editor de cenário:** **não está disponível** no Android. O editor do 0 A.D. (Atlas) é um programa de computador e não tem versão para Android. O botão do menu continua aparecendo e mostra um aviso. Crie mapas no PC e copie os arquivos para o aparelho (`/sdcard/0ad/appdata/data/mods/user/maps/scenarios/`).

---

## 🖥️ Gráficos: OpenGL ES, Vulkan e drivers customizados

Ao abrir o app aparece um **gerenciador** com duas abas e o botão **Iniciar jogo**.

### Botão Iniciar jogo

- **Iniciar jogo** começa a partida. Só fica habilitado quando os dados do jogo estão instalados.
- Com os dados já instalados, o botão faz uma contagem de **10 segundos** e inicia sozinho. **Toque na tela, troque de aba ou saia do app** e a contagem é cancelada; depois inicie quando quiser.
- Depois de baixar ou importar os dados o jogo **não** inicia sozinho, para você conferir os gráficos antes.

### Aba Dados

Mostra se os dados do jogo estão instalados (e a versão). Se estiverem, o botão de download some e o botão de pasta passa a dizer **Usar outra pasta**. Se não estiverem, oferece baixar ou escolher uma pasta existente (veja *Dados do jogo* acima).

### Aba Gráficos

Na primeira vez que você abre, o app testa o aparelho e mostra **Atual:** com o que está em uso. Opções:

- **OpenGL ES (recomendado).** Funciona em todos os aparelhos.
- **Vulkan (driver do sistema).** O app informa a GPU, a versão do Vulkan e qualquer limitação. Por exemplo, alguns drivers Adreno não suportam texturas comprimidas; o jogo contorna isso, mas usa mais memória e o Android pode fechá-lo em aparelhos com pouca RAM.
- **Vulkan com driver customizado** (GPUs Adreno, Android 10 ou mais), como o **Turnip**. Use **Trocar driver** para selecionar o arquivo, seja a biblioteca `.so` ou o pacote `.zip`. O app confere se é um driver Vulkan arm64 válido e configura tudo automaticamente; nada para editar à mão. O nome do driver salvo aparece na tela, e **Remover** apaga o driver. Só um driver é guardado por vez.
- **Verificar de novo** repete o teste de compatibilidade.

A opção escolhida fica destacada com um ✓ verde. Depois de escolher um driver o app avisa: se o jogo falhar com ele, o app volta para o OpenGL ES na próxima abertura (o driver continua salvo).

O suporte a drivers customizados ainda está em fase de testes. A compatibilidade varia por GPU e por build do driver; se um driver fizer o jogo fechar, tente outro build.

Para mudar os gráficos depois, feche o jogo e abra o app de novo: o gerenciador aparece com a aba Gráficos.

### Monitor de desempenho

Durante a partida, toque no ícone de três linhas na borda esquerda e depois em **Ajustes → Gráficos…**. Lá você pode ligar um **monitor na tela**, parecido com o do Steam Deck, e escolher:

- **O que mostrar:** API gráfica em uso, RAM do jogo, RAM do sistema, CPU, GPU, temperaturas (bateria, CPU, GPU) e estado térmico. Toque numa linha para mostrar ou ocultar; os valores atuais aparecem ao vivo.
- **Opacidade:** 25%, 50%, 75% ou 100%.
- **Posição:** qualquer um dos seis pontos (cantos e centro, em cima e embaixo).
- **Tamanho:** pequeno, médio ou grande.

O monitor não intercepta toques, então você continua jogando por baixo dele. Vem desligado por padrão.

Observações: o valor da CPU é o uso do jogo medido em núcleos, então pode passar de 100% (por exemplo, 120% é um pouco mais de um núcleo ocupado). Nem todo aparelho deixa os apps lerem todos os valores; se o sistema não informar um deles, aparece como indisponível.

---

## 📚 Documentação

- [`docs/INSTALL.pt-BR.md`](docs/INSTALL.pt-BR.md) — instalação completa
- [`docs/CONTROLS.pt-BR.md`](docs/CONTROLS.pt-BR.md) — controles de toque e botões na tela
- [`docs/TROUBLESHOOTING.pt-BR.md`](docs/TROUBLESHOOTING.pt-BR.md) — problemas comuns
- [`docs/REPORTING.pt-BR.md`](docs/REPORTING.pt-BR.md) — como reportar um problema
- [`CHANGELOG.pt-BR.md`](CHANGELOG.pt-BR.md) — histórico de versões

## Licença

O 0 A.D. é distribuído sob a licença **GPL v2 ou posterior**. Veja [`LICENSE.txt`](LICENSE.txt). A arte da tela de dados do app é © Wildfire Games, sob CC BY-SA 3.0.
