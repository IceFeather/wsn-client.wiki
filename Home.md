# WSN Client :fr:

## Téléchargement

[:arrow_down: wsn-client-2.0.jar](https://github.com/IceFeather/wsn-client/releases/download/v2.0/wsn-client-2.0.jar)

C'est un jar executable, une fois téléchargé, double-cliquez pour lancer le programme

## Description

Outil avec interface graphique minimal servant à s'abonner à un broker WSN (cf : apache cxf)

## Capture d'écran - Screenshots

![image](https://user-images.githubusercontent.com/14314847/49725138-4d193d00-fc6b-11e8-93d4-a0b65028e663.png)

## Utilisation / Champs à remplir - Usage / Fields to fill

### URL

L'url du broker WSN de la plateforme à laquelle on souhaite s'abonner

### Topic

Le topic auquel on souhaite être abonné

### Port

Vous pouvez lancer plusieurs instances du programme pour avoir plusieurs abonnements, mais pour celà il faut avoir des ports différent par instance.

En effet si vous avez un programme qui écoute sur le port 8011, ce port étant déjà utilisé vous allez avoir une erreur

Utilisez donc un autre port pour vos autres instances : 8012, 8013 ...

Il se peut aussi que le port par défaut soit déjà utilisé par votre système, alors vous devez de toute façon changer le port d'écoute

## Démarrage/Arrêt

Une fois le formulaire rempli, lancer l'abonnement avec ![start](https://user-images.githubusercontent.com/14314847/49726074-733fdc80-fc6d-11e8-9525-f27f52b2dc84.png)

Arrêter l'abonnement avec ![stop](https://user-images.githubusercontent.com/14314847/49726080-75a23680-fc6d-11e8-8c4b-d19d43bb32d6.png)

Vous pouvez effacer la liste à tout moment avec le bouton ![poubelle](https://user-images.githubusercontent.com/14314847/49726089-7dfa7180-fc6d-11e8-98af-0afef80f38d4.png)

Fermer la fenêtre vous désabonne automatiquement mais préférez quand même le bouton ![stop](https://user-images.githubusercontent.com/14314847/49726080-75a23680-fc6d-11e8-8c4b-d19d43bb32d6.png) avant de quitter :wink:

## Sauvegarde

Vous pouvez exporter le résultat des notifications dans un fichier avec le bouton ![disquette](https://user-images.githubusercontent.com/14314847/49726095-80f56200-fc6d-11e8-80ab-f18e1e7a3e13.png)

Les formats disponibles sont 

|extension|détail|
|:---|:---|
|`.csv`|pour les utiliser dans un tableur ou une base de donnée|
|`.xml`|pour les utiliser dans une base de donnée **ou les réimporter**|

## Import

Vous pouvez importer les notifications que vous avez précédemment sauvegardé au format `.xml` avec le bouton ![dossier](https://user-images.githubusercontent.com/14314847/49726099-82bf2580-fc6d-11e8-91f5-4af5aeeb696f.png)


***


# WSN Client :gb:

## Download

[:arrow_down: wsn-client-2.0.jar](https://github.com/IceFeather/wsn-client/releases/download/v2.0/wsn-client-2.0.jar)

This is an executable jar, once downloaded, just double click on it to launch

## Description

Tool with minimal GUI used to subscribe to a WSN broker (cf : apache cxf)

## Capture d'écran - Screenshots

![image](https://user-images.githubusercontent.com/14314847/49725138-4d193d00-fc6b-11e8-93d4-a0b65028e663.png)

## Usage / Fields to fill

### URL

Broker URL of the platform which we want to subscribe

### Topic

The topic which we want to be subscribed to

### Port

You can launch multiple instance of this program to listen multiple subscriptions, but for this you have got to use different ports, one for each instance.

Indeed, if you have one instance that listen the 8011 port, this port being already used, you will have one error

Therefore, use another port for your other windows : 8012, 8013 ...

It may be too that the default port (8011) is already used by your system, so you have to choose a different port to listen to anyway.

## Start/Stop

Once the form is filled, launch the subscription with ![start](https://user-images.githubusercontent.com/14314847/49726074-733fdc80-fc6d-11e8-9525-f27f52b2dc84.png)

Stop the subscription with ![stop](https://user-images.githubusercontent.com/14314847/49726080-75a23680-fc6d-11e8-8c4b-d19d43bb32d6.png)

You can erase the list of received notifications at any time with the ![poubelle](https://user-images.githubusercontent.com/14314847/49726089-7dfa7180-fc6d-11e8-98af-0afef80f38d4.png) button

Closing the window unsubscribe you automatically but prefer using the ![stop](https://user-images.githubusercontent.com/14314847/49726080-75a23680-fc6d-11e8-8c4b-d19d43bb32d6.png) before quit :wink:

## Save

You can export the notifications received in a file with the ![disquette](https://user-images.githubusercontent.com/14314847/49726095-80f56200-fc6d-11e8-80ab-f18e1e7a3e13.png) button

The available extensions are

|extension|detail|
|:---|:---|
|`.csv`|to use them in a spreadsheet or in a database|
|`.xml`|to use them in a database **or to reimport them**|

## Import

You can import the notifications you previously saved to the `.xml`format with the ![dossier](https://user-images.githubusercontent.com/14314847/49726099-82bf2580-fc6d-11e8-91f5-4af5aeeb696f.png) button
