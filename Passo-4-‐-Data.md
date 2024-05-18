Vamos iniciar a nossa camada de dados (data)

Nela precisamos ter: 
- Classes de desserialização ou mapeamento do response.
- Interface de comunicação entre o retrofit e a api. Nesse projeto vamos chamar de Gateway.
- Um repositório que, nesse projeto, servirá apenas para fazer o mapeamento da camada de dados(data) para a camada de domínio (domain)

Vamos iniciar. 

**1. Crie sua branch e nomeie como `data`**

**2. Crie seu pacote data como na imagem abaixo**

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/1db23ab4-fd4e-4c64-ad2d-c4f5b4633a12)

**3. Veja a [documentação da api](https://dog.ceo/dog-api/) e identifique o que vamos usar inicialmente.**

Usaremos o endpoint `/breeds/image/random` que nos trás imagens de cachorros de forma aleatória. Cada requisição trará uma imagem diferente.
Esse endpoint retorna um Json simples com apenas dois campos.

O campo `message` que retorna uma string (url da imagem que usaremos pra exibir na tela), e o campo status que representa o status da requisição. success ou error.
Para esse projeto iremos utilizar apenas o campo `message`

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/ef3e2a43-b0e5-4235-ac06-98bff0fcfe0b)

**4. Identificado o que iremos utilizar. Agora vamos para o código. Veja [nesse pull request](https://github.com/Pliniodev/LearningApiRequest/pull/3/files) o código feito nesta etapa. Ele ficará dentro do pacote `data`**

**5. Crie a data class response**

**6. Crie a interface gateway que irá retornar nossa data class response.**

**7. No arquivo `networkModule` precisamos prover uma dependência do gateway que iremos usar a seguir.**

**7. Crie a classe repositório injetando a api no construtor -> `private val api: DogsGateway`**

**8. Crie a função suspensa que irá retornar a resposta da api. Vamos mapear para a camada de domínio no próximo passo.**

### Pronto. Finalizamos mais esse passo. 

Assim ficou a estrutura de pastas após as modificações

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/bfd70776-3652-408c-8ee8-ab81fe2c473f)


Faça seu commit, push, crie o pull request e mergeei as alterações na sua master.
