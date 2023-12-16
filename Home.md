# TODO-APP
Mein MPI Projekt ist eine TODO-APP, die mit einer Realtime-Database verknüpft ist,
damit alle Personen gleichzeitig alle Änderungen und neue Aufgaben Live sehen.

Die APP ist eigentlich für das Handy allerdings funktioniert sie auch auf dem PC
[Jetzt Testen](https://starlit-crostata-7ad3bc.netlify.app/)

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

Nun muss eine Funktion erstellt werden, die ein TODO Hinzufügt:
```js
function add_todo() {

}
```

Am Anfang habe ich drei Variablen erstellt:
```js
function add_todo() {
    var title = document.getElementById('todo_title').value //Text aus dem Input
    var desc = document.getElementById('todo_description').value //Text aus dem Input
    var id = "id" + Math.random().toString(16).slice(2) //Erstellt eine Einzigartige ID
}
```

Um Fehler in der Datenbank zu verhindern, überprüfe ich einige eingaben um keine ``null`` values zu erhalten:
```js
function add_todo() {
    var title = document.getElementById('todo_title').value //Text aus dem Input
    var desc = document.getElementById('todo_description').value //Text aus dem Input
    var id = "id" + Math.random().toString(16).slice(2) //Erstellt eine Einzigartige ID

    if (title == "" || title == null) {
        infobox("Bitte gib einen Namen an", 1)
        return false
    }

    if(desc == " " || desc == null) {
        infobox('Bitte gib eine Beschreibung an', 1)
        return false;
    }
}
```
Jetzt müssen alle Daten gespeichert werden:
```js
function add_todo() {
    var title = document.getElementById('todo_title').value //Text aus dem Input
    var desc = document.getElementById('todo_description').value //Text aus dem Input
    var id = "id" + Math.random().toString(16).slice(2) //Erstellt eine Einzigartige ID

    if (title == "" || title == null) {
        infobox("Bitte gib einen Namen an", 1)
        return false
    }

    if(desc == " " || desc == null) {
        infobox('Bitte gib eine Beschreibung an', 1)
        return false;
    }

    firebase.database().ref(`todos/todo_${id}`).set({
        title: title,
        desc: desc,
        status: "bearbeitung",
        id: id
    })
}
```

Um den Nutzer auf dem Neusten stand zu halten habe ich ein Alert System geschrieben:
```js
async function infobox(txt, type) {
    document.getElementById('notify').innerHTML = txt

    document.getElementById('notify').style.display='flex';
    setTimeout(function() {
        
    if(type == 1) {
        document.getElementById('notify').style.backgroundcolor='rgba(255, 0, 0, 0.671)';
    }else if(type == 2){
        document.getElementById('notify').style.backgroundcolor='rgba(0, 255, 0, 0.671)';
    }
    document.getElementById('notify').style.display='none';
    },5000)
}
```

### TODO's zur Liste Hinzufügen:
Die TODO's werden nun für alle Nutzer Synchronisiert und Angezeigt:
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

//^^Datenbank^^

firebase.database().ref('todos').on('child_added', (snapshot) => {
    let list = document.getElementById('content') //TODO Liste 
    var data = snapshot.val() //Date als Liste
    var suffix = "" //Der Text wenn das TODO erledigt wurde
    var edit_button = "" //Button der für bearbeiten oder fertig genutzt wird

    if(data.status == "fertig") {
        suffix = "(Fertig)"
        edit_button = `<button onclick="edit('${data.id}')">Eröffnen</button>`
    }else {
        suffix = ""
        edit_button = `<button onclick="edit('${data.id}')">Erledigt</button>`
    }

    //^^Suffix und Butten Setzen^^

    list.innerHTML += `
    <div class="todo_card ${data.status}">
      <p class="title">${data.title} ${suffix}</p>
      <p class="desc">${data.desc}</p>
      ${edit_button} <button onclick="del('${data.id}')">Löschen</button>
    </div>
    `
})
//^^TODO zur Liste hinzufügen^^


firebase.database().ref('todos').on('child_removed', (snapshot) => {
    window.location = ""
})

//^^Seite neu laden um die Daten anzuzeigen^^

function del(uuid) {
    firebase.database().ref(`todos/todo_${uuid}`).set({})
}

//^^TODOS Löschen^^

function edit(id) {
    var stat = 1; //Startwert (Status)
    firebase.database().ref(`todos/todo_${id}`).on('value', (obj) => {
        var data = obj.val() //Daten von ID 
        stat = data.status //Status Updaten
    })
    if(stat == "fertig") {
        firebase.database().ref(`todos/todo_${id}`).update({
            status: "bearbeitung" //status ändern
        })
    }else {
        firebase.database().ref(`todos/todo_${id}`).update({
            status: "fertig" //status ändern
        })
    }
}

firebase.database().ref('todos').on('child_changed', (snapshot) => {
    window.location = ""
}) 

//^^Seite neuladen wenn ein TODO geändert wird^^
```

## Weitere Informationen:
### DIE ID:
Die ID wird genutzt um die Informationen von einem TODO zu bekommen.
Eine ID könnte so Aussehen: ``id5291f4e8629c``

Um zu verstehen wie die daten über die ID gefunden werden muss man verstehen wie so ein TOD aufgebaut ist:

**Name:** 
Der Name setzt sich aus ``todo_`` und der ID zusammen ``todo_id5291f4e8629c``

**Informationen:**
Inhalt des TODOs
```js
{
    title: "Beispiel Titel",
    desc: "Beispiel beschreibung",
    status: "fertig",
    id: "id5291f4e8629c"
}
```

Jedes TODO kann über die ID gefunden werden und bearbeitet werden