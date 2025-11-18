# Examen-Pratique

 # 1. Initialiser un dépôt Git (si ce n'est pas déjà fait)
git init

# 2. Créer le fichier README.md avec le titre demandé
echo "# Mon Projet Netmiko" > README.md

# 3. Ajouter et committer le README
git add README.md
git commit -m "Ajout du fichier README"

# 4. Créer le fichier main.py avec le script demandé
echo 'print("Hello, Git!")' > main.py

# 5. Ajouter et committer le fichier main.py
git add main.py
git commit -m "Ajout du script Python principal"

# 6. Afficher tous les commits effectués
git log --oneline --all --graph
Reinitialized existing Git repository in C:/Users/User/.git/
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it
[main 81076e0] Ajout du fichier README


[User@DESKTOP-SBUIU4I ~](main)$ from netmiko import ConnectHandler
import os

def dire_bonjour():
    print("Bonjour depuis la fonction !")

def acces_netmiko():
    # Paramètres de connexion au Cisco C8000V (sandbox IOS-XE/XR)
    cisco_device = {
        'device_type': 'cisco_ios',          # ou 'cisco_xe' selon la sandbox, mais 'cisco_ios' foncti>
        'host': 'sandbox-iosxr-1.cisco.com',
        'username': 'admin',
        'password': 'C1sco12345',
        'port': 22,
        'secret': '',                        # enable password si nécessaire (vide ici)
    }

    try:
        print("Connexion au routeur sandbox-iosxr-1.cisco.com en cours...")
        connection = ConnectHandler(**cisco_device)

        # Optionnel : entrer en mode enable si besoin
        connection.enable()

        # 1. Affichage de la date et heure du routeur
        print("\n=== Date et heure du routeur ===")
        clock_output = connection.send_command("show clock")
        print(clock_output)




git fetch origin
git checkout -b feature/salut origin/feature/salut
6. Sur votre machine locale, récupérez cette nouvelle branche.

git fetch origin
git checkout -b feature/salut origin/feature/salut


Modifiez main.py pour ajouter une fonction qui dit salut.
nano main.py

def dire_salut():
print("Salut, Git!")
dire_salut()
9. Poussez cette branche vers GitHub.

git push origin feature/salut
