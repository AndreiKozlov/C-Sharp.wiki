### Пример 1
``int gold = Random.Range(10,100);`

`Debug.Log(gold);`

`if (gold > 50) `
`{`
    `Debug.Log("Золота больше: 50");`
`} `
`else if (gold < 15) `
`{`
    `Debug.Log("Золота меньше: 15");`
`} `
`else `
`{`
    `Debug.Log($"Золота в кармане: {gold}");`
`}``