# Architecture DAO

L'architecture DAO est un autre `design pattern`, il propose de regrouper les accès aux données persistantes dans des
classes à part, plutôt que de les disperser.

> Il s'agit surtout de ne pas écrire ces accès dans les classes "métier", qui ne seront modifiées que si les règles de gestion métier changent.

Il vient ainsi compléter le modèle MVC.

## Utilisation

```php
class ApprenantDao
{
    public function getAll(): array
    {
        $options = [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION];
        $pdo = new PDO('databaseServerName', 'databaseUser', 'databasePassword', $options);
        $stmt = $pdo->prepare("SELECT * FROM apprenant");
        $stmt->execute();
        return $stmt->fetchAll(PDO::FETCH_CLASS, Apprenant::class);
    }

    public function getById(int $id): Apprenant
    {
        $options = [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION];
        $pdo = new PDO('databaseServerName', 'databaseUser', 'databasePassword', $options);
        $stmt = $pdo->prepare("SELECT * FROM apprenant WHERE id = :id");
        $stmt->execute([
            ":id" => $id
        ]);
        return $stmt->fetchObject(Apprenant::class);
    }
}
```

----------

## [Force de l'objet dans le modèle DAO](https://fr.wikipedia.org/wiki/Objet_d%27acc%C3%A8s_aux_donn%C3%A9es)

L'utilisation du DAO permet de s'abstraire de la façon dont les données sont stockées au niveau des objets métier.
Ainsi, le changement du mode de stockage ne remet pas en cause le reste de l'application. En effet, seules ces classes
dites "techniques" seront à modifier (et donc à re-tester). Cette souplesse implique cependant un coût additionnel, dû à
une plus grande complexité de mise en œuvre.
