Nessa etapa vamos conectar nosso repositório com a viewModel. Esse é o início da camada de UI (User Interface)

[As modificações feitas estão nesse PR, em `Files changed`](https://github.com/Pliniodev/LearningApiRequest/pull/5)

### Organizando
Dentro do pacote UI crie um pacote chamado home. Nele crie o arquivo da nossa viewModel.
Ela vai se chamar HomeViewModel

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/82fdc78c-8293-4ef3-b8bc-a53fada46ae4)

### DI - Injeção de dependência
Crie a classe HomeViewModel e nela injete a dependência do nosso repositório que criamos nos passos anteriores.

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/2f66398e-77e0-4276-a845-30b57f3183c4)

Precisamos também, prover a dependência no modulo koin. Pra deixarmos tudo organizado, vamos criar um modulo para o para o koin, onde vamos manter somente as dependências das viewmodels. 

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/ae26bc26-de0a-440c-93e4-eb78fb36e9ff)

Adicione o modulo no init do koin, na classe Application

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/965cafdb-25cd-496b-a1e5-0e410fec35ab)


### Criando o estado 

Precisamos criar a data classe que será responsável por guardar o estado da tela que iremos criar no próximo passo.
Será uma tela simples por enquanto, então só precisamos de duas informações para guardar.

isLoading = Enquanto a nossa requisição é feita mostraremos o estado de carregamento, quando a requisição terminar vamos parar de mostrar o carregamento e vamos mostrar a imagem do dog que a api vai nos retornar.

imageUrl = URL da imagem que a api nos dá.

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/d6acc0c4-7f49-4b15-a514-5efb1878cdad)

Repare que também definimos um estado padrão para cada campo ex: no caso de loading definimos que essa variável deve iniciar como false.
Isso é importante pois estamos utilizando um StateFlow, que precisa de um estado inicial.

Para saber mais sobre StateFlow e SharedFlow, leia [esse artigo](https://medium.com/appcent/stateflow-and-sharedflow-389b5f1dbd11#:~:text=StateFlow%20vs%20SharedFlow&text=StateFlow%20only%20emits%20the%20latest,emit%20previous%20values%20as%20well.&text=StateFlow%20emits%20consecutively%20repeating%20values,all%20values%20without%20any%20condition.)

Adicionando a nossa variável com o estado, o arquivo da viewModel ficará assim.

Manter a data class HomeState no mesmo arquivo da viewModel é opcional.

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/fb402335-ef6a-400a-9b2b-05dcf41e3081)

### Criando a função que faz a requisição na api

Para entender o que é o viewModelScope, launch, Dispatchers veja -> [Elementos comuns da viewModel](https://github.com/Pliniodev/LearningApiRequest/wiki/Elementos-comuns-na-ViewModel)

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/077a0e63-f4f8-40c4-a800-e609f086b76a)

Explicando linha a linha da função

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/871a006f-2c5f-4810-a3b5-8a6e5c02925e)

Linha 25 - Emitimos o estado inicial de loading para true, isso vai permitir exibirmos na tela o carregamento (CircleProgress que veremos nos próximos passos)

Linha 26 - A variável do irá receber o resultado da requisição feita na função `getRandomDog` do nosso repositório. Essa função retorna um objeto Dog que criamos nas etapas anteriores.

Linhas 28 a 31 - dizemos que vamos emitir um novo estado, porém como já emitimos um estado anteriormente com uma instância de HomeState, vamos pegar uma copia dessa instância e atualizaremos os dados dela. Isso evita alguns possíveis problemas que podem ocorrer devido a criação de várias instâncias diferentes de `HomeState` .

Então ao invés de fazermos 

```kotlin
_homeState.emit(HomeState(isLoading = false, dogImageUrl = dog.message))
``` 

Criamos uma copia do estado existente 

```kotlin
_homeState.value = _homeState.value.copy(
    dogImageUrl = dog.message,
    isLoading = false,
)
```

Fim! 
Faça o mesmo de sempre e siga para o próximo passo, onde iremos exibir a imagem na tela.


