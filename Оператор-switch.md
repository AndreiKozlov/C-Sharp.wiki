Аналог if-else


## Стандартный синтаксис
```c#
using UnityEngine;

public class Test : MonoBehaviour {

    private string _characterAction = "Attack";

    void Start()
    {
        switch (_characterAction) 
        {
            case "Heal":
                Debug.Log("Персонаж лечится");
                break;

            case "Attack":
                Debug.Log("Персонаж атакует");
                break;

            default:
                Debug.Log("Персонаж стоит");
                break;
        }
    }
}
```

## Провалы
```c#
using UnityEngine;

public class Test : MonoBehaviour {

    private int _diceRoll = 7;

    void Start()
    {
        switch (_diceRoll) 
        {
            case 7:
            case 15:
                Debug.Log("Сюда провалились");
                break;

            case 20:
                Debug.Log("Бросок на 20ку");
                break;

            default:
                Debug.Log("Значение по умолчанию");
                break;
        }
    }
}
```
Если значение переменной _diceRoll равно 7, то оператор switch попадет в первый case, который «провалится» и выполнит вариант 15, поскольку в нем отсутствуют блок кода и оператор break. 