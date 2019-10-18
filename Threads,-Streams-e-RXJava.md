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
Encadeiam as operações.

## Threads
Gerencia o uso de recursos das ações do aplicativo. Geralmente é recomendável ter 2 threads, e pode até ter mais, por meio do WorkManager, do Jetpack. Threads são assíncronas e têm ciclo de vida.

- UI Thread: jamais pode ser bloqueada para que as imagens e animações possam ser carregadas. Não se faz acesso ao banco na UI Thread.
- Background Thread: faz o trabalho pesado de processar as coisas pesadas e deixá-las mais leves, para que sejam depois executadas na UI Thread.

> Pesquisar o Jetpack do Android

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

- Cold/Lazy Observer: não emitem eventos enquanto não tiverem atrelado a um subscriber, ou seja, se não tiver ninguém observando eles, eles não fazem nada.
- Observable.just: quando há poucos itens ou eventos para emitir (até 10)
- Observable.range: emite uma sequência de inteiros em um intervalo especificado
- Observable.fromIterable: emite a partir de uma lista, como `Observable.fromIterable(Arrays.asList("Tairo", "Jessica", "João"))`
- Observable.error: emite eventos de erro, como `Observable.error(new NullPointerException("Não pode ser nulo"));`
- Observable.create: é uma forma mais dinâmica de criar observables mais complexos.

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

#### OPERADORES

- filter: filtra os eventos baseados em uma condição
- map: mapeia cada evento, podendo alterar o seu valor
- skip: pula os eventos 
- flatmap: é usado depois da emissão de um evento, quando quero retornar um novo observable

```
Observable<String> stringObservable = Observable.just("Aqui é um teste com flatmap");
    Observable.just(10)
        .flatMap(numero -> {
            System.out.println("Nostrando o número: " + numero);
            return stringObservable;
        })
        .subscribe(System.out::println);
```
