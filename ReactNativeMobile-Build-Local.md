# Guia: Gerando o APK Release Localmente

Este guia explica como compilar o aplicativo React Native / Expo localmente no seu computador para gerar um arquivo `.apk` autônomo, que não depende do terminal, do Metro Bundler ou do VS Code para funcionar no celular.

---

## Pré-requisitos

- Android SDK configurado na máquina;
- JDK instalado e configurado;
- código-fonte salvo e sem erros de execução;
- projeto Expo já funcionando em ambiente de desenvolvimento.

---

## Passo a passo

### 1. Limpar e atualizar os arquivos nativos

Execute este comando na raiz do projeto para sincronizar as dependências e regerar a pasta `android`:

```powershell
npx expo prebuild --clean
```

> Se o terminal perguntar se você deseja prosseguir com arquivos não commitados no Git, selecione `Yes`.

### 2. Compilar o APK Release

Acesse a pasta `android` e execute o script de montagem do Gradle:

```powershell
cd android
./gradlew assembleRelease
cd ..
```

> O primeiro build pode levar de 5 a 10 minutos para baixar os pacotes do Gradle e compilar os módulos nativos.

### 3. Localizar o arquivo final

Quando o processo terminar com a mensagem `BUILD SUCCESSFUL`, o arquivo `.apk` gerado estará disponível em:

```text
android\app\build\outputs\apk\release\app-release.apk
```

Basta copiar esse arquivo para o celular e realizar a instalação manual.

---

## Atalho no `package.json`

Para automatizar o processo com um único comando, adicione a seguinte linha na seção `scripts` do arquivo `package.json`:

```json
"scripts": {
  "build:android": "npx expo prebuild --clean && cd android && .\\gradlew assembleRelease && cd .."
}
```

Depois de salvar o arquivo, execute apenas:

```powershell
npm run build:android
```

---

## Links relacionados

- [Home](Home)
- [Configurações do VS Code](Configurações-vscode)
- [Git](Git)
- [Prebuild do React Native](Prebuild-ReactNativeMobile)

> Esse processo gera uma build nativa pronta para instalação em Android, sem depender do Metro ou do ambiente de desenvolvimento em execução.