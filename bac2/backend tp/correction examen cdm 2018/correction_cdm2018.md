# cdm 2018
creation de idex.php
<?php require_once '_connexionBD.php';?>

## etape 1: Affichez dynamiquement les 16 premières équipes du classement du championnat de 2018 : la position, le drapeau, le nom du pays. Un dossier d’images est fourni avec l’examen. Les 3 premiers pays du classement sont affichés en gras.

voir photo pour les balises html au debut

### creation de la requete
	<?php
$req_classement=$bd->prepare('
				SELECT p.code, p.place, e.pays
				FROM participations p
				INNER JOIN equipes e ON e.code=p.code
				WHERE annee=2018
				ORDRER BY p.place ASC
				LIMIT 16;
				')
$req_classement->execute()
echo'<ul>'
while($equipe = $req_classement->fetchAll()){
	echo'<li>',$equipe['place'];
	echo 'im src="flags/', $equipe['code'],'.webp" alt="">';
}

?>


## etape 2: si il y a 2 jouers avc le mm nombre de buts on travail en fonction du classement final des equipes d'ou mbappé avant lukaku

<section>
<h2> MEILLEURS BUTEURS</h2>
<?php
	$req_buteurs = $bd->prepare('
					SELECT j.nom, j.equipe,COUNT(b.id_but) as nb_buts
					FROM jouers j
					INNER JOIN buts b ON b.id_joueur=j.id_joueur
					INNER JOIN participations p ON p.code=j.equipe
					WHERE b.penalty =0 AND b.contre_son_camp
					GROUP BY j.id_jouer
					HAVING nb_buts >=3
					ORDER BY nb_buts DESC, p.place ASC
					
					')
	$req_buteurs->execute();
	echo '<ul>';
	while($equipe = $req_classement->fetchAll()){
	echo'<li>',$equipe['place'];
	echo 'im src="flags/', $equipe['code'],'.webp" alt="">';
?>
</section>



pour count il faut un champ unique
on veut un regroupemt avc le id car c'est une cle primaire et c'est pas ambigu
avc un regroupement et une fonction d'agregation on utilise having et pas where 



## etape 3 et : voir photos

pour le message d'erreur aller en mode inspection et ctrl + u pour afficher le code

dans l'etape 4 rendre les pays cliquables

question à l'ecrit sur la securisation sur les fonctions get et post

pour ne pas laisser les codes juste affichées comme ca on va utiliser liste blanche (?)