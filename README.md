# Mon Premier Projet Réseau 🌐

Bienvenue dans mon premier dépôt GitHub dédié aux infrastructures informatiques. 

## 🛠️ Outil de Diagnostic Réseau (Bash)
Ce script automatisé permet aux administrateurs réseau de tester la connectivité et de vérifier les configurations IP rapidement.

### 💻 Code du Script :
```bash
#!/bin/bash

clear
echo "=========================================="
echo "    Outil de Diagnostic Réseau Rapide     "
echo "=========================================="
echo "1) Tester la connexion Internet (Ping)"
echo "2) Afficher l'adresse IP du système"
echo "3) Quitter"
echo "=========================================="
read -p "Choisissez une option [1-3]: " choix

case $choix in
    1)
        echo "Vérification de la connectivité avec Google..."
        ping -c 4 8.8.8.8
        ;;
    2)
        echo "Votre adresse IP interne :"
        ip a || ifconfig
        ;;
    3)
        echo "Au revoir !"
        exit 0
        ;;
    *)
        echo "Option invalide."
        ;;
esac
