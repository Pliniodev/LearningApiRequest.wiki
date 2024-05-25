Nesse passo vamos começar a nossa camada de domínio, essa camada é responsável por guardar as regras de negócio do nosso app. 

[Você pode encontrar as modificações desse passo no meu pr aqui](https://github.com/Pliniodev/LearningApiRequest/pull/4/files)

Obs.: Para o nosso caso essa camada poderia ser omitida já que não temos nenhuma regra de negócio para implementar no nosso response. Mas para praticarmos e para que você tenha um exemplo de como seria essa implementação, vamos adicionar essa camada.

Primeiro o de sempre. Crie sua branch.

Vamos começar
1. Crie o pacote domain, e dentro dele crie o pacote model

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/c6341069-8ca0-4a8d-9967-5980a01672e3)

2. Crie a nossa classe de domínio. A classe de domínio deve representar uma informação. Lembre-se a camada de response representa um dado que vem do nosso response, mas a classe de domínio deve representar uma informação.

3. Precisamos criar uma interface (será útil para nossos testes) para o nosso repositório, para ajudar na legibilidade é comum nesses casos adicionarmos o sufixo `Impl`, de implementation na classe concreta, e não termos esse sufixo na interface.

- Renomeie a classe DogsRepository para DogsRepositoryImpl.
- Crie a interface DogsRepository
- A DogsRepositoryImpl deve herdar de DogsRepository.
- Crie a função getRandomDog na interface, ela deve retornar a nossa classe de domínio, a Dog.

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/97b5edac-a481-41a3-8d82-bf466dd752f4)

_Obs.: Preferi renomear tb a função do nosso gateway pra ficar mais fácil de identificar o que ela faz, renomeie tb essa função para getRandomDog_

Agora precisamos ajustar nossa classe DogsRepositoryImpl. 

Ajustar nossa função pra ficar dessa forma já seria o suficiente para o nosso caso. Ou algo até mais simples que isso. 

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/048f12a2-8118-482d-ab9a-11301cac41df)

Mas pra que você conheça as possibilidades, vamos criar um mapper. A função dele é transformar alguma coisa em outra coisa.

Existem várias formas possíveis de fazer um mapper. No nosso caso vamos transformar um objeto da camada de data em um objeto do domínio através de uma função simples que vamos guardar em um object.

- Crie um pacote mapper dentro do pacote data.
- Adicione um arquivo com o seguinte object. importe o que for necessário.

```kotlin
object DogsMapper {
    fun toDomain(response: DogsResponse) = Dog(message = response.message)
}
```

Agora ajuste a nossa função no repositório, utilizando o mapper que criamos.

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/323f3663-dbd2-421b-9cd3-e19a991d69f1)


***


## Vamos observar como nossa arquitetura está, e como estão separadas as responsabilidades.

- A camada de data contém nossa classe response, e nosso repositório. São responsáveis por pegar os dados brutos da api.
- Ainda na camada de data temos o mapper, responsável por transformar o objeto do response da api para o objeto do domínio.
- Na camada de domínio temos o objeto que contém nossa informação.
- Observe as classes com calma e tente entender como elas estão interagindo.

Vamos prosseguir. 

### Injeção de dependência.

Aqui só precisamos atualizar nosso single no dataModule do koin, adicionando o `<DogsRepository>`. Assim sempre que alguma classe injetar nossa interface DogsRepository o app irá identificar que é essa implementação {aqui} que ele deve utilizar.

```kotlin
single<DogsRepository> { DogsRepositoryImpl(api = get()) }
```

Fim.

Como está nosso projeto ->

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/5701c0f6-0932-4432-91cc-76875bcc4f6f)



"Commite", crie o PR, mergei o PR, faça o checkout pra sua master, atualize sua master. Siga para o próximo passo. 




