app.use(express.static('static'))
app.use('/css', express.static(__dirname + 'static/css'))
app.use('/js', express.static(__dirname + 'static/js'))
app.use('/images', express.static(__dirname + 'static/images'))

de onderste 3 regels zijn overbodig. gebruik dat dirname bij de eerste.

app.use(express.static(__dirname + 'static'))

alles afsluiten met ; is wel netjes, wees consistent.

nog de rest van de week aanvullen.


