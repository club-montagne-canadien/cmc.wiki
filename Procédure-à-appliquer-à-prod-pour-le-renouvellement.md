1. Modifier les 2 produits pour mettre : 
    - Rôle = Membre CMC Actif
    - License duration limité, 1 ans
2. Aller mettre manuellement dans la BD l'expiration au 31 janvier 2015 : 
    - UPDATE `dr1_commerce_license` SET `expires`=1422766799,`expires_automatically`=1 WHERE status=2
3. Enlever les licenses assignées à l'usager visiteur : 
    - DELETE FROM `dr1_commerce_license` WHERE uid=0
4. Détruire les licenses sans usager et doublons à partir de la page de gestion des licenses : 
    - admin/commerce/licenses/list?uid=&title=&type=All&page=4&&order=name&sort=desc
