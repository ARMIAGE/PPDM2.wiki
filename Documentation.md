# Fonctions
## Fonction d'insertion et de traitement de documents 
### f_insert_file_rel122
insert_file_rel122(**chemin_accès_fichier**)
return **matrice**

_Fonction qui permet d'insérer le fichier rel122 et qui le traite de manière à sortir une matrice de 3 colonnes (word1, word2, coefficient de similarité). Le coefficient de similarité est compris entre 0 et 1._

### f_insert_file_simlex999
insert_file_simlex999(**chemin_accès_fichier**)
return **matrice**

_Fonction qui permet d'insérer le fichier Simlex999 et qui le traite de manière à sortir une matrice de 3 colonnes (word1, word2, coefficient de similarité). Le coefficient de similarité est compris entre 0 et 1._

### f_insert_file_mturk771
insert_file_mturk771(**chemin_accès_fichier**)
return **matrice**

_Fonction qui permet d'insérer le fichier MTURK-771 et qui le traite de manière à sortir une matrice de 3 colonnes (word1, word2, coefficient de similarité). Le coefficient de similarité est compris entre 0 et 1._

### f_insert_file_mc
insert_file_mc(**chemin_accès_fichier**)
return **matrice**

_Fonction qui permet d'insérer le fichier mc et qui le traite de manière à sortir une matrice de 3 colonnes (word1, word2, coefficient de similarité). Le coefficient de similarité est compris entre 0 et 1._

### f_insert_file_UMNRS_similarity
insert_file_UMNRS_similarity(**chemin_accès_fichier**)
return **matrice**

_Fonction qui permet d'insérer le fichier UMNSRS_similarity et qui le traite de manière à sortir une matrice de 3 colonnes (word1, word2, coefficient de similarité). Le coefficient de similarité est compris entre 0 et 1._

### f_insert_file_rg.py
insert_file_rg(**chemin_accès_fichier**)
return **matrice**

_Fonction qui permet d'insérer le fichier rg et qui le traite de manière à sortir une matrice de 3 colonnes (word1, word2, coefficient de similarité). Le coefficient de similarité est compris entre 0 et 1._

### f_insert_file_wordsim
insert_file_wordsim(**chemin_accès_fichier**)
return **matrice**

_Fonction qui permet d'insérer le fichier wordsim et qui le traite de manière à sortir une matrice de 3 colonnes (word1, word2, coefficient de similarité). Le coefficient de similarité est compris entre 0 et 1._

### fonctions_utiles
tri_matrice(**matrice**)
return **matrice**

_Fonction qui permet de de retourner par ordre décroissant de similarité la matrice insérée en argument._

extract_liste_de_mots(**matrice**)
**return matrice[:,(0,1)]**

_Fonction qui permet d'extraire de la matrice initiale ses deux premières colonnes, ce qui correspond aux couples de mots._

calcul_similarite(**liste_mots**)
return **matrice_word2vec**

_Fonction qui permet de calculer pour une liste de mots leurs coefficients de similarité à l'aide de l'algorithme Word2vec et retourner la matrice en résultant._