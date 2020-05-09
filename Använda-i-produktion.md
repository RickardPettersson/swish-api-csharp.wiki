När du ska använda detta library i ditt egna projekt så finns det ett par tips jag vill ge.

* Callback metoderna fungerar endast över HTTPS så mitt tips är att lägga upp så fort som möjligt någonstans ett projekt som kan ta emot callback på en publik URL, vill du debuga det måste du öppna upp din dev webserver och ha ett SSL certifikat för att det ska fungera.

* När man väl kör hjälp klasserna i en produktions miljö lär man vilja hantera fel mycket bättre, jag har kommenterat vart felhanteringen borde vara och det finns i GetSwish AB API dokumentation vad för typer av fel varje anrop kan få.

* Om man får att projektet inte hittar certifikatetets sökväg så behöver man på IIS Applications Poolen under Avancerade inställningar sätta att "Load User Profile" ska vara true istället för false.