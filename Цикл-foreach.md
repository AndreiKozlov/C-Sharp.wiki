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

