# Examen Formatif

## Types et valeurs (4 points)

Soit le code Kotlin suivant :

```kotlin
fun main(){
    val distributionEtoiles = mapOf<Int,Int>(1 to 6, 2 to 10, 3 to 3)

    val a = distributionEtoiles[3] ?: 0
    val b = "${a - 3}"
    val c = b[0] == '0'
    val d = 9 + 5 / 2
}
```

Pour les variables suivantes, indiquez la valeur obtenue et le type inféré par Kotlin.

```
a valeur :                     type :
b valeur :                     type :
c valeur :                     type :
d valeur :                     type :
```

## Trace

```kotlin
fun main() {
    
    var total = 0

    var additionner = {a: Int, b: Int -> a + b}
    var soustraire = {a: Int, b: Int -> a - b}

    for(i in 1..4)
    {
        if(i % 2 == 0)
        {
            total = additionner(total, i)
        }
        else
        {
            total = soustraire(total, i)
        }
    }

    println("Total est : $total")
}
```

Critères d'évaluation :

- **6 points** - Seules les instructions réellement exécutées apparaissent, et dans le bon ordre.
- **6 points** - Les effets de chaque instruction sont juste, et **le contexte d'exécution est complet**.
- **2 points** - La pile d'appels est correctement décrite pour chaque instruction.

Espace de réponse :

```













































```

## Compose vers dessin (6 points)

À partir du code fourni, dessinez l'interface graphique de l'activité en mode portrait.

Votre dessin doit représenter fidèlement la disposition des éléments graphiques. Identifiez clairement :
- le *padding* appliqué aux éléments, en indiquant les valeurs correspondantes ;
- le ratio de l'espace attribué à chaque élément, lorsque celui-ci est défini dans le code.

**3 points** Les ratios et les valeurs de *padding* sont correctement représentés.

**3 points** Les éléments graphiques sont correctement représentés et disposés dans l'interface.


```kotlin
@Composable
fun ADessiner() {
    Row(
        modifier = Modifier
            .fillMaxSize()
            .padding(10.dp)
            .background(Color.Yellow)
    ) {
        Column(
            modifier = Modifier
                .fillMaxHeight()
                .weight(1f)
                .padding(10.dp)
                .background(Color.Magenta),
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text("Question 1")

            Button(
                onClick = {}
            ) {
                Text("Valider")
            }
        }

        Column(
            modifier = Modifier
                .fillMaxHeight()
                .weight(2f)
                .padding(10.dp)
                .background(Color.Cyan)
        ) {
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .weight(1f)
                    .background(Color.Gray),
                horizontalArrangement = Arrangement.Center,
                verticalAlignment = Alignment.Bottom
            ) {
                Text("Gauche")
                Text("Droite")
            }

            Spacer(modifier = Modifier.weight(1f))
        }
    }
}
```


```






























```