## Leuke reacties

In deze stap voeg je pop-upberichten toe die de speler aanmoedigen.

![De commentaar-sprite.](images/sprite-comments.png){:width="150px"}

> [!TASK]
>
> Voeg een nieuwe sprite toe voor je reacties.
>
> ![Een nieuwe sprite tekenen.](images/sprite-paint.png){:width="250px"}

> [!TASK]
>
> Maak voor elk reactie een uiterlijk— je kunt woorden typen zoals "Zo lief!" of "Jammie!", of afbeeldingen gebruiken. Plaats de reactie op de gewenste plek.
>
> ![Kostuums maken voor de leuke reacties, één bericht per uiterlijk.](images/nice-comments.gif){:width="450px"}

> [!TASK]
>
> Voeg een `verdwijn`{:class="block3looks"} blok toe.
>
> ```blocks3
> when green flag clicked
> hide
> ```

> [!TASK]
>
> Maak in het menu `Variabelen`{:class="block3variables"} een nieuwe variabele aan en geef deze de naam `klikkenteller`{:class="block3variables"}.
>
> ```blocks3
> when green flag clicked
> hide
> +set [klikkenteller v] to (0)
> ```

> [!TASK]
>
> Voeg een `herhaal`{:class="block3control"} lus toe die de teller continu controleert. Wanneer de `klikkenteller`{:class="block3variables"} boven de `19` komt, toont de reactie zijn volgende uiterlijk, wacht een paar seconden, verdwijnt vervolgens en herstart de teller.
>
> ```blocks3
> when green flag clicked
> set [klikkenteller v] to (0)
> hide
> +forever
> if <(klikkenteller) > (19)> then
> next costume
> show
> wait (2) seconds
> set [klikkenteller v] to (0)
> hide
> end
> end
> ```

> [!TASK]
>
> Voeg een `start geluid ()`{:class="block3sound"} blok toe en kies een leuk geluid uit de geluidsbibliotheek voor wanneer de reactie verschijnt.
>
> ```blocks3
> when green flag clicked
> set [klikkenteller v] to (0)
> hide
> forever
> if <(klikkenteller) > (19)> then
> next costume
> show
> +start sound (Wand v)
> wait (2) seconds
> set [klikkenteller v] to (0)
> hide
> end
> end
> ```

> [!TASK]
>
> Selecteer de **toppings** sprite.
>
> ![De toppings-sprite.](images/sprite-toppings.png){:width="150px"}

> [!TASK]
>
> Voeg een `verander () met ()`{:class="block3variables"} blok toe zodat de `klikkenteller`{:class="block3variables"} elke keer dat er een topping wordt gestempeld met `1` wordt verhoogd.
>
> ```blocks3
> if <touching color [#7d3a1f]?> then
> play sound (Pop v) until done
> stamp
> +change [klikkenteller v] by (1)
> end
> ```

**Test:** Klik op de groene vlag en versier maar. Je ziet dan leuke reacties verschijnen die je aanmoedigen.
