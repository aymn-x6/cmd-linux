# Commandes Linux (Terminal / Bash)

---

# Commandes de base – Terminal

## 1. Afficher le contenu d'un dossier
```bash
ls
```

## 2. Se déplacer dans un dossier
```bash
cd nom_du_dossier
```

## 3. Remonter d'un niveau
```bash
cd ..
```

## 4. Afficher le répertoire courant
```bash
pwd
```

## 5. Créer un dossier
```bash
mkdir nom_du_dossier
```

## 6. Supprimer un dossier vide
```bash
rmdir nom_du_dossier
```

## 7. Supprimer un dossier et son contenu
```bash
rm -rf nom_du_dossier
```

## 8. Créer un fichier vide
```bash
touch fichier.txt
```

## 9. Afficher le contenu d'un fichier
```bash
cat fichier.txt
```

## 10. Copier un fichier
```bash
cp source.txt destination.txt
```

## 11. Déplacer / Renommer un fichier
```bash
mv ancien.txt nouveau.txt
```

## 12. Supprimer un fichier
```bash
rm fichier.txt
```

## 13. Effacer l'écran du terminal
```bash
clear
```

## 14. Afficher l'aide d'une commande
```bash
man commande
```

## 15. Lister les processus en cours
```bash
ps aux
```

## 16. Arrêter un processus
```bash
kill -9 numero_pid
```

## 17. Afficher les informations réseau
```bash
ifconfig
```

## 18. Tester la connectivité réseau
```bash
ping google.com
```

## 19. Afficher l'espace disque
```bash
df -h
```

## 20. Redémarrer le système
```bash
sudo reboot
```

---

# Création d'utilisateur – Linux

## 1. Créer un nouvel utilisateur
```bash
sudo adduser nom_utilisateur
```

## 2. Créer un utilisateur sans répertoire personnel
```bash
sudo useradd nom_utilisateur
```

## 3. Définir ou changer le mot de passe
```bash
sudo passwd nom_utilisateur
```

## 4. Supprimer un utilisateur
```bash
sudo deluser nom_utilisateur
```

## 5. Supprimer un utilisateur et son répertoire personnel
```bash
sudo deluser --remove-home nom_utilisateur
```

## 6. Ajouter un utilisateur à un groupe
```bash
sudo usermod -aG nom_groupe nom_utilisateur
```

## 7. Ajouter un utilisateur au groupe sudo (droits admin)
```bash
sudo usermod -aG sudo nom_utilisateur
```

## 8. Lister tous les utilisateurs
```bash
cat /etc/passwd
```

## 9. Afficher les groupes d'un utilisateur
```bash
groups nom_utilisateur
```

## 10. Se connecter en tant qu'un autre utilisateur
```bash
su - nom_utilisateur
```

## 11. Modifier le nom d'un utilisateur
```bash
sudo usermod -l nouveau_nom ancien_nom
```

## 12. Verrouiller un compte utilisateur
```bash
sudo usermod -L nom_utilisateur
```

## 13. Déverrouiller un compte utilisateur
```bash
sudo usermod -U nom_utilisateur
```

---

# Permissions – Linux (chmod / chown)

## Présentation des droits

| Niveau | Description         |
|--------|---------------------|
| `u`    | Propriétaire (user) |
| `g`    | Groupe (group)      |
| `o`    | Autres (others)     |
| `a`    | Tous (all)          |

| Droit     | Lettre | Valeur |
|-----------|--------|--------|
| Lecture   | `r`    | 4      |
| Écriture  | `w`    | 2      |
| Exécution | `x`    | 1      |

## 1. Afficher les permissions d'un fichier
```bash
ls -l fichier.txt
```

## 2. Changer les permissions (notation symbolique)
```bash
chmod u+x fichier.txt      # Ajouter exécution au propriétaire
chmod g-w fichier.txt      # Retirer écriture au groupe
chmod a+rw fichier.txt     # Lecture + écriture pour tous
chmod o-rwx fichier.txt    # Retirer tous les droits aux autres
```

## 3. Changer les permissions (notation octale)

| Valeur | Permissions |
|--------|-------------|
| 7      | rwx         |
| 6      | rw-         |
| 5      | r-x         |
| 4      | r--         |
| 0      | ---         |

```bash
chmod 644 fichier.txt    # rw-r--r-- (fichier standard)
chmod 755 script.sh      # rwxr-xr-x (script exécutable)
chmod 700 fichier.txt    # rwx------ (privé)
chmod 754 fichier.txt    # rwxr-xr--
```

## 4. Appliquer récursivement à un dossier
```bash
chmod -R 755 nom_du_dossier
```

## 5. Changer le propriétaire d'un fichier
```bash
sudo chown nom_utilisateur fichier.txt
sudo chown nom_utilisateur:nom_groupe fichier.txt
```

## 6. Changer le groupe d'un fichier
```bash
sudo chgrp nom_groupe fichier.txt
```

## 7. Appliquer chown récursivement
```bash
sudo chown -R nom_utilisateur:nom_groupe nom_du_dossier
```

---

# Chemins importants – Linux

| Chemin  | Description                              |
|---------|------------------------------------------|
| `/`     | Racine du système                        |
| `/home` | Répertoires personnels des utilisateurs  |
| `/etc`  | Fichiers de configuration                |
| `/var`  | Données variables (logs, cache...)       |
| `/tmp`  | Fichiers temporaires                     |
| `/usr`  | Applications et bibliothèques            |
| `/bin`  | Commandes système essentielles           |
| `/root` | Répertoire personnel du superutilisateur |

## Répertoire personnel de l'utilisateur
```bash
~
# ou
/home/nom_utilisateur/
```

## Naviguer vers un chemin absolu
```bash
cd /home/nom_utilisateur/documents
```

## Afficher le répertoire courant
```bash
pwd
```
