In questa pagina sono stati riassunti alcuni esercizi in cui potete cimentarvi.

Le regole sono le seguenti:
- ogni esercizio dovrà essere svolto in un piattaforma tra Java, Python o Robot Framework
- ogni esercizio consegnato dovrà avere un branch dedicato su Git
- non ci possono essere più esercizi sullo stesso branch)
- il nome del branch deve contenere:
  - identificativo autore
  - sequenziale numerico univoco per autore
  - nome dell'esercizio
- non pushare su questo repository ne fornirò altro

### add_remove_elements

https://the-internet.herokuapp.com/add_remove_elements/

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Clicca "Add Element" | Deve essere visibile bottone "Delete" |
|     2    | Clicca il bottone "Delete" | Il bottone "Delete" non è più visible |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### dropdown

https://the-internet.herokuapp.com/dropdown

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Nessuna opzione è selezionata | Compare opzione "Please select an option" |
|     2    | Seleziona "Option 1" | Viene selezionato "Opzione 1" |
|     3    | Seleziona "Option 2" | Viene selezionato "Opzione 2" |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### login

https://the-internet.herokuapp.com/login

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Inserire username "tomsmith" | Viene valorizzata la stringa "tomsmith" ed è visibile |
|     2    | Inserire password "SuperSecretPassword!" | Non viene valorizzata la password in maniera visibile |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### horizontal_slider

https://the-internet.herokuapp.com/horizontal_slider

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Scegliere casualmente un numero tra 1 e 5 |       |
|     2    | Agire tramite il mouse sullo slider fino al valore scelto | Vinene visualizzato il numero scelto |
|     3    | Riportare lo slider a zero | Viene visualizzato lo zero vicino lo slider |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### checkboxes

https://the-internet.herokuapp.com/checkboxes

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Verifica stato iniziale pagina | "checkbox 1" selezionato mentre "checkbox 2" deselezionato |
|     2    | Seleziona "checkbox 1" | Tutte le checkbox sono selezionate |
|     3    | Deseleziona tutte le checkbox | Tutte le checkbox sono deselezionate |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### basic_auth

https://the-internet.herokuapp.com/basic_auth

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Inserire "admin" nella username | Viene visualizzata la stringa "admin" nella username |
|     2    | Inserire "admin" nella password | Non viene visualizzata la stringa "admin" nella password |
|     3    | Premi bottone "Sign in" | Viene correttamente autentificato |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### jqueryui

https://the-internet.herokuapp.com/jqueryui

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Clicca sul link "menu" | Viene visualizzato il menu "Disable/Enable" |
|     2    | Portare il mouse sul menu "Enable" | Compare il submenu con la scritta "Downloads" |
|     3    | Scegliere casualmente tra PDF, CSV o Excel e cliccare sull'elemento scelto | Viene scaricato un file del tipo selezionato |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### key_presses

https://the-internet.herokuapp.com/key_presses

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Selezionare il campo di testo con il cursore del mouse |Nessun carattere è indicato come "premuto" |
|     2    | Inserire la parola "supercalifragilistichespiralidoso" | Viene visualizzato come carattere premuto la "O" |
|     3    | Cancellare il testo inserito |       |
|     4    | Inserire la parola "supercalifragilis" | Viene visualizzato come carattere premuto la "S"|
| Teardown | Chiudi browser | Scompare la finestra del browser |

### context_menu

https://the-internet.herokuapp.com/context_menu

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Portare il puntatore del mouse sul pixel centrale dell'area trattegiata |       |
|     2    | Premere il bottone destro del mouse | Verificare che compaia il context menu |
|     3    | Premere ok sul context menu | Il Context menu sparisce |
|     4    | Portare il focus del mouse a 100 px dal bordo destro della finestra |      |
|     5    | Premere il bottone destro del mouse | Verificare che NON compaia il context menu |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### entry_ad

https://the-internet.herokuapp.com/entry_ad

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Se la finestra mosta una finestra "modale" premere "Close" | La finestra modale non deve essere visualizzata |
|     2    | Invocare il refresh della pagina x tre volte | La finestra modale non viene più visualizzata |
|     3    | Cliccare sul link "click here" |       |
|     4    | Invocare il refresh della pagina x una volta | Verificare che viene visualizzata la finestra modale |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### download

https://the-internet.herokuapp.com/download

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Scegliere casualmente uno dei link visualizzati e salvare il nome file |       |
|     2    | Cliccare sul link | Verificare che il file sia scaricato correttamente sul proprio PC |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### tinymce

https://the-internet.herokuapp.com/tinymce

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Inserire un test casuale di 100 caratteri | Verificare che il testo sia correttamente visualizzato |
|     2    | Selezionare tutto il testo e premere CTRL+B | Verificare che il testo sia trasformato in "bold" |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### status_codes

https://the-internet.herokuapp.com/status_codes

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Scegliere un numero casuale tra 200, 301, 404 e 500 |       |
|     2    | Cliccare sul link che mostra il numero scelto | Verificare che sia caricata una pagina con HTTP Status uguale al numero scelto allo step 1 |
| Teardown | Chiudi browser | Scompare la finestra del browser |

### upload

https://the-internet.herokuapp.com/upload

| Step     | Azione | Esito |
|----------|--------|-------|
| Setup    | Apri browser | Compare la finestra del browser |
|     1    | Creare un file contenente un testo casuale di 100 caratteri | Verificare che il file è stato effettivamente generato |
|     2    | Procede al caricamento del file tramite i bottoni "Choose File" e "Upload" | Verificare che il messaggio di corretto caricamento riporti il nome del file utilizzato |
|     3    | Procede al caricamento del file tramite il drag&drop ed il bottone di "Upload" | Verificare che il messaggio di corretto caricamento riporti il nome del file utilizzato |
| Teardown | Chiudi browser | Scompare la finestra del browser |