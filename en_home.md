# WSN Client :gb:

## Download

[:arrow_down: wsn-client-2.0.jar](https://github.com/IceFeather/wsn-client/releases/download/v2.0/wsn-client-2.0.jar)

This is an executable jar, once downloaded, just double click on it to launch

## Description

Tool with minimal GUI used to subscribe to a WSN broker (cf : apache cxf)

## Screenshots

![image](https://user-images.githubusercontent.com/14314847/49725138-4d193d00-fc6b-11e8-93d4-a0b65028e663.png)

## Usage / Fields to fill

### URL

Broker URL of the platform whom we want to subscribe

### Topic

The topic whom we want to be subscribed to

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
