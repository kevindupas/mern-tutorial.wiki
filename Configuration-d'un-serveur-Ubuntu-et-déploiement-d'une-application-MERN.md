
# Configuration d'un serveur Ubuntu et déploiement d'une application MERN

Voici les étapes pour configurer un serveur Ubuntu à partir de zéro et déployer une application MERN avec le gestionnaire de processus PM2 et Nginx. Nous utilisons LWS, mais vous pouvez également utiliser un autre fournisseur de cloud ou votre propre machine ou VM.

### Clés SSH

Vous verrez sur la page de configuration un espace pour **ajouter une clé SSH**.

Il existe plusieurs façons de vous connecter à votre serveur. Vous pouvez utiliser des mots de passe, mais si vous voulez être plus sécurisé, je vous suggère de configurer des clés SSH et de désactiver les mots de passe. De cette façon, vous ne pouvez vous connecter à votre serveur que depuis un PC disposant des clés correctes.

Je vais vous montrer comment configurer l'authentification avec SSH, mais si vous voulez simplement utiliser un mot de passe, vous pouvez sauter la plupart de ces étapes.

Vous devez générer une clé SSH sur votre machine locale pour vous connecter à votre serveur à distance. Ouvrez votre terminal et tapez

```bash
ssh-keygen
```

Par défaut, cela créera vos fichiers de clé publique et privée dans le répertoire **.ssh** de votre machine locale et les nommera **id_rsa** et **id_rsa.pub**. Vous pouvez changer cela si vous le souhaitez, assurez-vous simplement de mettre le chemin complet vers la clé ainsi que le nom de fichier lorsqu'il vous le demande. 

Une fois que vous avez fait cela, vous devez copier la clé publique. Vous pouvez utiliser la commande `cat` et copier ensuite la clé.

```bash
cat ~/.ssh/id_rsa.pub
```
Copiez la clé. Elle ressemblera à ceci :
```
ssh-rsa AAAAB3N.... = user@Machine
```
### Connexion en tant que root

Ouvrez le terminal de votre machine locale et connectez-vous en tant que root. Bien sûr, vous voulez utiliser l'adresse IP de votre propre serveur.

```bash
ssh username@adresse_ip
```

À ce stade, les mots de passe sont activés, donc on vous demandera votre mot de passe root.

Si vous vous authentifiez et vous connectez, vous devriez voir un message de bienvenue et votre invite devrait maintenant afficher root@localhost:~#. C'est votre serveur distant.

Je suggère généralement de mettre à jour et de mettre à niveau vos paquets
```
sudo apt update
sudo apt upgrade
```

### Ajout de clés SSH pour le nouveau compte

Si vous utilisez SSH, vous voudrez configurer des clés SSH. Nous faisons cela en l'ajoutant à un fichier appelé **authorized_keys** dans le répertoire de l'utilisateur.

Allez dans le répertoire .ssh :

```bash
cd .ssh
```

Editez le fichier appelé **authorized_keys** pour cela pouvez l'ouvrir avec un éditeur de texte simple appelé **nano**

```bash
sudo nano authorized_keys
```

Maintenant, vous pouvez coller votre clé ici. Il suffit de répéter l'étape ci-dessus où nous avons exécuté **cat** puis l'emplacement de votre clé publique. **IMPORTANT** : Assurez-vous d'ouvrir un nouveau terminal pour cela qui n'est pas connecté à votre serveur.
Collez maintenant la clé dans le fichier, appuyez sur `Ctrl` ou `Cmd + X`, puis appuyez sur `Y` pour enregistrer et appuyez à nouveau sur `entrée`.

### Désactivation des mots de passe

C'est une étape de sécurité supplémentaire. Comme je l'ai dit plus tôt, nous pouvons désactiver les mots de passe de sorte que seule votre machine locale avec les clés SSH correctes peut se connecter.

Ouvrez le fichier suivant sur votre serveur

```bash
sudo nano /etc/ssh/sshd_config
```
Cherchez l'endroit où il est écrit
```
PasswordAuthentication Yes
```
Supprimez le # s'il y en a un et changez le Yes en No.

Si vous voulez désactiver la connexion en tant que root, vous pouvez également changer **permitRootLogin** en no. Assurez-vous de supprimer le # car cela commente la ligne.

Enregistrez le fichier en quittant (Ctrl ou CMD + X) et en appuyant sur Y pour enregistrer.

