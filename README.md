# mobile_m3 — Projeto NativeScript (M3)

Este repositório contém o material do Trabalho M3 sobre frameworks para desenvolvimento mobile, incluindo um projeto de exemplo em NativeScript na pasta `native`.

## Estrutura

- `native/` — projeto NativeScript pronto para execução e captura de telas
- `modules/` — arquivos de slides e material auxiliar

## Requisitos (ambiente)

- Node.js 20.x (recomendado usar `nvm`)
- npm (vem com Node)
- Java JDK 11 ou 17
- Android SDK (com `platform-tools`, `build-tools` e `cmdline-tools`)
- Android emulator ou dispositivo físico conectado

## Configuração rápida (Linux)

1. Instale `nvm` e Node 20 (opcional, mas recomendado):

```bash
# instalar nvm (se não tiver)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"

# instalar Node 20 e usar
nvm install 20
nvm use 20
```

2. Instale o JDK (exemplo usando apt):

```bash
sudo apt update
sudo apt install -y openjdk-17-jdk
```

3. Configure variáveis de ambiente (adicione ao `~/.bashrc`):

```bash
export JAVA_HOME="/usr/lib/jvm/java-17-openjdk-amd64"
export ANDROID_SDK_ROOT="$HOME/Android/Sdk"
export PATH="$PATH:$ANDROID_SDK_ROOT/platform-tools:$ANDROID_SDK_ROOT/cmdline-tools/latest/bin"
```

4. Instale ferramentas do Android SDK (com `sdkmanager`):

```bash
# abrir o sdkmanager
sdkmanager --install "platform-tools" "platforms;android-33" "build-tools;33.0.2" "cmdline-tools;latest"
```

5. Instale dependências do projeto `native`:

```bash
cd native
npm install
```

## Executar no Android

Com um emulador configurado ou um dispositivo conectado:

```bash
# no diretório native
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
nvm use 20
npx nativescript run android --no-watch
```

Se preferir, você pode iniciar o emulador pelo Android Studio antes de executar o comando.

## Observações

- Se o comando `npx nativescript run android` pedir para configurar relatórios de uso, responda `n` para pular.
- No Windows os caminhos e comandos para instalação do JDK/SDK são diferentes; usar Android Studio para facilitar.

## Capturas de tela

- Abra `native/app/home/home-page.xml` no VS Code e capture a tela do editor + terminal mostrando `npx nativescript run android`.

---

Se precisar, posso gerar um arquivo ZIP contendo a pasta `mobile` (sem `node_modules`) para você baixar e clonar no outro PC, ou posso tentar subir diretamente no repositório remoto (necessitará de credenciais).# Mobile M3 — Projeto NativeScript (Módulo para apresentação)

Este repositório contém o material do Trabalho M3: exemplos em NativeScript.

Estrutura relevante

- `native/` — projeto NativeScript gerado e personalizado com exemplos acadêmicos.
- `modules/` — arquivos auxiliares de slides (MD) e textos para apresentação.

Pré-requisitos (no PC de destino)

- Node.js 20.x (recomendado) e `npm`.
- Java Development Kit (JDK) 11 ou 17.
- Android SDK (com `platform-tools` e `cmdline-tools`).
- Android emulator ou dispositivo físico com depuração USB.
- Git instalado.

Instalação e configuração

1. Clone o repositório:

```bash
git clone https://github.com/LuisRibeiro5/mobile_m3.git
cd mobile_m3/native
```

2. Instale o Node 20 (recomendado usando `nvm`):

```bash
# instalar nvm (se não tiver)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
nvm install 20
nvm use 20
```

3. Instale dependências do projeto:

```bash
npm install
```

4. Configure variáveis de ambiente (adicione a `~/.bashrc` ou `~/.profile`):

```bash
# Exemplo (ajuste os caminhos conforme seu SDK instalado)
export JAVA_HOME="/usr/lib/jvm/java-11-openjdk-amd64"
export ANDROID_SDK_ROOT="$HOME/Android/Sdk"
export PATH="$PATH:$ANDROID_SDK_ROOT/platform-tools:$ANDROID_SDK_ROOT/cmdline-tools/latest/bin"
```

5. Instale e configure um emulador Android via Android Studio, ou conecte um dispositivo físico com ADB habilitado.

6. Verifique o ambiente NativeScript:

```bash
npx nativescript doctor android
```

7. Execute o app (na pasta `native`):

```bash
npx nativescript run android --no-watch
```

Observações

- Se o comando `npx nativescript run android` falhar por não encontrar o CLI, use `npx nativescript --version` para validar que o pacote `nativescript` está disponível.
- Caso não queira instalar o Android SDK localmente, rode a parte visual (prints) e insira as imagens no `slides-etapa5.md`.

Commit e push

Este repositório já pode ser empurrado para o GitHub. Você precisará de credenciais (nome de usuário/senha ou token de acesso pessoal) configuradas no Git ou via `gh`.

```bash
# dentro da pasta do repositório clonado
git add .
git commit -m "Adiciona projeto NativeScript e slides de exemplo"
git push origin main
```

Se ocorrer erro de permissão, crie um Personal Access Token no GitHub e use:

```bash
git remote set-url origin https://<TOKEN>@github.com/LuisRibeiro5/mobile_m3.git
git push origin main
```

---

Se quiser, eu posso preparar um arquivo `.zip` com o conteúdo (excluindo `node_modules`) para você transferir ao outro PC, e posso tentar fazer o `git push` daqui (vou precisar que você autorize com token ou fornecer instruções de acesso).