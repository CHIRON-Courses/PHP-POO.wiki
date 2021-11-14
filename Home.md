# Introduction à la Programmation Orientée Objet

La programmation orientée objet (POO) est un paradigme de programmation informatique. Elle consiste en la définition et
l'interaction de briques logicielles appelées objets.

> Un objet représente un concept, une idée ou toute entité du monde physique, comme une voiture, une personne ou encore
> une page d'un livre. Il possède une structure interne et un comportement, et il sait interagir avec ses pairs.

Il s'agit donc de représenter ces objets et leurs relations.

L'interaction entre les objets via leurs relations permet de concevoir et réaliser les fonctionnalités attendues, de
mieux résoudre le ou les problèmes. Dès lors, l'étape de modélisation revêt une importance majeure et nécessaire pour la
POO. C'est elle qui permet de transcrire les éléments du réel sous forme virtuelle.

La programmation par objet consiste à utiliser des techniques de programmation pour mettre en œuvre une conception basée
sur les objets.

## Déclaration d'une classe

Une classe contient des propriétés et des méthodes.

```php
class Personne
{
}
```

----------

## Instanciation d'une classe

Un objet est une `instance` de classe.

```php
$pers = new Personne();
```

----------

## Méthode d'une classe

### Déclaration

```php
class Personne
{
    function ditBonjour(): void
    {
        echo 'Bonjour';
    }
}
```

### Utilisation

```php
$pers = new Personne();
$pers->ditBonjour(); // Bonjour
```

----------

## Propriété d'une classe

### Déclaration

```php
class Personne
{
    $message = 'Je suis une personne';
}
```

### Utilisation

Le mot clef `$this` correspond à l'objet en cours de manipulation.

```php
class Personne
{
    $message = 'Je suis une personne';

    function ditMessage(): void
    {
        echo $this->message;
    }
}

$pers = new Personne();
echo $pers->message; // Je suis une personne
$pers->ditMessage(); // Je suis une personne
```

----------

## Valeur de retour d'une méthode

### Déclaration

```php
class Personne
{
    function maMethode()
    {
        return [expression = null];
    }
}
```

L'instruction return renvoie la valeur de l'expression qui lui succède et met fin à l'exécution des instructions d'une
méthode. L'expression de retour est optionnelle et sa valeur par défaut est null.

### Utilisation

```php
class Personne
{
    function ditBonjour()
    {
        return 'Bonjour';
    }
}

$pers = new Personne();
echo $pers->ditBonjour(); // Bonjour
```

----------

## [L'opérateur objet nullsafe](https://www.php.net/manual/fr/language.oop5.basic.php#language.oop5.basic.nullsafe)

À partir de PHP 8.0.0, les méthodes et propriétés peuvent aussi être accédés avec l'opérateur nullsafe `?->`.
L'opérateur nullsafe fonctionne à l'identique que l'accès de propriétés ou méthodes comme si dessus, à l'exception que
si l'objet qui est déréférencé est null alors null sera retourné au lieu de lancer une exception. Si le déréférencement
fait par d'une chaîne, le reste de la chaîne est ignoré.

L'effet est similaire à entourer chaque accès par une vérification avec `is_null()` d'abord, mais plus compact.

```php
// À partir de PHP 8.0.0, cette ligne:
$result = $repository?->getUser(5)?->name;

// Est équivalente à bloc de code suivant :
if (is_null($repository)) {
    $result = null;
} else {
    $user = $repository->getUser(5);
    if (is_null($user)) {
        $result = null;
    } else {
        $result = $user->name;
    }
}
```
