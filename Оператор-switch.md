Аналог if-else

``````
using UnityEngine;

public class Test : MonoBehaviour {

    private string _characterAction = "Attack";

    void Start()
    {
        switch (_characterAction) 
        {
            case("Heal"):
                Debug.Log("Персонаж лечится");
                break;

            case ("Attack"):
                Debug.Log("Персонаж атакует");
                break;

            default:
                Debug.Log("Персонаж стоит");
                break;
        }
    }
}
``````