**[English](TROUBLESHOOTING.md)** | Português (Brasil)

# Problemas comuns

Solucoes para os problemas mais frequentes.

## Indice

1. App fecha ao abrir
2. Erro ao instalar o APK
3. Tela preta ou rosa
4. Sem audio
5. Jogo abre mas nao inicia partida
6. Mod nao carrega
7. Tela de dados, download e pasta existente
8. Modelos .dae e editor de cenario
9. Outros problemas

---

## 1. App fecha ao abrir

**Causa mais comum:** falta de permissao de armazenamento no Android 11+.

**Solucao:**

1. Abra **Configuracoes** do Android
2. Va em **Apps** -> **0 A.D.**
3. Toque em **Permissoes** -> **Arquivos e midia**
4. Selecione **Permitir gerenciamento de todos os arquivos**
5. Abra o jogo novamente

Se nao resolver, verifique se os dados do jogo estao instalados.
Veja INSTALL.pt-BR.md Passo 4.

---

## 2. Erro ao instalar o APK

**Sintoma:** aparece uma mensagem como app nao instalado ou APK invalido.

**Solucoes:**

1. **Desinstale** qualquer versao anterior do 0 A.D. e tente de novo
2. **Reinicie** o dispositivo e tente novamente
3. Verifique se ha **espaco livre** suficiente (pelo menos 1 GB)
4. Se o APK foi baixado pela internet, baixe novamente
5. Se o APK veio de outra fonte, verifique se e o arquivo correto

---

## 3. Tela preta ou rosa

**Causa mais comum:** dados do jogo faltando ou incompletos.

**Solucao:**

1. Verifique se public.zip e mod.zip estao instalados
2. Veja INSTALL.pt-BR.md Passo 4 para instrucoes de instalacao
3. Se os dados estao instalados, tente limpar o cache do jogo:

   - Configuracoes -> Apps -> 0 A.D. -> Armazenamento
   - Toque em **Limpar cache**
   - Abra o jogo novamente

---

## 4. Sem audio

**Solucoes:**

1. Verifique se o **volume do dispositivo** esta alto
2. Verifique se o **modo silencioso** esta desligado
3. Verifique se outro app esta tocando audio (feche-o)
4. Reinicie o jogo

---

## 5. Jogo abre mas nao inicia partida

**Causa mais comum:** dados do jogo incompletos (mapas faltando).

**Solucao:**

1. Reinstale os dados do jogo (veja INSTALL.pt-BR.md Passo 4)
2. Verifique se ha **espaco livre** suficiente no dispositivo
3. Tente uma partida com configuracao menor (menos jogadores)

---

## 6. Mod nao carrega

O app nao inclui mods: os botoes de teclado na tela sao nativos. Se voce instalou um mod proprio ou de terceiros:

1. Verifique se o mod esta em /sdcard/0ad/data/mods/NOME_DO_MOD/
2. Verifique se o mod precisa ser **pasta extraida** (nao zip)
   - Mods precisam ser pasta com mod.json, nao arquivo .zip
3. Verifique se esta **habilitado** no user.cfg:

   mod.enabledmods = "mod public NOME_DO_MOD"

4. Reinicie o jogo completamente

5. Se tinha o antigo mod `quickbar`, remova-o do `mod.enabledmods`: ele foi substituido pelos botoes nativos. Um mod habilitado e ausente impede o jogo de iniciar.
6. Em partidas online, todos os jogadores precisam ter os mesmos mods.

Para mods de terceiros, consulte a documentacao do autor. Veja tambem mods/README.pt-BR.md.

---

## 7. Tela de dados, download e pasta existente

**O download recomeca do zero:** o download e cancelado se voce fecha o app ou muda de tela. Mantenha o app aberto e a tela ligada ate terminar.

**Download lento ou falha:** use Wi-Fi estavel e tenha ~4 GB livres. Tente de novo; um arquivo incompleto e descartado.

**"Pasta invalida":** escolha a pasta que contem `mods/public/public.zip` (e `mods/mod/mod.zip`). O app procura ate alguns niveis de subpasta.

**O app copiou tudo em vez de usar a pasta:** isso acontece quando a pasta fica num local que o app nao acessa diretamente. Use uma pasta no armazenamento interno ou no cartao SD, e conceda a permissao de gerenciar todos os arquivos (Passo 3 do INSTALL.pt-BR.md).

**Nao encontra `default.cfg`:** o app o coloca sozinho. Se ainda faltar, apague `/sdcard/0ad/data/config/` e reabra o app.

---

## 8. Modelos .dae e editor de cenario

**Modelos `.dae` (Collada) de mods:** sao suportados a partir da 0.28.0-android-4. Em versoes anteriores nao abrem. Se ainda falhar, envie o `mainlog.html` (veja REPORTING.pt-BR.md).

**Editor de cenario:** **nao esta disponivel** no Android. O editor do 0 A.D. (Atlas) e um programa de computador, sem versao para Android. O botao do menu continua aparecendo e mostra um aviso. Crie o mapa no PC e copie para `/sdcard/0ad/appdata/data/mods/user/maps/scenarios/`.

---

## 9. Outros problemas

Se nenhuma das solucoes acima resolveu, **reporte o problema**.

Veja REPORTING.pt-BR.md para instrucoes de como reportar.

**Ao reportar, inclua:**

- Modelo do dispositivo
- Versao do Android
- Descricao do problema
- Passos para reproduzir
- Logs (veja REPORTING.pt-BR.md)

---

## Aviso sobre escopo

Este projeto **nao suporta**:

- Bugs do jogo original (gameplay, balanceamento, IA)
- Mods de terceiros
- Configuracoes muito especificas de hardware

Para bugs do jogo original, reporte no forum oficial:
https://wildfiregames.com/forum/

Para mods de terceiros, contate o autor do mod.
