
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
        'device_type': 'cisco_ios',          # ou 'cisco_xe' selon la sandbox, mais 'cisco_ios' fonctionne bien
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

        # 2. Récupération des interfaces et sauvegarde dans interfaces.txt
        print("\n=== Récupération des interfaces ===")
        interfaces_output = connection.send_command("show ip interface brief")
        # ou : "show interfaces" pour plus de détails

        # Sauvegarde dans le fichier interfaces.txt à la racine du projet
        with open("interfaces.txt", "w", encoding="utf-8") as f:
            f.write("=== Sortie de 'show ip interface brief' sur sandbox-iosxr-1.cisco.com ===\n\n")
            f.write(interfaces_output)

        print("Interfaces sauvegardées dans le fichier 'interfaces.txt'")

        # Déconnexion propre
        connection.disconnect()
        print("Déconnexion réussie.")

    except Exception as e:
        print(f"Erreur lors de la connexion ou de l'exécu
