Nabla har en rekke epostlister. Blant annet har hver komité en epostliste og hvert kull har hver sin. Disse epostlistene bruker vi mailman for å administrere og kjører på den maskinen som for øyeblikket har CNAME mailinglist.nabla.no.

For å legge til brukere og endre innstillinger kan man bruke mailmans webgrensesnitt på [mailinglist.nabla.no](mailinglist.nabla.no). Dette krever et passord.

***

### Hvordan lage en ny epostliste

Man lager ny epostliste ved å kjøre kommandoen
```
#!bash

sudo newlist epostlistenavn
```
på mailinglist.nabla.no, hvor epostlistenavn byttes ut med navnet på epostlisten, dvs det som skal stå foran @nabla.ntnu.no (@nabla.no).

Deretter må man legge til linjen
```
#!

epostlistenavn:         "|/var/lib/mailman/mail/mailman post epostlistenavn"
```
i filen /etc/aliases og kjøre kommandoene:
```
#!bash
sudo newaliases
sudo systemctl restart postfix
```
Merk: dette krever administrator rettigheter

For at ting skal fungere som ønsket må man endre noen instillinger på [http://mailinglist.nabla.no/admin/<epostlistenavn>](http://mailinglist.nabla.no/admin/<epostlistenavn>)

General options -> Maximum length in kilobytes (sett den stor, eller bare 0)
```
Privacy ->

Sender -> Action to take for postings from non-members (sett til "Accept")

Recipient filters -> Must posts have list named in destination (to, cc) field (nei vanligvis, ja på kullister)

Recipient filters -> Ceiling on acceptable number of recipients for a posting (gjerne mange, typ 100)
```

Når dette er gjort skal den nye epostlisten fungere. Test det ut ved å sende en epost. :)

Andre linjer man kan legge til for å få større funksjonalitet (ikke nødvendig):

```
#!
epostlistenavn-admin:        "|/var/lib/mailman/mail/mailman admin epostlistenavn"
epostlistenavn-bounces:      "|/var/lib/mailman/mail/mailman bounces epostlistenavn"
epostlistenavn-confirm:      "|/var/lib/mailman/mail/mailman confirm epostlistenavn"
epostlistenavn-join:         "|/var/lib/mailman/mail/mailman join epostlistenavn"
epostlistenavn-leave:        "|/var/lib/mailman/mail/mailman leave epostlistenavn"
epostlistenavn-owner:        "|/var/lib/mailman/mail/mailman owner epostlistenavn"
epostlistenavn-request:      "|/var/lib/mailman/mail/mailman request epostlistenavn"
epostlistenavn-subscribe:    "|/var/lib/mailman/mail/mailman subscribe epostlistenavn"
epostlistenavn-unsubscribe:  "|/var/lib/mailman/mail/mailman unsubscribe epostlistenavn"
```


