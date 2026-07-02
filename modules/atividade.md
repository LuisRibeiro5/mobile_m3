# Apresentação — Etapa 5
## Processo de Edição, Compilação e Execução no NativeScript

Este material foi organizado em slides para facilitar a apresentação e a conversão para PDF.

---

# Slide 1 — Introdução

## Processo de desenvolvimento no NativeScript

O NativeScript é uma tecnologia usada para criar aplicativos móveis com base em linguagens web, como JavaScript ou TypeScript, mas com geração de interfaces nativas para Android e iOS.

### Ponto principal
- O desenvolvimento acontece em etapas bem definidas.
- O código é editado em uma IDE.
- A ferramenta de linha de comando compila o projeto.
- O aplicativo pode ser executado em emulador ou celular.

### Referência visual
- Print de uma IDE, como Visual Studio Code, com projeto aberto.
- Imagem de um terminal com a CLI do NativeScript.

---

# Slide 2 — Fluxo geral do processo

## Como funciona o ciclo

O fluxo de desenvolvimento pode ser resumido assim:

1. Editar o código
2. Compilar o projeto
3. Gerar o aplicativo
4. Executar no emulador ou dispositivo

```text
Editar código → Compilar → Gerar app → Executar
```

### Explicação
Esse processo permite testar a aplicação rapidamente, pois qualquer alteração no código pode ser recompilada e visualizada de forma prática.

### Referência visual
- Fluxograma simples com setas mostrando o caminho do desenvolvimento.

---

# Slide 3 — Edição do código

## Etapa 1: escrever a aplicação

Na etapa de edição, o desenvolvedor cria a interface e define a lógica do aplicativo em uma IDE, como Visual Studio Code.

### Tecnologias normalmente usadas
- JavaScript ou TypeScript
- XML para estruturar a interface
- CSS para estilizar os componentes

### Exemplo de código

```xml
<Page>
  <StackLayout>
    <Label text="Olá NativeScript!" />
  </StackLayout>
</Page>
```

### Observação
Esse código representa uma tela simples com um texto exibido para o usuário.

### Referência visual
- Print do VS Code com o código aberto.

---

# Slide 4 — Compilação do projeto

## Etapa 2: transformar o código em aplicativo

Depois de escrever o projeto, o desenvolvedor utiliza a CLI do NativeScript para compilar a aplicação.

### Comando comum

```bash
ns run android
```

### O que acontece durante a compilação
- O projeto é processado pela ferramenta de linha de comando.
- O código é convertido para uma estrutura executável.
- O aplicativo é gerado para o ambiente alvo.
- O processo pode instalar e abrir o app no emulador.

### Referência visual
- Print do terminal executando o comando.
- Tela mostrando mensagens como “Building project...” e “Successfully launched application”.

---

# Slide 5 — Execução do aplicativo

## Etapa 3: rodar o app

Após a compilação, o aplicativo pode ser aberto em um emulador Android ou em um dispositivo físico conectado ao computador.

### Resultado esperado
O usuário visualiza a interface criada no código, como por exemplo:

```text
Olá NativeScript!
[ Clique aqui ]
```

### Importância dessa etapa
- Permite verificar se a interface está correta.
- Facilita a identificação de erros.
- Ajuda a testar o app de forma mais rápida.

### Referência visual
- Print ou imagem do aplicativo aberto no emulador.

---

# Slide 6 — Exemplo prático de execução

## Demonstração simples

Um exemplo básico pode mostrar uma tela com um texto e um botão. O fluxo é o mesmo: editar, compilar e executar.

### Exemplo de código

```xml
<Page>
  <StackLayout>
    <Label text="Bem-vindo ao NativeScript" />
    <Button text="Clique aqui" />
  </StackLayout>
</Page>
```

### Ideia de apresentação
Ao executar o app, o usuário vê a tela com o texto e o botão na interface nativa.

### Referência visual
- Imagem da tela do aplicativo em execução.

---

# Slide 7 — Conclusão

## Resumo do processo

O ciclo de desenvolvimento no NativeScript é simples e organizado:

1. O desenvolvedor escreve o código na IDE.
2. A CLI compila e prepara o aplicativo.
3. O app é executado em emulador ou celular.
4. O processo pode ser repetido sempre que houver alterações.

### Frase final
> O NativeScript facilita a criação de aplicativos móveis ao unir uma lógica de desenvolvimento semelhante ao web com a geração de interfaces nativas.

---

# Observação para a apresentação

Para deixar os slides mais visuais, você pode incluir as seguintes referências:
- Logo do NativeScript
- Tela do Visual Studio Code com código aberto
- Terminal com o comando `ns run android`
- Emulador Android exibindo o aplicativo

**Tempo total:** aproximadamente **3 a 4 minutos**.