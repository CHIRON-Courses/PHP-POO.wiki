# Le typage en orienté objet

Depuis PHP 7.0, le typage est grandement renforcé. Typer des propriétés ou des méthodes permet d'éviter toute une série
d'évaluations pour savoir si la valeur de ces variables contient bien le type attendu.

Outre le fait que de limiter à un type prédéfini, il annonce aux personnes qui utiliseront notre code que la valeur
attendu est de ce type.

## Des propriétés

```php
class Personne
{
    protected string $message = 'Je suis une personne';
}
```

## Des méthodes

### Des paramètres

```php
class Personne
{
    protected string $message;
    
    public function __construct(string $message) {
        $this->message = $message;
    }
}
```

### De la valeur de retour

```php
class Personne
{
    protected string $message = 'Je suis une personne';
    
    public function ditBonjour(): void
    {
        echo 'Bonjour';
    }
    
    public function getMessage(): string
    {
        return $this->message;
    }
}
```

----------

# Le type d'union

Depuis PHP 8.0.0, il est possible de faire une déclaration de type d'union qui accepte les valeurs de plusieurs types
différents au lieu d'un seul type. Les types d'union sont spécifiés en utilisant la syntaxe `Type1|Type2`.

```php
class Personne
{
    protected string|array $message;
    
    public function __construct(string|array $message) {
        $this->message = $message;
    }
    
    public function getMessage(): string|array
    {
        return $this->message;
    }
}
```

## Le type d'union nullable

Le type `null` est supporté en tant qu'union, tel que `Type1|Type2|null` peut être utilisé pour créer une union
nullable. La notation existante `?Type` est considérée comme un raccourci pour le cas commun `Type|null`.

```php
class Personne
{
    protected ?string $message;
    
    public function __construct(string|null $message) {
        $this->message = $message;
    }
    
    public function getMessage(): ?string
    {
        return $this->message;
    }
}
```

> **Attention** : `null` ne peut être utilisé comme type autonome.

----------

# [L'opérateur objet nullsafe](https://www.php.net/manual/fr/language.oop5.basic.php#language.oop5.basic.nullsafe)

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

----------

# [Promotion du Constructeur](https://www.php.net/manual/fr/language.oop5.decon.php#language.oop5.decon.constructor.promotion)

À partir de PHP 8.0.0, les paramètres du constructeur peuvent être promu pour correspondre à une propriété de l'objet.
Il est très commun pour les paramètres d'un constructeur d'être assigné à une propriété sans effectuer d'opérations
dessus. La promotion du constructeur fournie un raccourci pour ce cas d'utilisation.

```php
class Personne
{
    public function __construct(protected string $message)
    {
    }
}
```

```php
$pers = new Personne("Hello");
echo $pers->message;
```

> Vous le remarquerez plus tard qu'avec Symfony il ne sera pas possible de faire de la promotion dans le constructeur.
