# Serialization
Serialization is the process of writing your game's state into a file for it to later be deserialized again.  
This is essential to any game that the player progresses through in multiple runs rather than a single session.

Kopfkino has two builtin ways of writing and reading such saves. Both use [sanjo](https://www.github.com/sanj0/sanjo) for their format.

## Imports
All imports used for serialization and deserialization are within the `de.sanj0.kopfkino.serialization` package.

## Static field serialization
Public static fields can easily be serialized and deserialized using annotations.

```java
@Serializable
public class Player {
    @Serialized
    public static int highScore;
    @Serialized
    public static String position;
    @Serialized
    public static String name;
}
```
Upon calling `SerializationManager.deserializeStatic("save0.sj")`, previously saved data for `highScore` will be written to the field via reflections. Due to deserialization and serialization only happening at the very start and end of a game session or during dedicated "save times", the performance disadvantage of using reflections is negligible.

Unparameterized, `@Serialized` uses the fields name as its key and respectively, `@Serializable` the classes name as its id.

## How the data is stored
The data is being stored in a file with the given name relative to a directory named `.[game name]` in the user's home dir.  
The format used to store the data is `sanjo` and thus supports Strings plus all java primitives plus `java.lang.List<T>` of Strings and other primitives.

Example file:
```
:Player
    .position=314.0,9.81
    .name=Jonas
    .highScore=271
```
