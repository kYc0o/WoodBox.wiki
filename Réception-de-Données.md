Dans le dossier reception_xbee, vous trouverez le code permettant d'avoir les données et de les de les retranscrires dans un fichier .json.

# char  *time_file()
Cette fonction permet d'obtenir l'heure et le temps en format ISO8601 en utilisant la fonction stftime et le buffer.

## void	create_json(char *str)
Fonction permettant de créer le fichier .json en récupérant les données de la sortie standard.

### void	main()
Permet d'ouvrir le TYYUSB0 du XBEE (attention il faut utiliser sudo quand l'on souhaite executer le binaire).
Elle utilise le get_next_line qui est une fonction qui permet de récupérer chaque ligne de chaque fichier ou donnée envoyé, le retour du get_next_line est stocké dans le char *str.

Tout le monde peut améliorer ou réutiliser ce code il est opensource et le restera