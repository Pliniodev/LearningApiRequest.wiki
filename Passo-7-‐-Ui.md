Vamos começar a criar nossa tela. Ela será simples por enquanto, apenas vamos exibir uma imagem randômica de um cachorro.

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/c3c73b5b-9e78-4457-ac75-47a77843dfd5)


Pra isso vamos precisar adicionar a biblioteca coil (`io.coil-kt:coil-compose`) [veja a documentação](https://coil-kt.github.io/coil/compose/) pra mais informações sobre a biblioteca.

Adiciona a biblioteca ao arquivo `libs.versions.toml`, adicionando a referência da versão e o caminho da biblioteca e dê um sync

```kotlin

coil = "2.6.0"


coil = { group = "io.coil-kt", name = "coil-compose", version.ref = "coil"}
```

Após isso adiciona ao build.gradle.kt do módulo

```kotlin
implementation(libs.coil)
```