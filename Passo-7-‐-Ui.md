Vamos começar a criar nossa tela. Ela será simples por enquanto, apenas vamos exibir uma imagem randômica de um cachorro.


### Antes de tudo vamos fazer alguns ajustes no código (Pra entender melhor veja as alterações)

1. Na interface DogsGateway remova a primeira barra (/) do endpoint.
2. No `viewModelModule` altere o tipo de injeção de `single` para `viewModel`.
3. No arquivo Manifest do módulo app adicione a linha abaixo. Isso permite que o app tenha acesso a internet.
 
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

### Agora podemos continuar!

Nesse passo vamos o objetivo é chegar a esse resultado. Exibir uma imagem de um cachorro, através da url que recebemos da api.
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