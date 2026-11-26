# Отчёт по лабораторной работе №5

### 1. Титульный лист

**Лабораторная работа №5**  
по дисциплине: «Объектно-ориентированное программирование»  
на тему: «Generics: универсальные структуры данных»

**Выполнил:**  
Студент группы ИИ21/1  
Снисаренко Матвей

---

### 2. Цель и задачи работы

**Цель работы:** освоить механизм обобщённого программирования (generics), научиться создавать параметризованные классы и методы, применять ограничители типов.

**Задачи работы:**

1. Изучить синтаксис обобщённых классов и методов.
2. Освоить ограничители типов (`extends`).
3. Научиться создавать универсальные структуры данных.
4. Понять механизм стирания типов (type erasure).

**Практическая часть (задание на паре):**

1. Реализовать обобщённый класс `Pair<A, B>` с полями `first` и `second`, конструктором и геттерами.
2. Реализовать обобщённый метод `swap`, меняющий местами два элемента в массиве любого типа.
3. Переписать `Pair` так, чтобы поля допускали только наследников `Comparable`; реализовать методы `min()` и `max()`.
4. Создать `Repository<T>` — минималистичное хранилище с методами `save(T)`, `findById(long)`, `delete(long)`, `findAll()`.

Источник: методические указания к лабораторной №5. Выполнена обязательная часть раздела «Задание на паре». Индивидуальный вариант не выполнялся. Модульные тесты в этой работе не создавались.

---

### 3. Краткое теоретическое введение

Generics (обобщения) позволяют писать классы и методы, параметризованные типом. Вместо приведения типов во время выполнения компилятор проверяет типы при сборке: `List<String>` не примет `Integer`, а при чтении элемента не нужен явный cast. Обобщённый класс объявляется как `class Pair<A, B>`, обобщённый метод — как `static <T> void swap(T[] array, int i, int j)`; параметр типа метода указывается перед возвращаемым типом.

Параметр типа можно ограничить: `<T extends Comparable<T>>` разрешает только типы, умеющие сравнивать себя с другими. Внутри такого класса вызов `compareTo` допустим без приведения. Запись `Comparable<? super T>` (wildcard с нижней границей) чуть гибче: допускает и тип, у которого `compareTo` объявлен в родителе. Обобщения работают только со ссылочными типами, поэтому вместо `int` используется `Integer`.

Java применяет type erasure (стирание типов): после компиляции параметры типа заменяются на границу (`Object` или `Comparable`), поэтому нельзя создать `new T()` или `new T[10]`, а `List<String>` и `List<Integer>` во время выполнения — один и тот же класс. Именно из-за этого `swap` принимает массив `T[]`, уже созданный вызывающим кодом.

---

### 4. Структура проекта и соответствие заданию

```text
lab05/
└── src/
    └── lab05/
        ├── Main.java
        ├── Pair.java
        └── Repository.java
```

| Требование | Реализация |
|---|---|
| Обобщённый `Pair<A, B>` с полями, конструктором, геттерами | `Pair.java`: `getFirst()`, `getSecond()` |
| Обобщённый `swap` для массива любого типа | `Main.swap(T[] array, int i, int j)` |
| Поля только `Comparable`, методы `min()` и `max()` | `Pair<A extends Comparable<? super A>, B extends Comparable<? super B>>`, статические `Pair.min(pair)` и `Pair.max(pair)` |
| `Repository<T>`: `save`, `findById`, `delete`, `findAll` | `Repository.java`, хранение в `LinkedHashMap<Long, T>` |

Решения, принятые при реализации:

- Поля `first` и `second` могут иметь разные типы (`A` и `B`), а сравнивать между собой можно только значения одного типа. Поэтому `min` и `max` реализованы как статические обобщённые методы для пары `Pair<T, T>`, где оба элемента одного типа `T`.
- `swap` — метод для ссылочных массивов (`Integer[]`, `String[]`); для `int[]` он не подходит, так как параметр типа не может быть примитивом.
- `Repository` сам выдаёт идентификаторы (счётчик с 1), поэтому на тип `T` не накладывается никаких ограничений и хранить можно любые объекты. `findById` возвращает `Optional<T>`, `delete` — `boolean`, `findAll` — копию списка, чтобы внешний код не менял внутреннее состояние.

---

### 5. Листинги программного кода с пояснениями

#### 5.1. `Pair.java`

Обобщённая пара с ограничением на `Comparable`. Методы `min` и `max` статические: у них свой параметр `T`, одинаковый для обоих элементов, что делает сравнение корректным.