Maintenant, vous devez réinitialiser le service sshd

```bash
sudo systemctl restart sshd
```

Maintenant, vous pouvez vous déconnecter en tapant simplement `logout`

Essayez de vous reconnecter avec votre utilisateur (utilisez votre nom d'utilisateur et l'adresse IP de votre serveur).

```bash
ssh username@adresse_ip
```
Si vous obtenez un message qui dit "Publick key denied" ou quelque chose comme ça, exécutez les commandes suivantes:

```bash
eval `ssh-agent -s`
ssh-add ~/.ssh/id_rsa.pub    # remplacez ceci par le nom que vous avez donné à votre fichier de clé
```
essayez de vous connecter à nouveau et vous devriez voir le message de bienvenue sans avoir à taper de mot de passe.


### Configuration de Node.js

Maintenant que nous avons provisionné notre serveur et que nous avons configuré un utilisateur avec des clés SSH, il est temps de commencer à configurer notre environnement d'application. Commençons par installer Node.js

Nous pouvons installer Node.js avec curl en utilisant les commandes suivantes

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Vérifiez si Node.js a été installé
node --version
npm --version
```

### Récupérer des fichiers sur le serveur

Nous voulons obtenir nos fichiers d'application sur le serveur. Nous utiliserons **Git** pour cela.

Sur votre serveur, allez à l'endroit où vous voulez que l'application soit installée et clonez le référentiel à partir de GitHub (ou d'ailleurs)

Voici le référentiel que je vais utiliser. N'hésitez pas à déployer la même application: [https://github.com/kevindupas/mern-tutorial]

```bash
cd /var/www
# Si le dossier www n'exite pas, il faut le créer
cd /var
mkdir www
cd www
# Sinon vous pouvez directement cloner votre dépôt ou celui-ci pour vous entrainez
git clone https://github.com/kevindupas/mern-tutorial.git
```

``` # Nous allons partir du principe que nous utilisons le dépôt fourni au dessus ``` 

Maintenant, il y a un dossier appelé **mern-tutorial** avec tous les fichiers et dossiers.

### Configuration de l'application

Il y a quelques choses que nous devons faire, notamment la configuration du fichier .ENV, l'installation des dépendances et la création de nos actifs statiques pour React.

#### Fichier .env

Avec cette application en particulier, j'ai créé un fichier .env.example car je ne voulais pas pousser le fichier .env réel sur GitHub. Vous devez donc d'abord renommer ce fichier .env.example:
mv .env.example .env

# Pour vérifier
```
ls -a
```

Maintenant, nous devons éditer ce fichier

