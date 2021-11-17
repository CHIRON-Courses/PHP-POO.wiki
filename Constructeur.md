# [Le constructeur](https://www.php.net/manual/fr/language.oop5.decon.php)

## Déclaration

```php
class Personne
{
    public $message;

    function __construct()
    {
        $this->message = "Bonjour";
    }
}
```

Le constructeur est invoqué lors de la construction de l'objet, il est intéressant pour toute `initialisation` de
propriété déclarée.

```php
$pers = new Personne();
echo $pers->message; // Bonjour
```

----------

## Argument d'un constructeur

```php
class Personne
{
    public $message;

    function __construct($message)
    {
        $this->message = $message;
    }
}
```

Il est encore plus intéressant de pouvoir initialiser les propriétés d'un objet dynamiquement en les passant en argument
lors de son instanciation.

```php
$pers = new Personne("Salut");
echo $pers->message; // Salut
```

----------

# [Le destructeur](https://www.php.net/manual/fr/language.oop5.decon.php#language.oop5.decon.destructor)

PHP possède un concept de destructeur similaire à celui d'autres langages orientés objet, comme le `C++`. La méthode
destructeur est appelée dès qu'il n'y a plus de référence sur un objet donné, ou dans n'importe quel ordre pendant la
séquence d'arrêt.

```php
class Personne
{
    function __destruct()
    {
        echo "Destruction de l'objet de la classe " . __CLASS__;
    }
}
```

Le destructeur sera appelé même si l'exécution du script est stoppée en utilisant la
fonction [exit](https://www.php.net/manual/fr/function.exit.php).

```php
$pers = new Personne();
exit; // Destruction de l'objet de la classe Personne
```