```java
package lab05;

public class Pair<A extends Comparable<? super A>, B extends Comparable<? super B>> {
    private final A first;
    private final B second;

    public Pair(A first, B second) {
        this.first = first;
        this.second = second;
    }

    public A getFirst() { return first; }

    public B getSecond() { return second; }

    public static <T extends Comparable<? super T>> T min(Pair<T, T> pair) {
        return pair.first.compareTo(pair.second) <= 0 ? pair.first : pair.second;
    }

    public static <T extends Comparable<? super T>> T max(Pair<T, T> pair) {
        return pair.first.compareTo(pair.second) >= 0 ? pair.first : pair.second;
    }

    @Override
    public String toString() {
        return "(" + first + ", " + second + ")";
    }
}
```

#### 5.2. `Repository.java`

Хранилище на основе `LinkedHashMap`: сохраняется порядок добавления, поиск по идентификатору выполняется за O(1). Попытка сохранить `null` отклоняется.

```java
package lab05;

import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;

public class Repository<T> {
    private final Map<Long, T> storage = new LinkedHashMap<>();
    private long nextId = 1;

    public long save(T item) {
        if (item == null) {
            throw new IllegalArgumentException("Нельзя сохранить null");
        }
        long id = nextId++;
        storage.put(id, item);
        return id;
    }

    public Optional<T> findById(long id) {
        return Optional.ofNullable(storage.get(id));
    }

    public boolean delete(long id) {
        return storage.remove(id) != null;
    }

    public List<T> findAll() {
        return new ArrayList<>(storage.values());
    }
}
```

#### 5.3. `Main.java`

Содержит обобщённый метод `swap` и демонстрацию всех четырёх заданий.

```java
package lab05;

import java.util.Arrays;

public final class Main {
    private Main() { }

    public static <T> void swap(T[] array, int i, int j) {
        T tmp = array[i];
        array[i] = array[j];
        array[j] = tmp;
    }

    public static void main(String[] args) {
        Pair<String, Integer> book = new Pair<>("Чистый код", 2008);
        System.out.println("Pair<String, Integer>: " + book
                + ", first=" + book.getFirst() + ", second=" + book.getSecond());

        Integer[] numbers = {1, 2, 3, 4};
        String[] words = {"один", "два", "три"};
        swap(numbers, 0, 3);
        swap(words, 0, 2);
        System.out.println("swap Integer[]: " + Arrays.toString(numbers));
        System.out.println("swap String[]:  " + Arrays.toString(words));

        Pair<Integer, Integer> ints = new Pair<>(7, 3);
        Pair<String, String> strings = new Pair<>("яблоко", "арбуз");
        System.out.println("min" + ints + " = " + Pair.min(ints) + ", max = " + Pair.max(ints));
        System.out.println("min" + strings + " = " + Pair.min(strings)
                + ", max = " + Pair.max(strings));

        Repository<String> repo = new Repository<>();
        long a = repo.save("Книга A");
        long b = repo.save("Книга B");
        long c = repo.save("Книга C");
        System.out.println("save: id " + a + ", " + b + ", " + c);
        System.out.println("findById(2): " + repo.findById(2).orElse("не найдено"));
        System.out.println("delete(2): " + repo.delete(2));
        System.out.println("delete(2) повторно: " + repo.delete(2));
        System.out.println("findById(2): " + repo.findById(2).orElse("не найдено"));
        System.out.println("findAll: " + repo.findAll());
    }
}
```

---

### 6. Протокол работы программы

```text
Pair<String, Integer>: (Чистый код, 2008), first=Чистый код, second=2008
swap Integer[]: [4, 2, 3, 1]
swap String[]:  [три, два, один]
min(7, 3) = 3, max = 7
min(яблоко, арбуз) = арбуз, max = яблоко
save: id 1, 2, 3
findById(2): Книга B
delete(2): true
delete(2) повторно: false
findById(2): не найдено
findAll: [Книга A, Книга C]
```

<!-- ![Протокол работы программы](docs/images/program-output.png) -->

`swap` корректно работает как с `Integer[]`, так и с `String[]` без перегрузок и приведения типов. `min` и `max` выбирают элементы по естественному порядку: для чисел — по значению, для строк — лексикографически (`"арбуз"` меньше `"яблоко"`). Удалённая запись больше не находится, `findAll` возвращает оставшиеся объекты в порядке добавления.

---

### 7. Выписка из журнала применения ИИ

Использован ИИ-ассистент (Claude) для подготовки оформления отчёта и черновой реализации классов. Код был прочитан, запущен и проверен автором работы. Упомянутые в методичке YandexGPT и GigaChat фактически не использовались.

| Этап | Результат | Проверка и внесённые изменения |
|---|---|---|
| Анализ задания | Выделены четыре обязательные задачи | Индивидуальный вариант не добавлялся |
| `Pair` с ограничением `Comparable` | `min`/`max` как статические методы для `Pair<T, T>` | Учтено, что `A` и `B` могут быть разных типов и несравнимы между собой |
| `swap` и `Repository` | Обобщённый метод для массивов, хранилище на `LinkedHashMap` | Проверены работа с разными типами массивов, удаление и повторное удаление |
| Отчёт | README по образцу лабораторной №4 | Листинги сверены с исходниками |