```bash
sudo nano .env
```
Changez le NODE_ENV en "production" et changez le MONGO_URI par votre propre URI. Vous pouvez créer une base de données mongodb Atlas [ici](https://mongodb.com/)

#### Dépendances & Compilation

Nous devons installer les dépendances du serveur. Cela doit être exécuté à partir de la racine du dossier mern-tutorial. PAS le dossier backend.

```bash
npm install
```
Installer les dépendances du frontend :
```
cd frontend
npm install
```

Nous devons également créer nos actifs statiques. Faites cela à partir du dossier `frontend`

```bash
npm run build
```

### Exécuter l'application

Maintenant, nous devrions être en mesure d'exécuter l'application comme nous le faisons sur notre machine locale. Allez dans la racine et exécutez

```bash
npm start
```

Si vous allez sur votre IP et le port ```le port que vous avez défini```, vous devriez voir votre application. 

```
example : http://<ip_de_votre_vps>:<port>
```

Bien que nous voyions notre application en cours d'exécution, nous n'avons pas terminé. Nous ne voulons pas laisser un terminal ouvert avec npm start . Alors réglons cela.

Arrêtez l'application en cours d'exécution avec `ctrl+C`


### Configuration de PM2

PM2 est un gestionnaire de processus de production pour Node.js. Il nous permet de maintenir des applications Node en cours d'exécution sans avoir à avoir de terminal ouvert avec npm start, etc. comme nous le faisons pour le développement.

Commençons par installer PM2 globalement avec NPM

```bash
sudo npm install -g pm2
```
Exécutez avec PM2

```bash
pm2 start backend/server.js   # ou tout autre fichier d'entrée
```
Maintenant, si vous retournez sur votre IP de serveur et le port que vous avez défini, vous le verrez en cours d'exécution. Vous pouvez même fermer votre terminal et il continuera de fonctionner

Il existe d'autres commandes pm2 pour diverses tâches qui sont assez explicites:

-   pm2 show ```votre application```
-   pm2 status ```votre application```
-   pm2 restart ```votre application```
-   pm2 stop ```votre application```
-   pm2 logs (Afficher le flux de journal)
-   pm2 flush (Effacer les journaux)

### Configuration du pare-feu

Évidemment, nous ne voulons pas que les utilisateurs aient à entrer un port de 5000 ou autre chose. Nous allons résoudre cela en utilisant un serveur appelé NGINX. Avant de le configurer, configurons un pare-feu de sorte que les utilisateurs ne puissent pas accéder directement à un port sauf les ports pour ssh, http et https

Le pare-feu que nous utilisons s'appelle UFW. Activons-le.

```bash
  sudo ufw enable
```
Si vous avez une erreur de type :

```bash
 -bash: ufw: command not found
```

Pour régler cela, il faut installer ufw, pour cela vous pouvez faire :

```bash
  sudo apt-get install ufw
  #Puis on vérifie l'état de ufw en tapant : 
  sudo ufw status
  # Si le status est inactif : 
  sudo ufw enable
```

Vous remarquerez maintenant que si vous allez sur le site en utilisant :5000, cela ne fonctionnera pas. C'est parce que nous avons configuré un pare-feu pour bloquer tous les ports.

Vous pouvez vérifier l'état du pare-feu avec

```bash
 sudo ufw status
```

Maintenant, ouvrons les ports dont nous avons besoin qui sont 22, 80 et 443

```bash
sudo ufw allow ssh (Port 22)
sudo ufw allow http (Port 80)
sudo ufw allow https (Port 443)
```

### Configuration de NGINX

Maintenant, nous devons installer NGINX pour servir notre application sur le port 80, qui est le port http

```bash
sudo apt install nginx
```

Si vous visitez votre adresse IP sans numéro de port, vous verrez une page **Welcome to nginx!**

Maintenant, nous devons configurer un proxy pour votre application.

Ouvrez le fichier de configuration suivant

```bash
sudo nano /etc/nginx/sites-available/default
```

Trouvez la zone **location /** et remplacez-la par ceci

```
location / {
        proxy_pass http://localhost:5000;    # ou tout autre port sur lequel votre application s'exécute
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
```

Il est possible de spécifier le nom de domaine que vous prévoyez d'utiliser en ajoutant cette ligne :

```
server_name yourdomain.com www.yourdomain.com;
```
Enregistrez et fermez le fichier.

Vous pouvez vérifier votre configuration NGINX avec la commande suivante :

```bash
sudo nginx -t
```

Ensuite, redémarrez le service NGINX :

```bash
sudo service nginx restart
```

Maintenant, vous devriez voir votre application lorsque vous allez à votre adresse IP dans le navigateur.

### Nom de domaine

Vous ne voulez probablement pas utiliser votre adresse IP pour accéder à votre application dans le navigateur. Pour cela il faut configurer votre nom de domaine.

Vous devez enregistrer votre domaine. Peu importe qui vous utilisez comme registraire.

Vous devez modifier les serveurs de noms avec votre registraire de domaine. Le processus peut varier selon le fournisseur que vous utilisez.

Techniquement, cela pourrait prendre jusqu'à 48 heures, mais cela ne prend presque jamais autant de temps. Dans mon expérience personnelle, cela prend généralement de 30 à 90 minutes.

Une fois terminer cette étape, vous avez maintenant déployé votre application.

Si vous souhaitez apporter des modifications à votre application, il suffit de pousser les modifications sur GitHub et d'exécuter un **git pull** sur votre serveur. Il existe d'autres outils pour automatiser vos déploiements, mais je les aborderai une autre fois.

### Configuration SSL

Vous pouvez acheter un SSL et le configurer avec votre registraire de domaine ou vous pouvez utiliser Let's Encrypt et le configurer gratuitement en utilisant les commandes suivantes :

```bash
sudo apt update
sudo apt install snapd
sudo snap install core; sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
sudo certbot --nginx
```

# Valable uniquement pendant 90 jours, testez le processus de renouvellement avec

```bash
certbot renew --dry-run
```
