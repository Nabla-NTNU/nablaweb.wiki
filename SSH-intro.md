# Koble til Hemmer via SSH  

Denne guiden forklarer hvordan du kobler til serveren **Hemmer** (`hemmer.nabla.no`) via SSH.  

## Forutsetninger  
Før du kan koble til, må du:  
1. Ha en brukerkonto på Hemmer.  
2. Ha fått din **offentlige SSH-nøkkel** importert av en serveradministrator.  

---

## Generere SSH-nøkkel  

Hvis du ikke allerede har en SSH-nøkkel, må du generere en. Følg instruksjonene for ditt operativsystem:  

### Windows (via PowerShell)  
Åpne **PowerShell** og kjør:  

```sh
ssh-keygen -t ed25519 -C "din-epost@example.com"
```

Trykk **Enter** for å godta standard lagringsplass (`C:\Users\<brukernavn>\.ssh\id_ed25519`).  
Angi et passord (valgfritt) for ekstra sikkerhet.  

### macOS & Linux  
Åpne en terminal og kjør:  

```sh
ssh-keygen -t ed25519 -C "din-epost@example.com"
```

Trykk **Enter** for å lagre nøkkelen i `~/.ssh/id_ed25519`.  
Angi et passord (valgfritt) for ekstra sikkerhet.  

### Kopiere den offentlige nøkkelen  
Etter at nøkkelen er generert, kan du vise og kopiere den offentlige nøkkelen med:  

```sh
cat ~/.ssh/id_ed25519.pub
```

Send denne nøkkelen til en serveradministrator, slik at den kan importeres.
*VIKTIG*: Vær sikker på at du sender den offentlige nøkkelen (public key, `*.pub`) og ikke den private.
Den private nøkkelen er *privat*!

---

## Koble til Hemmer  

### Steg 1: Logg inn  
Når nøkkelen er importert, kobler du til Hemmer med:  

```sh
ssh -i ~/.ssh/id_ed25519 <brukernavn>@hemmer.nabla.no
```

### Steg 2: Sett passord  
Ved **første innlogging** blir du bedt om å sette et nytt passord. Følg instruksjonene og velg et sikkert passord.  

### Steg 3: Fremtidige innlogginger  
Etter at du har satt passordet ditt, kan du logge inn igjen med SSH:  

```sh
ssh <brukernavn>@hemmer.nabla.no
```


Nå har du tilgang til Hemmer! 🚀


***


## Konfigurere SSH for Enkel Pålogging  

For å forenkle tilkoblingen kan du opprette en **SSH-konfigurasjonsfil**, slik at du kan koble til Hemmer ved å skrive `ssh hemmer` i stedet for `ssh <brukernavn>@hemmer.nabla.no`.  

### Steg 1: Åpne eller opprett SSH-konfigurasjonsfilen med Vim  
Kjør følgende kommando i terminalen:  

```sh
vim ~/.ssh/config
```

### Steg 2: Legg til følgende konfigurasjon  
Trykk `i` for å gå inn i **insert mode**, og legg inn følgende (erstatt `<brukernavn>` med ditt faktiske brukernavn):  

```
Host hemmer
    HostName hemmer.nabla.no
    User <brukernavn>
    IdentityFile ~/.ssh/id_ed25519
```

**Hvis du brukte RSA i stedet for Ed25519**, erstatt `id_ed25519` med `id_rsa`.  

### Steg 3: Lagre og avslutt Vim  
- Trykk `Esc` for å gå ut av **insert mode**.  
- Skriv `:wq` og trykk `Enter` for å lagre og lukke filen.  

### Steg 4: Test tilkoblingen  
Nå kan du koble til Hemmer med:  

```sh
ssh hemmer
```

Dette gjør det raskere og enklere å logge inn! 🚀