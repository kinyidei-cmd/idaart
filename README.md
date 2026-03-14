#idaart
nom = input("Quel est votre nom ? ")
age = input("Quel est votre age ? ")
metier = input("Quel est votre métier ? ")  
try:
    age_prochain = int(age) + 1
except:
    print("ERREUR: Vous devez rentrer un nombre pour l'age")
  
else:
    print("Vous vous appelez " + nom + ",vous avez " + str(age) + " ans")
    print("L'an prochain vous aurez " + str(age_prochain)+ " ans")
    print("vous êtes " + metier )
    print("Continue d’avancer avec courage : chaque petit effort que tu fais aujourd’hui te rapproche un peu plus de tes ambitions.")
 
   

