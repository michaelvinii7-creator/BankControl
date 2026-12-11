# Bank Control — compilação pelo celular

Este pacote contém o ZIP original do projeto e a configuração para compilar o APK na nuvem.

1. Extraia este pacote no celular.
2. Envie para a raiz do repositório GitHub o arquivo `BankControlAndroid_v1.zip` e a pasta `.github` (que contém `workflows/android.yml`).
3. Faça Commit changes.
4. Abra Actions > Build Bank Control APK > Run workflow.
5. Ao terminar com sucesso, abra a execução e baixe `BankControl-debug-apk` em Artifacts.

Se não conseguir enviar a pasta `.github`, crie manualmente o arquivo `.github/workflows/android.yml` e cole o conteúdo do arquivo `android.yml` incluído na pasta `.github/workflows`.

O APK ainda precisa ser compilado. É uma versão debug para testar, não uma versão publicada na Play Store.
