# Viessman-Api
Le code a été développé en php 7.
Les dépendances sont gérées via composer.
Le client Oauth est implémenté à l'aide la librairie PHPoAuthLib https://github.com/Lusitanian/PHPoAuthLib 
Le parsing Siren Json est fait avec /siren-php https://github.com/tomphp/siren-php
Le Main.php montre un simple exemple d'appel. Il suffit d'ajouter son user à la 1ère ligne de credentials.properties et son password à la 2ème ligne. Tout le reste de la partie Oauth se fait de façon transparente à l'instanciation de l'api.
La méthode getFeatures() permet de récupérer le tableau des features en json.
Les autres méthodes renvoie les valeurs directement.

`<?php`
`/**`
 `* Created by PhpStorm.`
 `* User: thetrueavatar`
 `* Date: 30/08/18`
 `* Time: 15:46`
 `*/`

`require __DIR__ . '/../vendor/autoload.php';`
`use Viessman\API\ViessmanAPI;`
`$credentials = file("../resources/credentials.properties");`
`$params=[`
    `"user"=>trim("$credentials[0]","\n"),`
    `"pwd"=>"$credentials[1]",`
    `"uri"=>"vicare://oauth-callback/everest"`
`];`
`$viessmanApi=new ViessmanAPI($params);`
`echo "Température extérieure ".$viessmanApi->getOutsideTemperature()."\n";`
`echo "Température boiler ".$viessmanApi->getBoilerTempertaure()."\n";`
`echo "Pente ".$viessmanApi->getSlope()."\n";`
`echo "Parallèle ".$viessmanApi->getShift()."\n";`

