Vamos configurar a injeção de dependência com a biblioteca Koin

[Documentação da biblioteca para referência](https://insert-koin.io/docs/reference/koin-android/get-instances)

Passo a passo

Olhe as modificações que iremos fazer [nesse pull request](https://github.com/Pliniodev/LearningApiRequest/pull/2/files)

[Como ler o diff de um pull request](https://github.com/Pliniodev/LearningApiRequest/wiki/Como-ler-o-diff-de-um-pull-request)

1. Crie uma nova branch
2. Adicione a biblioteca do koin no arquivo libs.versions.toml
3. Adicione a implementação da biblioteca Koin no seu arquivo build.gradle
4. Sync seu projeto
5. Crie uma classe aplication que será responsável por inicializar o Koin
6. Referencie esse arquivo no seu arquivo androidManifest.xml
7. Crie uma variável que irá receber um módulo do koin (pense no módulo como uma separação)
8. Nesse módulo adicione um singleton do Retrofit. Vamos precisar injetar ele mais tarde em outro local.
9. Commite suas alterações
10. Abra seu Pull Request 
11. Mergeie seu PR
12. Vá para o próximo passo


### Referências

### Passo 5

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/74119d8c-ab38-490a-9d47-37c55002f5bf)

### Passo 6

![image](https://github.com/Pliniodev/LearningApiRequest/assets/50078639/89ea9a3c-4210-4775-b936-c9d812970dfb)

