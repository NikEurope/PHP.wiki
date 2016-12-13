PHP WIKI


TEST

[Apprendre le PHP](https://www.youtube.com/watch?v=8Lx8BCOq760&index=2&list=PLbLDQI0AILjIKXJLwu8X9SfhmklWpVhUz)


``<?php`

`// 1 Premier texte afichage`


`echo "Hello SIMPLON \"SIMPLON\"!<br />";`




// 2 Variable


$prenom = "Nik";

echo $prenom;

echo " <br />";
echo " <br />";



// 3 Une chaîne de caractères ( string, qui signifie « chaîne » en anglais )

$texte = "blabla";
$chiffre =15;
$virgule = 10.5;
$booleen = true;

$note =10;
$note =15;

// 4

$note1 = 10;
$note2 = 15;

$somme = 10 + 15;

echo $somme;


echo " <br />";
echo " <br />";

$note1 = 10;
$note2 = 15;

$somme = $note1 + $note2 + 10;
echo $somme;

echo " <br />";
echo " <br />";


// 5


$prenom ="Nik";


echo "Bonjour";
echo " Je suis ".$prenom. " Bienvebue sur mon site web !";


echo " <br />";
echo " <br />";



// 6 PHP functions :


$aire = aire(10,20);
//echo $aire;

function aire($largeur,$longuer)
{
   $total = ($largeur*2)+($longuer*2);
   return $total;
}


// Boutons


function boutonSubmit()
{
  $html = '<a href="http://prroo.com/"><input type="submit" value="Envoyer"></a>';
  return $html;
}
echo boutonSubmit();
echo boutonSubmit();
echo boutonSubmit();
echo boutonSubmit();


echo " <br />";
echo " <br />";
?>


<!-- // 7 conditions -->
</br>

<?php

$sexe ="homme";

if($sexe=="homme")
{
  echo "Salut Homme";
}
else
{
  echo "Salut Famme";
}
echo "<br \>"

?>

</br>

<!-- // 8 conditions -->

<?php

$note = 13;

if($note<=5)
{
echo "Pas bien";
}
else if($note<=10)
{
echo "Bien";
}
else if($note<=20)
{
echo "Tres bien !";
}
?>
</br>
</br>

<!-- // 8 conditions  2 -->

<?php

$sage = "non";
$note = 14;

if ($note<=10 && $sage=="non")
{
  echo "Pas bien";
}
else
{
  echo "Bravo !";
}
?>

</br>
</br>

<!-- // 8 conditions  SWITCH  3  Valeur  >>> Action -->

<?php

$note = 20;

switch ($note) {
case 0 : echo "C'est nul";
break;
case 1 : echo "C'est 1";
break;
case 20 : echo "C'est 20  et Plus";
break;
default : echo "La note n'est pas correcte";
}
?>




<!-- // 9 conditions -->
`


Formulaire PHP

<form action="ajout.php" method="get">
    <input type="text" name="prenom">
    <input type="text" name="nom">
    <input type="text" name="mail">
    <button>Ajouter</button>
</form>

Côté PHP, le traitement peut se faire une fois les variables récupérer via $_GET

`if( isset($_GET['nom']) && isset($_GET['prenom'])){`
    `$connexion = mysqli_connect('localhost', 'root','secret') or die('Erreur de connexion BDD');`
    `$requete = "INSERT INTO auteurs(`id`,`nom`,`prenom`,`mail`) ";`
    `$resultat = mysqli_query($connexion, $requete) or die ('Erreur de requête BDD');`
    `echo $requete === true ? 'Le nouvel auteur a bien été ajouté' : 'Oooops :(';`
`} else {`
    `echo 'Données invalides';`
`}`





[PHP Dates](http://php.net/manual/fr/function.date.php)

PHP/MySQL : Gestion de date

PHP

    Datetime Format de date

`define( "B", "<br/>" );`

`$date = new DateTime();`
`echo $date->format('D-M-Y').B;`

`$date = new DateTime('2012/12/31');`
`echo $date->format('d-M-Y H:i:s').B;`

`$date = new DateTime('01/12/2012 00:01:03');`
`echo $date->format('d-m-Y H:i:s').B;`

    Timestamp : entier représentant le nb de sec écoulées depuis 1/1/1970 MYSQL sait traiter les timestamps

MYSQL

    YEAR
    DATE
    TIME
    DATETIME
    TIMESTAMP

`SELECT id, titre FROM articles WHERE publication_date = "2016-04-01";`
`SELECT id, titre FROM articles WHERE last_update >= "2016-04-01 11:28:32";`

`UPDATE articles SET last_update = NOW();`

:memo Dates en SQL - OC

PHP/MYSQL

    Stockage en DATETIME

`$mysqldate = date( 'Y-m-d H:i:s', $phpdate );`
`$phpdate = strtotime( $mysqldate );`











