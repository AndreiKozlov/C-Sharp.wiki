## Стандартный пример
```c#
int gold = Random.Range(10,100);

Debug.Log(gold);

if (gold > 50) {
    Debug.Log("Золота больше: 50");
} 
else if (gold < 15) {
    Debug.Log("Золота меньше: 15");
} 
else {
    Debug.Log($"Золота в кармане: {gold}");
}
```

## True False
```c#
bool door = false;
string weapon = "Pistol";

if (!door) {
    Debug.Log("Дверь закрыта");
}

if (weapon != "Plank") {
    Debug.Log("В руках пистолет");
}
```

## Вложенные условия
```c#
bool WeaponEquipped = true;
string WeaponType = "Pistol";

if (WeaponEquipped) 
{
    if (WeaponType == "Pistol") 
    {
        Debug.Log("Враг вооружен пистолетом");
    }
}
else 
{
    Debug.Log("Враг без оружия");
}
```

## Сложные условия
AND (и) **&&** отработает если оба условия истины

OR (или) **||** отработает если одно из условий истина
```c#
bool WeaponEquipped = true;
string WeaponType = "Pistol";

if (WeaponEquipped && WeaponType == "Pistol") 
{
    Debug.Log("Враг вооружен пистолетом");
}
else 
{
    Debug.Log("Враг без оружия");
}
```

## Example
```c#
using Unity.VisualScripting;
using UnityEngine;

public class Test : MonoBehaviour {

    private bool _pureOfHeart = true;
    private bool _hasSecretIncantation = false;
    private string _rareItem = "Meat";

    void Start()
    {
        OpenTreasureChamber();
    }

    public void OpenTreasureChamber() 
    {
        if (_pureOfHeart && _rareItem == "Meat")
        {
            Debug.Log("It's log first block if-else");

            if (!_hasSecretIncantation)
            {
                Debug.Log("It's log the second block if-else");
            }
            // можно добавить else
        }
        // можно добавить else
    }
}
```