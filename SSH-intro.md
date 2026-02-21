# Logge på server
> Oppdatert 21. Fed 2026

Per i dag har vi de fleste serverene våres bak `euler`.

### Nøkler    
For å logge på må man først ha en privat og en offentlig nøkkel. Disse finner du under `.ssh` mappen din. Har du ikke, eller vil du bruke separate nøkler for forskjellige ting (i bunn og grunn ikke dårlig ide), genererer du en ny en via
```shell
ssh-keygen
```
Her kan du spesifisere hva fila skal hete via `-f` flagg, og hvor den skal peke via `-R`, og hva standard du skal bruke via `-t`, men dette er unødvendig for nå, da det er valgt gasnke fornuftige default-verdier.

Da finner du en `filen din` fil og en `filen din.pub` i mappen du lagde nøklene i, mest sansynlig i `~/.ssh`. Den første er en hemlig nøkkel. Ikke åpne, dele, eller sende denne noe sted - da vil noen som helst kunne impersonere deg og tilgangene dine. `filen din.pub` sender du til en venn som har tilbang til serverene.

### Logge på `euler`
Da vennen din har laget brukeren din, og lagt inn nøkkelen din i `~brukeren-din/.ssh/authorized_keys`, vil du kunne logge på serveren via
```shell
ssh brukeren-din@euler.nabla.no
```
Dersom du har endret navn/mappen til nøklene dine vil du også måtte spesifisere disse. Se `man ssh` for å se hvordan. Du vil bli bedt om auto-generert passord. Spør en venn om hva dette er.

### Finere oppsett
Du får bruk av å sette opp en konfigfil i `.ssh/cofig`. Denne lar deg ha kontroll på hva filer, brukere, o.l. blir brukt. Du kan for eksempel bruke

```sshconfig
Host euler
    User brukeren-din
    HostName euler.nabla.no
    IdentityFile ~/.ssh/id_ed25519
```

Bruker du flere servere kan du også bruke en wildcard (`*`) for å lage defaults.

```sshconfig
Host *  
    UseKeychain yes
    AddKeysToAgent yes
    IdentitiesOnly yes
    IdentityFile ~/.ssh/id_ed25519
```
Da slipper du å ha `IdentityFile`  i hver host. De andre anbefales å kanskje lese seg opp på dersom man vil bruke (for å unngå å skrive inn passord).

### Tilgang til videre servere
Siden `euklid`, `hemmer`, osv ligger bak `euler`, må man også ha bruker på de. Etter at du har logget på `euler` en gang, vil du kunne kjøre
```shell
$ ssh -J brukeren-din@euler.nabla.no URL-eller-IP-til-serveren-du-logger-på
```
for å logge på. Dette blir lettere via
```sshconfig
Host euklid
    User brukeren-din
    ProxyJump euler
    HostName IP-addresse-til-serveren
```
Da er det nok å skrive
```shell
ssh euklid
```
som ser mye penere ut.