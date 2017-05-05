The [EntityStore](http://requery.github.io/javadoc/io/requery/EntityStore.html) interface provides the basic API for insert/update/delete operations as well querying using the builtin DSL for SQL.

## EntityDataStore

[EntityDataStore](http://requery.github.io/javadoc/io/requery/sql/EntityDataStore.html) provides a concrete implementation of `EntityStore` for use with SQL databases. This provides a fundamental blocking API for all basic operations.

Example of instantiating a EntityDataStore:

```java
DataSource dataSource = ...
EntityModel model = Models.DEFAULT;
Configuration configuration = new ConfigurationBuilder(dataSource, model)
            .useDefaultLogging()
            .setEntityCache(new EntityCacheBuilder(model)
                .useReferenceCache(true)
                .useSerializableCache(true)
                .useCacheManager(cacheManager)
                .build())
            .build();
        data = new EntityDataStore<>(configuration);
```

`EntityDataStore` takes a `Configuration` as a parameter. The best way to create a `Configuration` is through `ConfigurationBuilder`. `ConfigurationBuilder` requires at a minimum a `DataSource` (access to a JDBC connection) and a `EntityModel`. The EntityModel definition is generated automatically for you in the same package as your entities in a file called Models.java.

# Async wrappers

In addition to the core SQL `EntityDataStore` implementation there are two provided non-blocking wrappers that provide non-blocking access:

## RxJava

`SingleEntityStore` represents all basic operations as Rx [Single](http://reactivex.io/documentation/single.html) classes. A single is like an [Observable](http://reactivex.io/documentation/observable.html) but only returns a single result.

Creating a [SingleEntityStore](http://requery.github.io/javadoc/io/requery/rx/SingleEntityStore.html):

```java
SingleEntityStore<Persistable> dataStore = RxSupport.toReactiveStore(new EntityDataStore<Persistable>(configuration));
```

## RxJava 2.0

Creating a [ReactiveEntityStore](http://requery.github.io/javadoc/io/requery/reactivex/ReactiveEntityStore.html):

```java
ReactiveEntityStore<Persistable> dataStore = ReactiveSupport.toReactiveStore(new EntityDataStore<Persistable>(configuration));
```

## Java 8

For Java 8 a `CompletableEntityStore` class is provided which returns all basic operations as Java 8 [CompletionStage](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletionStage.html) instances.

Creating a CompletionStageEntityStore:

```java
CompletableEntityStore dataStore = new CompletableEntityStore<>(new EntityDataStore<Persistable>(configuration));
```