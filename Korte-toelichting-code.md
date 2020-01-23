## Een globale uitleg van hoe ons script werkt

### Nodejs
Omdat we met een CSV bestand te maken hebben en niet met een database, hadden we een manier nodig om de CSV om te zetten naar JSON. Allereerst heb ik daarvoor een Nodejs project opgezet. Dit heb ik gedaan omdat ik de data niet online wilde publiceren noch converteren. Binnen Nodejs heb ik gebruik gemaakt van een npm package die iets meer kan dat de built-in filesystem. Ik haal de data uit de data map, zet de csv om naar JSON en zorg dat ik op een route de JSON return. 

```javascript
app.get('/', function (req, res) {
  res.sendFile(path.join(__dirname+'/dist/index.html'));
})


app.use('/api/get/', getUsers)

```

Het pad van die route kan ik weer fetchen met de client-side Javascript.

