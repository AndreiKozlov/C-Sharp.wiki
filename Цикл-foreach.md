Цикл foreach берет каждый элемент в коллекции и сохраняет его в локальной переменной для дальнейшей обработки внутри оператора. Для правильной работы тип локальной переменной должен соответствовать типу элемента коллекции. 
Цикл foreach можно использовать с массивами и списками, но особенно полезен он при работе со словарями, поскольку для работы ему не нужен числовой индекс.

## Список -> перебор
```c#
public class Test : MonoBehaviour {

    List<string> Friends = new List<string>()
    { "Andrei", "Denis", "Maksim", "Grisha", "Fedor" };

    void Start()
    {
        foreach (string friend in Friends) 
        {
            Debug.Log($"{friend} - на месте!");
        }
    }
}
```


## Словарь -> перебор
```c#
public class Test : MonoBehaviour {

    // создаем словарь
    Dictionary<string, int> itemInventory = new Dictionary<string, int>()
    {
        { "Potion", 5},
        { "Antidote", 7},
        { "Aspirin", 1}
    };

void Start()
    {
        // в цикле перебираем
        foreach (KeyValuePair<string, int> kvp in itemInventory) {
            Debug.Log($"Item: {kvp.Key} - {kvp.Value}g");
        }
    }
}
```

## Словарь -> перебор с if
```c#
public class Test : MonoBehaviour {

    private int gold = 100;

    // создаем словарь
    Dictionary<string, int> itemInventory = new Dictionary<string, int>()
    {
        { "Potion", 5},
        { "Antidote", 7},
        { "Aspirin", 1}
    };

void Start()
    {
        // в цикле перебираем
        foreach (KeyValuePair<string, int> kvp in itemInventory) {
            if (kvp.Value < gold)
            {
                Debug.Log($"У вас хватает денег на покупку: {kvp.Key} по цене {kvp.Value}g за штуку");
            }
        }
    }
}
```


