# viewModelScope

`viewModelScope`: É uma propriedade da ViewModel fornecida pela arquitetura de componentes do Android. É um CoroutineScope que está vinculado ao ciclo de vida da ViewModel ([leia a doc aqui](https://developer.android.com/topic/libraries/architecture/viewmodel?hl=pt-br#lifecycle)). Isso significa que as corrotinas lançadas dentro desse escopo serão automaticamente canceladas quando a ViewModel for encerrada, evitando assim possíveis vazamentos de memória.

`.launch { }`: launch é uma função de extensão do CoroutineScope que é usada para iniciar uma nova corrotina. Ela recebe um bloco de código que será executado assincronamente.

# Dispatchers

Por que você precisa usar Dispatchers?

**Controle de Threads**: Ao usar corrotinas, você pode escrever código assíncrono sem precisar gerenciar manualmente as threads. Os Dispatchers lidam com a atribuição de tarefas a threads adequadas, o que simplifica o código e melhora o desempenho.

**Evitar bloqueios**: Ao usar Dispatchers.IO, por exemplo, as operações de I/O (input e output) são executadas em threads separadas, permitindo que a thread principal permaneça responsiva. Isso evita bloqueios e travamentos na interface do usuário.

**Manter a responsividade da UI**: Usar Dispatchers.Main garante que operações que atualizam a interface do usuário sejam executadas no thread principal, mantendo a responsividade da UI.

**Desempenho otimizado**: A escolha do despachante certo para cada tarefa ajuda a garantir um desempenho otimizado, aproveitando ao máximo os recursos do sistema.

Em resumo, os Dispatchers são necessários para controlar o contexto de execução das corrotinas, garantindo um código assíncrono seguro e eficiente. Escolher o despachante certo para cada tarefa pode melhorar significativamente o desempenho e a responsividade do seu aplicativo.
`Dispatchers.IO`: É adequado para operações de I/O, como acesso ao banco de dados ou operações de rede.
`Dispatchers.Main`: Usado para atualizações de UI. Normalmente, você usaria esse despachante para corrotinas que precisam fazer operações na thread principal.
`Dispatchers.Unconfined`: Executa a corrotina no thread atual até que a primeira suspensão ocorra, depois continua na thread de onde foi suspensa.