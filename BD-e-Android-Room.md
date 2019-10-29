## Android Room

É uma biblioteca dentro do Android Jetpack que auxilia os desenvolvedores criando uma abstração do banco de dados usando anotações.

Suas camadas são representadas por 3 componentes:

- **Entidades:** Classes modelos que formam as tabelas
- **Dao (Data Access Object):** Interfaces utilizadas para manipular as operações no banco (essas operações são chamadas de CRUD)
- **Database:** é uma classe abstrata do Banco de Dados. Ela será responsável por fazer o controle do banco de dados.

Considerações importantes sobre o Android Room:

- Não fazer as operações na MainThread, sempre usar outra thread para isso.
- O banco de dados é uma forma de salvar localmente dados, principalmente quando não há internet. Isso não significa que todos os dados devam ser salvos no banco, assim como nem todas as colunas de uma entidade precisam ser registradas no banco de dados
- É possível ter vários bancos de dados, o que pode simplificar implementações mais complexas

Implementar no build.gradle do app

```
implementation "android.arch.persistence.room:runtime:1.1.1"
annotationProcessor "android.arch.persistence.room:compiler:1.1.1"
implementation "android.arch.persistence.room:rxjava2:1.1.1"
```

### Database

```
@androidx.room.Database(entities = {Tarefa.class}, version = 2, exportSchema = false)
@TypeConverters(Converter.class)
public abstract class Database extends RoomDatabase {

    private static volatile Database INSTANCE;

    public abstract TarefaDao tarefaDao();

    public static Database getDatabase(Context context) {
        if (INSTANCE == null) {
            synchronized (Database.class) {
                if (INSTANCE == null) {
                    INSTANCE = Room.databaseBuilder(context, Database.class, "tarefas_db")
                            .fallbackToDestructiveMigration()
                            .build();
                }
            }
        }
        return INSTANCE;
    }
}
```

### DAO

```
@Dao
public interface TarefaDao {

    @Insert
    void insereTarefa(Tarefa tarefa);

    @Update
    void updateTarefa(Tarefa tarefa);

    @Delete
    void excluirTarefa(Tarefa tarefa);

    @Query("SELECT * FROM tarefas")
    Observable<List<Tarefa>> getAllTarefas();

    @Query("SELECT * FROM tarefas ORDER BY id DESC LIMIT 5")
    Observable<List<Tarefa>> last5Tarefas();

    @Query("DELETE FROM tarefas")
    public void nukeTable();

    @Query("UPDATE tarefas SET complete = :complete WHERE id = :id")
    void updateComplete(long id, boolean complete);

}
```

### ID

