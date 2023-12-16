# TODO-APP
Mein MPI Projekt ist eine TODO-APP, die mit einer Realtime-Database verknüpft ist,
damit alle Personen gleichzeitig alle Änderungen und neue Aufgaben Live sehen.

## Code:
### TODO's hinzufügen:

Um ein TODO hinzuzufügen muss erstmal eine Verbindung mit der Datenbank hergestellt werden:
```js
const firebaseConfig = {
    apiKey: "AIzaSyCJiUyClTJKl_7yYs9t-fDzrua58foitm4",
    authDomain: "blackchat-1-72126.firebaseapp.com",
    databaseURL: "https://blackchat-1-72126-default-rtdb.firebaseio.com",
    projectId: "blackchat-1-72126",
    storageBucket: "blackchat-1-72126.appspot.com",
    messagingSenderId: "144957923199",
    appId: "1:144957923199:web:d5938846b8df2d710b444a"
};
  
firebase.initializeApp(firebaseConfig)
var database = firebase.database()
```