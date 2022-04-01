# Sources de données

Nous avons principalement recherché des données au format _geoJson_ disponibles sur [l'Open Data de Lyon](https://data.grandlyon.com/) pour les couches sur les bâtiments et la végétation. Nous avons également rechercher sur la BDTopo des données sur la voirie et plus précisément si il y a avait des informations sur les voies piétonnes
 
# Formatage 

Les différentes données importées étaient toutes au format _géoJson_. Afin de pouvoir les utilisées dans la suite grâce aux fonctionnalités de Python, nous les avons converties en _GeoDataFrame_ utilisable grâce à l'extension _GeoPandas_ de Python