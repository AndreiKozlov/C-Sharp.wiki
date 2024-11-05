Цикл foreach берет каждый элемент в коллекции и сохраняет его в локальной переменной для дальнейшей обработки внутри оператора. Для правильной работы тип локальной переменной должен соответствовать типу элемента коллекции. 
Цикл foreach можно использовать с массивами и списками, но особенно полезен он при работе со словарями, поскольку для работы ему не нужен числовой индекс.

## Перебор списка
```c#
public class Test : MonoBehaviour {

    List<string> Friends = new List<string>()
    { "Andrei", "Denis", "Maksim", "Grisha", "Fedor" };

    void Start()
    {
        for (int i = 0; i < Friends.Count; i++)
        {
            Debug.Log($"Индекс списка: {i} -> значение: {Friends[i]}");
        }
    }
}
```


## Перебор списка с условием и выходом
```c#
public class Test : MonoBehaviour {

    List<string> Friends = new List<string>()
    { "Andrei", "Denis", "Maksim", "Grisha", "Fedor" };

    void Start()
    {
        for (int i = 0; i < Friends.Count; i++)
        {
            Debug.Log($"Индекс списка: {i} -> значение: {Friends[i]}");
            if (Friends[i] == "Denis") // условие
            {
                Debug.Log("Денис в списке");
                break; // прекращаем цикл
            }
        }
    }
}
```

