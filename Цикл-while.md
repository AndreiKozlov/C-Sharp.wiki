**Цикл while** аналогичен оператору if в том смысле, что выполняется до тех пор, пока истинно одно выражение или условие. Сравнение значений и логические переменные могут использоваться в качестве условий while, и их можно изменять с помощью оператора NOT.


**Синтаксис цикла while гласит:** _«Пока мое условие истинно, пусть этот блок кода выполняется бесконечно»_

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


