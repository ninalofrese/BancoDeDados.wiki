## Java 8

Para usar o Java 8, é preciso configurar o compilador do Gradle para usar a versão.

```
//colocar no build.gradle do app, depois de buildOptions
compileOptions {
    sourceCompatibility JavaVersion.VERSION_1_8
    targetCompatibility JavaVersion.VERSION_1_8
}
```

### [Lambda](https://www.devmedia.com.br/como-usar-funcoes-lambda-em-java/32826)
- Lambda pega uma interface e comprime o código, resultando em menos linhas. O código nem sempre é tão legível, mas ele diminui a quantidade de código para algumas funções, como Listeners e Threads.
- O atalho `Ctrl + Space` ajuda muito no desenvolvimento com Lambda, trazendo autocompletes. 

### Streams
São fluxos de dados que encadeiam as operações. É uma sequência de eventos ordenados no tempo.

[Entendendo a Stream API do Java 8](http://www.matera.com/blog/post/entendendo-a-stream-api-do-java-8)

## Threads
Gerencia o uso de recursos das ações do aplicativo. Geralmente é recomendável ter 2 threads, e pode até ter mais, por meio do WorkManager, do Jetpack. Threads são assíncronas e têm ciclo de vida.

- UI Thread: jamais pode ser bloqueada para que as imagens e animações possam ser carregadas. Não se faz acesso ao banco na UI Thread.
- Background Thread: faz o trabalho pesado de processar as coisas pesadas e deixá-las mais leves, para que sejam depois executadas na UI Thread.

> As threads são utilizadas para evitar o ANR (Android Not Responding)

### Schedulers

Determinam a thread em que o emissor emitirá seu fluxo de dados e a thread em que os Observers consumirão essas informações. São passados pelo `subscribeOn` e `observeOn`, dentro do RXJava.

### Transformers

Para evitar ter que utilizar várias vezes o subscribeOn e o observeOn, podemos criar um ObservableTransformer e utiliza-lo com o método compose.

```
//KOTLIN
fun <T> applyObservableAsync(): ObservableTransformer<T, T> {
    return ObservableTransformer { observable -> 
        observable
            .subscribeOn(Schedulers.io())
            .observeOn(AndroidSchedulers.mainThread())
    }
}
```

## Programação reativa

É um modelo de programação sobre streams, potencialmente assíncronos, em combinação com consumo/roteamento de eventos e propagação de estado. Os objetos observáveis são a porta de entrada do programa e um dos pilares deste modelo é que os streams podem ser criados a partir de qualquer coisa (variáveis, entrada de dados, propriedades da aplicação, eventos de UI ou entradas de aplicações externas). Ainda assim, o código de manipulação destes eventos é o mesmo, independente da origem. O stream passa a ser a abstração de uma origem de dados potencialmente, e principalmente, assíncronos, que emite valores de forma contínua, sobre os quais você pode reagir de acordo.
O **manifesto reativo** é baseado em 4 características principais: responsivo, resiliente, elástico e orientado a mensagens.

Uma vez vinculado à fonte de dados (o Observable), o stream poderá emitir 3 eventos: `onNext` (algum valor), `onError` (algum erro) e `onCompleted` (quando o stream for concluído). 

## ReactiveX - reactivex.io
Implementação responsiva de eventos, é um framework. Precisa ser responsivo, resiliente, elástico e orientado a mensagem.

### RXJava

```
//Colocar no build.gradle
implementation "io.reactivex.rxjava2:rxjava:2.1.9"
implementation "io.reactivex.rxjava2:rxandroid:2.0.2"
```

- **Observable**: Envia os eventos. Exemplo: torre do celular
- **Operator**: Ele pode transformar os dados, intermediando tudo. Exemplo: outra torre de celular ou um hacker
- **Observer**: Responde aos eventos recebidos. Exemplo: celular
- **Subscriber**: Exemplo: operadora
- **Cold/Lazy Observer**: não emitem eventos enquanto não tiverem atrelado a um subscriber, ou seja, se não tiver ninguém observando eles, eles não fazem nada.

```
Observable.range(0,100) //OBSERVABLE
            .map(numero -> numero * 2) //OPERADOR
            .subscribe(integer -> { //OBSERVER
                System.out.println(integer); //caso acerte/ onNext
            }, throwable -> { //caso erre/ onError
                System.out.println("Error" + throwable.getMessage());
            }, () -> { //quando completa/ onComplete

            });
```

> O RXJava é mais utilizado na camada de ViewModel, conforme exemplo acima. Em repository ou data é usado como tipo de retorno (Observable ou Flowable)

#### [Operadores](http://reactivex.io/documentation/operators.html)

Existem várias categorias de operadores para lidar com os Observables. São várias categorias que criam, transformam, filtram, combinam, lidam com erros e muitos outros.

##### Operadores de criação

- Observable.create: é uma forma mais dinâmica de criar observables mais complexos.
- Observable.just: cria um Observable que emite um item em particular.
- Observable.range: cria um Observable que emite um intervalo de inteiros sequenciais.
- Observable.fromIterable: converte de uma lista para Observable. Ex.: `Observable.fromIterable(Arrays.asList("Tairo", "Jessica", "João"))`. O `from` aceita vários tipos de dados para fazer a conversão.
- Observable.defer: Cria um observable que só começará a emitir os items passados como parâmetro(s) assim que hover um Observer que esteja subscrito a ele.

- Observable.error: emite eventos de erro, como `Observable.error(new NullPointerException("Não pode ser nulo"));`

```
Observable<String> stringObservable = Observable.create(emitter -> {
            //corpo do método, com uso do Lambda
            emitter.onNext("Tairo");
            emitter.onNext("João");
            emitter.onNext("Jéssica");
            emitter.onComplete();
        });

        stringObservable
                .map(nome ->{
                    if(nome.equals("João")){
                        nome = "Jessica";
                    }
                    return nome;
                })
                .filter(nome -> nome.equals("Nina"))
                .subscribeOn(Schedulers.io()) // subscribeOn, indica em que Thread será realizado o trabalho
                .observeOn(AndroidSchedulers.mainThread()) //observeOn. indica em Thread será mostrado os dados apos serem 
                buscados/processados
                .doOnSubscribe(disposable -> { // doOnSubscribe, acontece sempre que o observable começa a emitor os 
                eventos
                    // loading = true
                })
                .doAfterTerminate(() -> { // doAfterTerminate, acontece sempre que o Observable acabou de emitir os eventos
                    // loading = false
                })
                .subscribe(s -> { //OBSERVER
                    //sucesso
                    System.out.println(s); 
                }, throwable -> { 
                    //falha
                    System.out.println("Error" + throwable.getMessage());
                }, () -> {
                    //completou
                });
```

> Diferenças entre `doOnTerminate()` e `doAfterTerminate()`: O `doOnTerminate()` acontece antes do onComplete ou do onError. O `doAfterTerminate()` acontece depois.

#### Outros operadores populares

- filter: filtra os eventos baseados em uma condição (é um dos operadores de filtragem)
- map: mapeia cada evento, podendo alterar o seu valor (é um dos operadores de transformação)
- skip: pula os eventos (operador de filtro)
- flatmap: transforma os itens emitidos por um Observable em Observables, depois ajunta essas emissões em um único Observable. É usado depois da emissão de um evento, quando quero retornar um novo observable

```
Observable<String> stringObservable = Observable.just("Aqui é um teste com flatmap");
    Observable.just(10)
        .flatMap(numero -> {
            System.out.println("Nostrando o número: " + numero);
            return stringObservable;
        })
        .subscribe(System.out::println);
```

#### Flowable

É um aprimoramento do Observable lançado na versão 2 do RXJava. A diferença para o Observable é que tem suporte a [**backpressure**](https://github.com/ReactiveX/RxJava/wiki/Backpressure). O backpressure (ou contrapressão) é quando um Observable está emitindo itens mais rápido do que o operador ou um subscriber pode consumir. É uma forma mais estável de lidar com grandes streams. O backpressure pode ser tratado de várias maneiras. Algumas delas:

- **onBackPressureDrop**: os eventos que não puderem ser consumidos serão descartados.
- **onBackPressureBuffer**: este operador permite a configuração de um limite de tamanho para um buffer armazenar todos os eventos emitidos, mas não consumidos. Caso o buffer fique cheio, o Observable será finalizado com um erro (é a estratégia padrão).
- **onBackPressureLatest**: armazena os eventos mais recentemente publicados até que o consumidor seja capaz de consumi-los.

Além de chamar estes métodos, você pode ter uma outra estratégia quando um `onBackPressureBuffer` encher. `DROP_OLDEST` ou `DROP_LATEST` são formas dinâmicas de aplicar.

```
import io.reactivex.BackpressureOverflowStrategy;

//Teste de flowable
        //Ele despreza tudo entre 128 e 98999 - ou seja, guarda um buffer dos 1000 mais recentes
        Flowable.range(0, 100_000)
                .onBackpressureBuffer(
                        1000,
                        () -> {
                        }, BackpressureOverflowStrategy.DROP_OLDEST)
                .observeOn(Schedulers.computation())
                .subscribe(integer -> {
                    Log.wtf("FLOW", integer.toString());
                }, throwable -> {
                    Log.wtf("FLOW", "Erro " + throwable.getMessage());
                });
```

- https://www.tomaszezula.com/2018/11/26/rxjava-leveraging-back-pressure/
- [Mais sobre RX Java e considerações sobre Flowable](https://medium.com/androiddevelopers/room-rxjava-acb0cd4f3757)

[Exemplos práticos](https://www.nurkiewicz.com/2017/08/generating-backpressure-aware-streams.html)

**When to use Observable**

- You have a flow of no more than 1000 elements at its longest: i.e., you have so few elements over time that there is practically no chance for OOME in your application.
- You deal with GUI events such as mouse moves or touch events: these can rarely be backpressured reasonably and aren't that frequent. You may be able to handle a element frequency of 1000 Hz or less with Observable but consider using sampling/debouncing anyway.
- Your flow is essentially synchronous but your platform doesn't support Java Streams or you miss features from it. Using Observable has lower overhead in general than Flowable. (You could also consider IxJava which is optimized for Iterable flows supporting Java 6+).

**When to use Flowable**

- Dealing with 10k+ of elements that are generated in some fashion somewhere and thus the chain can tell the source to limit the amount it generates.
- Reading (parsing) files from disk is inherently blocking and pull-based which works well with backpressure as you control, for example, how many lines you read from this for a specified request amount).
- Reading from database through JDBC is also blocking and pull-based and is controlled by you by calling ResultSet.next() for likely each downstream request.
- Network (Streaming) IO where either the network helps or the protocol used supports requesting some logical amount.
- Many blocking and/or pull based data sources which may eventually get a non-blocking reactive API/driver in the future.

***

## Links úteis

- https://elo7.dev/programacao-reativa/
- https://medium.com/google-developer-experts/reactive-programming-para-desenvolvedores-android-part-2-7cda0679b9
- [RX Java com Kotlin, mas com vários exemplos bacanas](https://medium.com/@nglauber/introdução-ao-rx-java-com-kotlin-90c58d184c6b)
- [Caso de uso de backpressure da Uber](https://imasters.com.br/android/desmistificando-o-backpressure-do-rxjava-no-app-android-da-uber)
- [Por que estou usando RX Java na minha aplicação Android?](https://medium.com/movile-tech/por-que-estou-usando-rxjava-na-minha-aplicação-android-47dc2fd21623)
- https://java.docow.com/22134/qual-e-a-diferenca-entre-observable-e-flowable-no-rxjava-2-0.html

- https://proandroiddev.com/rxjava-backpressure-and-why-you-should-care-369c5242c9e6
- https://elo7.dev/programacao-reativa-parte-3/