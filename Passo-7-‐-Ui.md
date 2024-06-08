[PR com as modificações](https://github.com/Pliniodev/LearningApiRequest/pull/6)

Vamos começar a criar nossa tela. Ela será simples por enquanto, apenas vamos exibir uma imagem randômica de um cachorro.

Lembrando, faça o checkout pra sua master, atualize sua master (pull) crie a branch... você já sabe. Nos próximos passos isso não será mais lembrado :).

### Antes de tudo vamos fazer alguns ajustes no código (Pra entender melhor veja as alterações)

1. Na interface DogsGateway remova a primeira barra (/) do endpoint.
2. No `viewModelModule` altere o tipo de injeção de `single` para `viewModel`.
3. No arquivo Manifest do módulo app adicione a linha abaixo. Isso permite que o app tenha acesso a internet.
 
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

### Agora podemos continuar!

Nesse passo nosso objetivo é chegar a esse resultado. Exibir uma imagem de um cachorro, através da url que recebemos da api.
A cada vez que o app abrir o app irá exibir uma imagem diferente pq a api tráz uma url randômica.

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/c3c73b5b-9e78-4457-ac75-47a77843dfd5)


Pra isso vamos precisar adicionar a biblioteca coil (adicionaremos duas referências da mesma lib pq ela está separada em partes) [veja a documentação](https://coil-kt.github.io/coil/compose/) pra mais informações sobre a biblioteca, mas basicamente ela serve pra exibirmos imagens no app a partir de uma url.

Adicione a biblioteca ao arquivo `libs.versions.toml`, adicionando a referência da versão e o caminho da biblioteca e dê um sync

```kotlin

coil = "2.6.0" //referência da versão ou version.ref


coil = { group = "io.coil-kt", name = "coil", version.ref = "coil"} 
coil-compose = { group = "io.coil-kt", name = "coil-compose", version.ref = "coil"}
```

Após isso adicione ao build.gradle.kt do módulo

```kotlin
implementation(libs.coil)
```

### Compose

Crie um arquivo separado e crie a seguinte função composable. Crie tb um Preview para ele, siga as modificações no pr. ATENÇÂO: No preview a imagem não irá aparecer, apenas o card será exibido

**Os comentários são opcionais**

[*Documentação sobre acessibilidade](https://developer.android.com/develop/ui/compose/accessibility?hl=pt-br)

[Documentação sobre ContentScale e como customizar imagem](https://developer.android.com/develop/ui/compose/graphics/images/customize?hl=pt-br)

```kotlin
@Composable
fun DogCard(url: String) {
    Card(
        modifier = Modifier.padding(12.dp), // Adiciona espaçamento fora do card de 12.dp
        shape = RoundedCornerShape(12.dp), // arredonda as bordas do card quando maior o dp mais arredondado será. 
    ) {
        AsyncImage(
            model = url,
            contentDescription = null, // serve para acessibilidade*.
            modifier = Modifier
                .fillMaxWidth() // a imagem ocupa todo o espaço horizontal da tela possível.
                .padding(10.dp)
                .clip(RoundedCornerShape(12.dp)),
            contentScale = ContentScale.FillWidth // preenche o espaçamento lateral
        )
    }
}
```

Explicando, essa função é apenas um card com a função `AsyncImage` do coil dentro dele, e quando ele renderiza na tela, ele irá exibir nosso objetivo que é a imagem do cachorro.

### A main activity

Agora siga sempre as modificações do pr para não se perder. Aqui só vou explicar o que cada coisa faz.

1. Injete a dependência da viewmodel dentro do `setContent`
```kotlin
 val viewModel = koinViewModel<HomeViewModel>()
```

2. Precisamos de uma variável que colete o estado mais atual da nossa classe homeState. Para isso é usado o `collectAsState`, sempre que alguma alteração é realizada nas propriedades do nosso state na viewModel, essa variável state será atualizada com os estados de cada propriedade. 
```kotlin
 val state = viewModel.homeState.collectAsState()
```

3. O LaunchedEffect funciona da seguinte forma, sempre que a (key1) mudar o LaunchedEffect irá rodar o que está dentro do seu escopo `{}`, repare que no nosso caso estamos adicionando `Unit` a key1, isso faz com que o LaunchedEffect rode apenas uma vez quando entramos nessa tela, ou seja a função `getDogImage` da nossa viewModel roda apenas uma vez. Mas poderia ser uma propriedade do state por exemplo, e quando essa propriedade fosse alterada, LaunchedEffect rodaria o que estivesse em seu escopo.  
```kotlin
LaunchedEffect(key1 = Unit) {
    viewModel.getDogImage()
}
```

4. Criamos a função HomeContent apenas para organização, isso é comum no compose.
```kotlin
@Composable
private fun HomeContent(
    imageUrl: String,
) {
    Column {
        DogCard(url = imageUrl)
    }
}
```

### Fim
commit, pull request...vc já sabe.