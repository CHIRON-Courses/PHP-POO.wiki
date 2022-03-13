# [L'héritage](https://www.php.net/manual/fr/language.oop5.inheritance.php)

Une classe peut hériter d'une autre avec le mot clef `extends`. Elle peut **accéder à l'ensemble des propriétés et
méthodes qui ne sont pas private**.

L'héritage permet de `factoriser` des fonctionnalités dans la classe parente et pouvoir les utiliser dans plusieurs
classes enfants. Il n'est possible d'étendre que d'une seule classe parente.

## Déclaration

```php
class Personne
{
}

class Apprenant extends Personne
{
}
```

----------

## Propriété et méthode

Si le parent possède des propriétés ou des méthodes, ils peuvent être invoqués depuis une classe enfant. On dit que la
classe enfant hérite des propriétés et des méthodes de la classe parente.

```php
class Personne
{
    public $message = 'Je suis une personne';

    function ditBonjour()
    {
        echo 'Bonjour';
    }
}

class Apprenant extends Personne
{
}

$obj = new Apprenant();
$obj->ditBonjour(); // Bonjour
echo $obj->message; // Je suis une personne
```

Une classe enfant peut surcharger une méthode de la classe parente pour redéfinir sa fonctionnalité. Pour cela, elle
doit la redéclarer avec le même nom que dans la classe parente.

```php
class Personne
{
    public $message = "Je suis";

    function ditMessage()
    {
        echo $this->message . " une personne";
    }
}

class Apprenant extends Personne
{
    public $nom = "John Doe";
    
    function ditMessage()
    {
        echo $this->message . " " . $this->nom;
    }
}

$obj = new Apprenant();
$obj->ditMessage(); // Je suis John Doe
```

--------

## Constructeur

Si l'enfant possède un constructeur, il sera invoqué. Si le parent possède un constructeur et que l'enfant ne l'a pas
déclaré il sera invoqué.

En présence des deux constructeurs, il faut invoquer le constructeur `parent` depuis l'enfant afin qu'il puisse
initialiser l'objet correctement.

```php
class Personne
{
    public $message;

    function __construct($message)
    {
        $this->message = $message;
    }
}

class Apprenant extends Personne
{
    public $nom;

    function __construct($message, $nom)
    {
        parent::__construct($message);
        $this->nom = $nom;
    }
}

$obj1 = new Apprenant("Je suis", "John Doe");
echo $obj1->message; // Je suis
echo $obj1->nom; // John Doe

$obj2 = new Apprenant("Je suis", "Yoda");
echo $obj2->nom; // Yoda
echo $obj2->message; // Je suis
```