O id pode ser autogerado pelo SQLite, ao invés de criar métodos para isso. Por isso, o ID nunca deve estar no construtor da entidade, e deve ter a anotação `@PrimaryKey(autoGenerate = true)`. Também tem algumas [considerações sobre o tipo de dados](https://developer.android.com/reference/android/arch/persistence/room/PrimaryKey.html#autoGenerate()): se o tipo de dado for **int** ou **long**, ele tratará o 0 como não definido enquanto insere o registro no banco. Caso o tipo seja **Integer** ou **Long**, ele tratará null como não definido enquanto insere o registro no banco.

### @ForeignKey / [Relacionamentos](https://developer.android.com/training/data-storage/room/relationships)

Tratamos as chaves estrangeiras exatamente como no módulo de banco de dados.

#### 1:N

Vamos supor que um autor pode fazer várias postagens em um blog. Ficaria assim:

```
@Entity(tableName = "autor")
public class Autor{
    @PrimaryKey public int id;
}

//Como no SQL, a foreignkey fica do lado do "many"
@Entity(foreignKeys = @ForeignKey(entity = Autor.class,
                                      parentColumns = "id",
                                      childColumns = "autor_id"))
public class Post{
    @PrimaryKey public int id;

    public String title;

    @ColumnInfo(name = "autor_id") public int autorId;
}
```

#### N:M

Agora vamos supor que as postagens podem ter vários autores. Para isso, assim como no SQL, tem que criar uma entidade de ligação.

```
@Entity(
  tableName = "autor_post",
  primaryKeys = ["autorId", "postId"],
  foreignKeys = [
    ForeignKey(
      entity = Autor.class,
      parentColumns = ["id"],
      childColumns = ["autorId"]
    ),

    ForeignKey(
      entity = Postagem.class,
      parentColumns = ["id"],
      childColumns = ["postId"]
    )
  ]
)
public class AutorPost(
   public int autorId;
   public int postId;
)
```

- [Exemplo com query](https://cursos.alura.com.br/forum/topico-relacionamento-entre-entidades-com-o-room-62895)

### @Embedded - Objetos aninhados

Traz referência a outros objetos, sendo eles repetidos ou não. No exemplo abaixo, o objetivo é que a empresa tenha 2 locais na tabela, um principal e outro "secundário".

```
@Embedded
private Location location;


@Embedded(prefix = "hq_")
private Location headLocation;
```

Neste outro exemplo, referenciamos objetos de outros modelos para o resultado de uma query

```
public class ResultadoComDados {

    @Embedded
    public Prova prova;

    @Embedded
    public Aluno aluno;

    @Embedded
    public Resultado resultado;

}
```

### @Relation - relação

É uma anotação aplicada a Lists ou Sets de outros objetos, como `List<Tarefa>`. Um exemplo interessante é uma lista de departamentos de uma empresa. Ao invés de usar uma @ForeignKey, podemos usar a anotação @Relation junto com a @Embedded.

**Departamento.java**

```
@Entity
public class Departamento {

    @PrimaryKey
    private int id;
    private int companyId;
    private String name;
```

**EmpresaETodosDepartamentos.java**

```
public class EmpresaETodosDepartamentos{

    @Embedded
    public Company company;

    @Relation(parentColumn = "id", entityColumn = "companyId", entity = Departamento.class)
    public List<Department> departments;
```

**EmpresaDepartamentosDao.java**

```
@Dao
public interface EmpresaDepartamentosDao{

    @Query("SELECT * FROM Company WHERE id = :companyId")
    EmpresaETodosDepartamentos loadCompanyAllDepartments(long companyId);
```

### @TypeConverters

Apesar das entidades suportarem vários tipos de dados, nem todos são iguais na representação do banco de dados. Um exemplo clássico são datas, que são representadas de jeitos diferentes no SQL e no Java. Para tipos de dados não suportados pelo banco de dados, usamos @TypeConverter . Outro exemplo é usar Gson com Parcelable para salvar um objeto inteiro no DB.

Criar um TypeConverter é muito simples, basta criar uma classe com dois métodos com apenas um parâmetro e que não retornem Unit, conforme o exemplo abaixo:

```  
public class Converter {

    @TypeConverter
    public Date toDate(Long timestamp) {
        if (timestamp == null) {
            return null;
        } else {
            return new Date(timestamp);
        }
    }

    @TypeConverter
    public Long toTimestamp(Date date) {
        return date.getTime();
    }
}
```

Para que o Room saiba da existência desse TypeConverter, utilizamos a anotação @TypeConverters, que pode ser utilizada em diferentes escopos. Caso adicionada à classe, por exemplo, todos os atributos compatíveis serão afetados; se adicionada a um atributo da classe, apenas aquele atributo em específico será afetado. Dá até para adicionar no escopo do Database.

```
@androidx.room.Database(entities = {Tarefa.class}, version = 2, exportSchema = false)
@TypeConverters(Converter.class)
public abstract class Database extends RoomDatabase {
```

***

- https://medium.com/@jeffersontpadua/persistência-de-dados-no-android-com-room-2-mapeando-relacionamentos-22f7fafd7d30
- https://medium.com/@paulo_linhares/android-room-android-architecture-components-arc-ba44a6640e7c
- https://medium.com/@magdamiu/android-room-persistence-library-relations-75bbe02e8522
- https://www.alura.com.br/artigos/indo-um-pouco-alem-com-room
- https://medium.com/@guendouz/room-livedata-and-recyclerview-d8e96fb31dfe
- https://medium.com/androiddevelopers/7-pro-tips-for-room-fbadea4bfbd1