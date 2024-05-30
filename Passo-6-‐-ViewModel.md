Nessa etapa vamos conectar nosso repositório com a viewModel. Esse é o início da camada de UI (User Interface)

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