---

### 8. Ответы на контрольные вопросы

**1. Что такое generics? Какую проблему они решают?**

Generics (обобщения) — механизм параметризации классов, интерфейсов и методов типами. До их появления универсальные структуры хранили `Object`: в `List` можно было положить что угодно, а при чтении требовалось явное приведение типа, и ошибка проявлялась только во время выполнения (`ClassCastException`). Generics переносят проверку типов на этап компиляции: `List<String>` не примет `Integer`, приведение не нужно, а один и тот же код (например, `Pair<A, B>` или `Repository<T>`) работает с разными типами.

**2. Что такое параметр типа? Какие соглашения об именовании существуют?**

Параметр типа — это «переменная типа» в угловых скобках (`<T>`), вместо которой при использовании подставляется конкретный ссылочный тип (`Repository<String>`). Параметры именуют одной заглавной буквой:

- `T` — Type, произвольный тип;
- `E` — Element, элемент коллекции (`List<E>`);
- `K` и `V` — Key и Value, ключ и значение (`Map<K, V>`);
- `N` — Number, числовой тип;
- `S`, `U` и далее — второй, третий и последующие типы, когда одной буквы `T` не хватает.

В этой работе для `Pair` использованы `A` и `B`, потому что у пары два независимых типа.

**3. Что такое ограничители типов (`extends`)?**

Ограничитель (bounded type) сужает множество допустимых типов-аргументов. Запись `<T extends Comparable<T>>` разрешает подставлять только типы, реализующие `Comparable`. За счёт этого внутри класса или метода можно вызывать методы границы (`compareTo`) без приведения типов. Слово `extends` здесь означает и наследование от класса, и реализацию интерфейса. Ограничений может быть несколько: `<T extends Number & Comparable<T>>`. В работе ограничитель применён в `Pair<A extends Comparable<? super A>, B extends Comparable<? super B>>`, чтобы `min()` и `max()` могли сравнивать элементы.

**4. Что такое стирание типов (type erasure)?**

После проверки типов компилятор удаляет информацию об обобщениях: параметр `T` в байт-коде заменяется на `Object` либо на свою границу (для `T extends Comparable<T>` — на `Comparable`), а где нужно, вставляются приведения типов. Поэтому во время выполнения `List<String>` и `List<Integer>` — один и тот же класс, нельзя проверить `instanceof List<String>`, нельзя создать массив обобщённого типа (`new T[10]`) и нельзя использовать примитивы в качестве параметров типа. Стирание сделано для обратной совместимости со старым кодом, написанным до Java 5.

**5. Можно ли создать экземпляр параметра типа (`new T()`)?**

Нельзя. Из-за стирания типов во время выполнения неизвестно, каким классом был `T`, а у `T` может не быть доступного конструктора без аргументов. Обходные пути:

```java
// 1. Передать фабрику
static <T> T create(Supplier<T> factory) {
    return factory.get();
}
String s = create(String::new);

// 2. Передать объект Class<T> и создать экземпляр через рефлексию
static <T> T create(Class<T> type) throws ReflectiveOperationException {
    return type.getDeclaredConstructor().newInstance();
}
```

Первый способ предпочтительнее: он безопаснее и проверяется компилятором. По этой же причине `Repository<T>` в работе не создаёт объекты сам, а только принимает готовые через `save(T)`.

---

### 9. Выводы по работе

Освоен механизм обобщённого программирования: реализованы обобщённые класс `Pair<A, B>`, метод `swap` и хранилище `Repository<T>`. Ограничение параметров типа через `Comparable` позволило безопасно сравнивать значения без приведения типов; для выбора минимума и максимума понадобилась пара с элементами одного типа, поэтому `min` и `max` сделаны статическими обобщёнными методами. Рассмотрено стирание типов и его последствия. Хранилище работает с любым ссылочным типом и не требует от него ни идентификатора, ни специального интерфейса. Модульные тесты и индивидуальный вариант в этой работе не выполнялись.

---

### 10. Список источников

1. Хорстманн К. *Java. Библиотека профессионала. Том 1.* — М.: Вильямс. — Глава 6 (Обобщения).
2. Oracle Java Tutorials: Generics. URL: https://docs.oracle.com/javase/tutorial/extra/generics/
3. Шилдт Г. *Java. Базовый курс.* — М.: Вильямс. — Глава 10 (Исключения).
4. Baeldung: Introduction to SLF4J. URL: https://www.baeldung.com/slf4j-logging-tutorial