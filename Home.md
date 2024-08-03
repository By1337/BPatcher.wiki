# BPatcher

BPatcher — это Java-агент, который предоставляет API для модификации байт-кода Minecraft сервера. Для этих целей используется библиотека [ASM](https://asm.ow2.io/). Чтобы эффективно работать с ASM, вам нужно хотя бы базовое понимание байт-кода.

## Что делать, если я ничего не понимаю в байт-коде?

Без базового понимания байт-кода вы не сможете писать патчи (хотя есть один вариант, но о нем позже). Под базовым пониманием подразумевается знание основных инструкций, таких как `aload`, `astore`, `pop`, `dup` и других часто встречающихся инструкций. Также важно понимать, что такое operand stack и иметь хотя бы небольшой опыт работы с ASM.

## Как научиться работать с байт-кодом?

Во-первых, вы можете познакомиться с байт-кодом и operand stack с помощью [Recaf](https://github.com/Col-E/Recaf). Этот инструмент предоставляет средства для просмотра байт-кода и визуализации operand stack, где вы можете шаг за шагом наблюдать за изменениями в стеке. 

Также рекомендую [ByteEdit](https://github.com/SuspiciousActivity/ByteEdit) для просмотра байт-кода, так как он показывает более полную информацию.

После того, как вы немного ознакомитесь с байт-кодом, вы можете попробовать выполнить какое-нибудь задание с использованием ASM. Например, замените все строки в JAR-файле на случайные символы или зашифруйте строки, чтобы код выглядел следующим образом: `System.out.println("String");` -> `System.out.println(decrypt("encrypted string"));`. Начните с чего-то не слишком сложного.

# Настройка проекта

Чтобы вручную не создавать проект, вы можете склонировать готовый и настроить его под себя из [этого репозитория](https://github.com/By1337/PoweredRailCrashFix). Не забудьте проверить актуальность версии BPatcher, подключенного в проект.

## Ручная настройка

В первую очередь, добавьте репозиторий:

```xml
<repositories>
    <repository>
        <id>by1337-repo</id>
        <url>https://repo.by1337.space/repository/maven-releases/</url>
    </repository>
</repositories>
```

Подключите BPatcher:

```xml
<dependencies>
    <dependency>
        <groupId>org.by1337.bpatcher</groupId>
        <artifactId>BPatcher</artifactId>
        <version>1.3</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

И наконец, подключите процессор аннотаций:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.8.1</version>
            <configuration>
                <source>${java.version}</source>
                <target>${java.version}</target>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.by1337.bpatcher.annotation</groupId>
                        <artifactId>AnnotationProcessor</artifactId>
                        <version>1.3</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

# Аннотации

### Patch
Класс, аннотированный этой аннотацией, должен реализовывать интерфейс `Patcher`. При загрузке вашего JAR-файла BPatcher сам найдет и создаст экземпляр вашего класса. Обратите внимание, что конструктор класса должен быть пустым, чтобы BPatcher смог создать экземпляр!

### Inject
Если аннотировать класс этой аннотацией, то этот класс добавится в ядро сервера. Если при разработке патча вам понадобится добавить новый класс в ядро, вы сможете сделать это с помощью этой аннотации.

### Main
Класс, аннотированный этой аннотацией, должен реализовывать интерфейс `PatcherInit`. При загрузке вашего JAR-файла BPatcher сам найдет и создаст экземпляр вашего класса. Класс `PatcherInit` нужен, чтобы вы могли в рантайме добавить новые патчеры и классы для инжекта. Обратите внимание, что конструктор класса должен быть пустым, чтобы BPatcher смог создать экземпляр!

# Файл `bpatcher-lookup.json`

Все вышеописанные аннотации просто добавляют путь до класса в `bpatcher-lookup.json`, чтобы вам не пришлось делать это вручную. `bpatcher-lookup.json` нужен, чтобы BPatcher смог найти все нужные классы.

## Структура файла

```json
{
  "inject": [],
  "patch": [],
  "main": ""
}
```

- `inject` — список классов, которые необходимо добавить в ядро сервера.
- `patch` — список классов, которые необходимо создать и определить как патчеры классов.
- `main` — имя класса, который необходимо создать и определить как основной класс патчера.

# Создание патча

## Способ 1

Перед созданием патча нам нужен уже пропатченный класс, чтобы использовать его как образец. Для этого вы можете внести изменения в исходный код [Paper](https://github.com/PaperMC/Paper) и собрать JAR-файл. Или создать новый пустой проект и скопировать туда нужный класс из ядра, сохранив его полное имя. Конечно же, нужно подключить к проекту NMS с помощью [paperweight](https://github.com/PaperMC/paperweight), [buildtools](https://www.spigotmc.org/wiki/buildtools/), или [paper-nms-maven-plugin](https://github.com/Alvinn8/paper-nms-maven-plugin).

Теперь, когда у нас есть класс с желаемыми изменениями, необходимо создать патч, чтобы он автоматически применял наше изменение к ядру сервера. Для этого создадим класс `ExamplePatch`, реализуем интерфейс `Patcher` и добавим аннотацию `@Patch`.

```java
@Patch
public class ExamplePatch implements Patcher {

    @Override
    public void apply(ClassNode classNode) {
        // Реализация метода apply
    }

    @Override
    public String targetClass() {
        return "полное.имя.класса.КоторыйМыХотимМодифицировать";
    }

    @Override
    public boolean needRecomputeFrames() {
        return true;
    }
}
```

В `targetClass` мы указываем класс, который хотим модифицировать, а в `needRecomputeFrames` возвращаем `true`, чтобы не беспокоиться о stack frames.

Теперь самое сложное — это реализовать метод `apply`. Для этого нам и нужен был заранее пропатченный класс, ведь вы не собирались писать байт-код с нуля 😅. 
С помощью [ByteEdit](https://github.com/SuspiciousActivity/ByteEdit) мы можем посмотреть оригинальный байт-код и модифицированный.

Итак, по шагам:
1. Вычислить именно наши изменения в байт-коде.
2. Найти, за что можно зацепиться в оригинальном байт-коде, чтобы вставить наши инструкции.

Например, в [PoweredRailCrashFix](https://github.com/By1337/PoweredRailCrashFix/blob/master/src/main/java/org/by1337/fix/nms/powered_rail_crash/BlockPoweredRailPatch.java) я вставлял инструкции `counter--;` перед всеми `return` инструкциями, а `if (counter > 5) { return; } else { counter++; }` в самое начало метода.

Не всегда это так просто, поэтому рекомендуется при создании патча редактировать код так, чтобы потом можно было без проблем найти нужный участок кода, куда надо вставить свои инструкции. Например, возле `return` инструкций, в начале метода, возле уникальных `ldc` инструкций или уникальных вызовов методов.

Что делать, если изменений много? Для этого есть способ 2.

## Способ 2

Если изменений много, то вручную редактировать байт-код будет очень долго и муторно. Поэтому воспользуйтесь любым способом, который предоставит вам NMS, желательно Paper, чтобы случайно не откатить их изменения. 
Этот способ может откатить изменения, которые вносили разработчики форка ядра, а также поломать другие патчи, которые модифицируют тот же класс.

1. Найдите нужный класс в ядре и скопируйте его в свой проект.
2. Внесите необходимые изменения.
3. Создайте следующий метод и поместите его в любой класс:

```java
public static InputStream getInputStream(String name) {
    if (ClassUtil.class.getClassLoader() instanceof PatcherClassLoader patcherClassLoader) {
        ZipEntry entry = patcherClassLoader.getJar().getJarEntry(name);
        if (entry != null) {
            try {
                return patcherClassLoader.getJar().getInputStream(entry);
            } catch (IOException ignore) {
                // Игнорируем исключение
            }
        }
    }
    throw new IllegalStateException("File not found! Path: " + name);
}
```

4. Создайте патч класс:

```java
@Patch
public class ExamplePatch implements Patcher {

    @Override
    public void apply(ClassNode classNode) {
        try (InputStream in = getInputStream("path/to/class.class")) {
            byte[] classBytes = in.readAllBytes();
            ClassNode patched = BytecodeHelper.readClass(classBytes);
            classNode.fields = patched.fields;
            classNode.methods = patched.methods;
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

    @Override
    public String targetClass() {
        return "target";
    }

}
```

Как видите, здесь мы читаем наш пропатченный класс и обновляем методы и поля в оригинальном классе.

**Важно: вы не можете из патчера загружать классы из ядра!** Лучше создайте многомодульный проект: пусть в одном модуле будут пропатченные классы, а в другом сам патчер, чтобы случайно не вызвать загрузку классов. 
Метод `getInputStream` нужен для того, чтобы случайно не вызвать загрузку нашего класса, который скорее всего вызвал бы загрузку других NMS классов. Достаточно всего лишь `Class<?> cl = NmsClass.class;`, чтобы Java загрузила класс в память и продолжила загружать все его зависимости.