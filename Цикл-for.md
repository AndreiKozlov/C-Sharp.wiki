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


## Создание списка с значениями
```c#
List<string> Members = new List<string>() {"Andrei", "Denis", "Maksim" };
```


## Количество элементов в списке
```c#
Debug.Log($"Количество игроков: {Members.Count}");
```


## Добавление элемента в список
**метод Add** - добавляет новый элемент в конец списка
```c#
Members.Add("Fedor");
```

**метод Insert** - добавляет новый элемент по индексу
```c#
Members.Insert(1, "Oleg");
```


## Удаление элемента
**по индексу
```c#
Members.RemoveAt(0);
```

**по значению
```c#
Members.Remove("Oleg");
```