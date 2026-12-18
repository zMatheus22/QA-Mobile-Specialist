# Maestro em pipeline (CI/CD)

Antes de criar ou alterar uma pipeline, leia a que o projeto já tem (`.github/workflows/`, `azure-pipelines.yml`, `.gitlab-ci.yml`, `bitrise.yml`, `Jenkinsfile`...) e o script local de execução. **A pipeline deve rodar o mesmo comando que roda localmente**, para que um resultado reproduza no outro.

A documentação oficial do Maestro cobre CI principalmente com o Maestro Cloud (`maestro cloud`), que é **proibido sem autorização** nesta skill. Os passos abaixo para emulador local combinam o que o Maestro documenta (instalação, variáveis, relatórios) com práticas comuns de Android; adapte ao provedor de CI.

## Passos de um job Android com emulador
1. **Java e Maestro.** Instale e **fixe a versão** do Maestro para a pipeline não mudar sozinha:
   ```bash
   export MAESTRO_VERSION=2.13.0   # versão validada no projeto; sem a variável, instala a mais recente
   curl -Ls "https://get.maestro.mobile.dev" | bash
   export PATH="$PATH:$HOME/.maestro/bin"
   ```
2. **Emulador.** Crie/inicie um AVD sem janela (`emulator -avd <nome> -no-window -no-audio -no-boot-anim -no-snapshot`) num agente com aceleração de hardware (KVM no Linux). Espere o boot de verdade:
   ```bash
   adb wait-for-device
   until [ "$(adb shell getprop sys.boot_completed | tr -d '\r')" = "1" ]; do sleep 5; done
   ```
3. **Animações desligadas** (prática Android, deixa a UI mais estável):
   ```bash
   adb shell settings put global window_animation_scale 0
   adb shell settings put global transition_animation_scale 0
   adb shell settings put global animator_duration_scale 0
   ```
4. **App:** `adb install -r <caminho-do-apk>` (artefato do build do app, não um APK antigo versionado).
5. **Variáveis do Maestro:**
   - `MAESTRO_DRIVER_STARTUP_TIMEOUT=180000` (ms): o padrão de 15 s costuma estourar em emulador de CI recém-iniciado.
   - `MAESTRO_CLI_NO_ANALYTICS=true` e `MAESTRO_DISABLE_UPDATE_CHECK=true`.
   - Segredos (credenciais de teste) vêm das variáveis secretas do provedor e chegam aos flows com `-e CHAVE="$CHAVE"`. Nunca faça `echo` deles.
6. **Execução** com relatório e artefatos em caminho fixo:
   ```bash
   mkdir -p build/maestro                      # o Maestro não cria a pasta do --output
   maestro test <pasta-da-suite> \
     --format junit --output build/maestro/report.xml \
     --debug-output build/maestro/artifacts --flatten-debug-output \
     --include-tags=smoke \
     -e TEST_USER_EMAIL="$TEST_USER_EMAIL" -e TEST_USER_PASSWORD="$TEST_USER_PASSWORD"
   ```
   O código de saída é diferente de zero se algum flow falhar: deixe o job falhar por ele.
7. **Publicação:** publique o `report.xml` como resultado de testes **sempre** (sucesso ou falha) e os artefatos (screenshots, logs, relatórios Markdown) **pelo menos na falha**. Os artefatos podem conter dados sensíveis (veja `execution-reporting.md` › Evidências são sensíveis): mascare antes de publicar e restrinja o acesso.
8. **Limpeza:** encerre o emulador (`adb emu kill`) no fim, mesmo com falha.

## Estratégia de suítes
- **Pull request:** `--include-tags=smoke` (rápida, cenários P1).
- **Noturna / antes de liberar versão:** suíte completa (`--exclude-tags=wip`).
- **Vários dispositivos:** `--shard-split N` divide os flows entre N emuladores; `--shard-all N` roda todos em cada um (cobertura de versões de Android).
- **Flaky:** não reexecute a suíte inteira automaticamente para "ficar verde". Marque o teste como `wip`, investigue e corrija a causa.

## Passos não bloqueantes úteis
Antes da execução: `maestro check-syntax` nos arquivos alterados e, se o projeto tiver, validação da documentação dos testes e testes do gerador de relatórios. Eles pegam erros em segundos, antes de gastar minutos com emulador.

## iOS
Requer agente macOS com Xcode e simulador iniciado (`xcrun simctl boot <device>`), app `.app` de simulador instalado com `xcrun simctl install booted <app>`. O padrão de `MAESTRO_DRIVER_STARTUP_TIMEOUT` no iOS é 120000 ms.
