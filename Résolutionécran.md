# Installation des VMware Tools pour améliorer l'affichage d'un client Windows 11

## 🎯 Objectif

Permettre à une machine virtuelle Windows 11 d'utiliser une résolution élevée, le plein écran et d'améliorer les performances graphiiques sous VMware.

---

## 🧰 Prérequis

- Machine virtuelle Windows 11 fonctionnelle
- Accès à VMware Workstation
- Fichier ISO VMware Tools téléchargé

---

## 📥 Téléchargement des VMware Tools

1. Accéder au dépôt officiel :
   https://packages.vmware.com/tools/releases/

2. Télécharger la version la plus récente

3. Sélectionner le fichier :

   VMware-tools-windows-xx.x.x-xxxx.iso

---

## ⚙️ Montage de l’ISO dans VMware

1. Ouvrir les paramètres de la machine virtuelle :

   VM → Settings

2. Aller dans :

   CD/DVD (SATA)

3. Configurer comme suit :

   - Cocher **Connected** ✅
   - Cocher **Connect at power on** ✅
   - Sélectionner :

     Use ISO image file

   - Parcourir et sélectionner le fichier ISO téléchargé

4. Cliquer sur **OK**

---

## 🔌 Connexion du lecteur CD

Si le lecteur est vide dans Windows :

1. Aller dans :

   VM → Removable Devices → CD/DVD

2. Cliquer sur :

   Connect

---

## 💻 Installation dans Windows

1. Ouvrir l’explorateur de fichiers  
2. Aller dans :

   Ce PC

3. Ouvrir le lecteur DVD (D:)  
4. Lancer le fichier :

   setup.exe

---

## ⚙️ Installation

1. Choisir :

   Typical (Recommandé)

2. Cliquer sur :

   Next → Install → Finish

---

## 🔄 Redémarrage

Redémarrer la machine virtuelle pour appliquer les modifications.

---

## ✅ Résultats obtenus

Après installation des VMware Tools :

- Résolution d’écran ajustable automatiquement
- Accès au mode plein écran
- Meilleures performances graphiques
- Amélioration de la fluidité de la souris

---

## ⚠️ Points de vigilance

- Vérifier que la case **Connected** est bien cochée dans les paramètres VMware
- S’assurer que l’ISO est correctement monté (présence de `setup.exe`)
- Redémarrer obligatoirement la machine après installation

---

## 🧠 Conclusion

L'installation des VMware Tools est une étape essentielle pour exploiter pleinement les capacités d'affichage d'une machine virtuelle. Une mauvaise configuration du lecteur CD (notamment l'oubli de la case "Connected") peut empêcher l'accès aux fichiers d'installation.
