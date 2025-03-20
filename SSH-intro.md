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

---

## Koble til Hemmer  

### Steg 1: Logg inn  
Når nøkkelen er importert, kobler du til Hemmer med:  

```sh
ssh <brukernavn>@hemmer.nabla.no
```

### Steg 2: Sett passord  
Ved **første innlogging** blir du bedt om å sette et nytt passord. Følg instruksjonene og velg et sikkert passord.  

### Steg 3: Fremtidige innlogginger  
Etter at du har satt passordet ditt, kan du logge inn igjen med SSH:  

```sh
ssh <brukernavn>@hemmer.nabla.no
```

Nå har du tilgang til Hemmer-serveren! 🚀