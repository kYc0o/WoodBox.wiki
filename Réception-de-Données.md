Dans le dossier reception _xbee, vous trouverez le code permettant d'avoir les données et des retranscrirez dans un fichier .json.

# Char *time file()
Cette fonction permet d'obtenir l'heure et le temps en format ISO8601 en utilisant la fonction stftime et le buffer.

## void create _json(char *star)
Fonction permettant de créer le fichier .json en récupérant les données de la sortie standard.

### Void	main()
Permets d'ouvrir le TYYUSB0 du XBEE (attention il faut utiliser soudo quand l'on souhaite exécuter le binaire).
Elle utilise le get_next_line qui est une fonction qui permet de récupérer chaque ligne de chaque fichier ou donné envoyé, le retour du get_next_line est stocké dans le char *star.
Tout le monde peut améliorer ou réutiliser ce code il est Open Source et le restera