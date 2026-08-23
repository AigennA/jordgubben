# Lösning – Övning 3.3: Dekryptera det hemliga meddelandet

Kurs: TucIT Säkerhet, vecka 2
Projekt: jordgubben (Strawberry Secret Vault)

## Krypteringsmetod

Applikationen använder symmetrisk kryptering: AES-256-GCM med en nyckel som härleds med PBKDF2.

Jag avgjorde det genom att titta på Program.cs rad 72 och rad 154. Båda ställena skapar samma sak:

```csharp
using var aes = new AesGcm(key, tagSize);
```

Klassen `AesGcm` är symmetrisk. Samma `key`-variabel skickas till både `Encrypt` på rad 76 och `Decrypt` på rad 156. Att samma nyckel används åt båda hållen är det som avgör saken. Vore det asymmetriskt hade koden använt `RSA` eller `ECDsa` med ett nyckelpar, där publik nyckel krypterar och privat nyckel dekrypterar.

Nyckeln skapas likadant på båda ställena, rad 68 och rad 153:

```csharp
byte[] key = Rfc2898DeriveBytes.Pbkdf2(password, salt, iterations, HashAlgorithmName.SHA512, 32);
```

Det blir PBKDF2 med SHA512 och 150 000 iterationer (appsettings.json rad 5). Utnyckeln är 32 byte, alltså AES-256. Filformatet står beskrivet i README.md rad 36–50.

Själva kryptot är alltså modernt och korrekt valt. Problemet ligger i hur nyckeln hanteras.

## Arbetsgång

### Steg 1: Bygga och köra

```powershell
cd jordgubben
dotnet build
dotnet run
```

Bygget gick igenom utan varningar. Menyn ser ut så här:

```
=== Strawberry Secret Vault ===
1) Encrypt new message
Select option (1) or enter secret phrase:
```

### Steg 2: Se problemet

Menyn visar bara alternativ `1`, alltså kryptera. Skriver man något annat svarar programmet `Unknown option.` Men prompten frågar efter en "secret phrase", så det finns ett andra alternativ som inte står i menyn. Utan den frasen kommer man inte vidare.

### Steg 3: Leta efter nyckelhanteringen

Jag sökte i projektet:

```powershell
Select-String -Path Program.cs,appsettings.json,README.md -Pattern "password|secret|key|const|Phrase"
```

Jag hittade fyra spår:

1. **appsettings.json rad 11.** Här ligger `"SecretPhraseB64": "a3VyZGlza2Fyw6R2ZW4="`. Namnet slutar på B64, så det är base64.

2. **Program.cs rad 40.** Här jämförs det man skriver in med frasen:
   ```csharp
   if (string.Equals(choice, SecretPhrase, StringComparison.Ordinal))
       DecryptFlow(dataRootPath, cipherFile, passwordFile);
   ```
   Det är alltså frasen som låser upp den dolda menyn.

3. **Program.cs rad 99.** Här sparar appen lösenordet base64-kodat i samma mapp som den krypterade filen:
   ```csharp
   File.WriteAllText(pwdPath, Convert.ToBase64String(Encoding.UTF8.GetBytes(password)) + Environment.NewLine);
   ```
   Utvecklaren vet att det är fel, för på rad 102 skriver programmet ut "NOTE: Storing password is insecure (demo only)."

4. **Program.cs rad 120–123.** Vid dekryptering läser appen tillbaka lösenordet från den filen. Den frågar aldrig användaren.

Jag tittade också i Git-historiken:

```powershell
git log -p -S "SecretPhrase" --oneline -- Program.cs
```

I commit `88ec8b9` låg frasen hårdkodad rakt i koden. Commit `24fbc9d` flyttade den till appsettings.json. Men att flytta en hemlighet tar inte bort den, den finns kvar i historiken.

### Steg 4: Avkoda frasen

```powershell
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("a3VyZGlza2Fyw6R2ZW4="))
```

Resultat:

```
kurdiskaräven
```

Base64 är en kodning, inte kryptering. Det behövs ingen nyckel för att vända på den.

### Steg 5: Lägga meddelandet på rätt plats

Program.cs rad 31–32 visar var appen letar:

```csharp
string projectRoot = Path.GetFullPath(Path.Combine(AppContext.BaseDirectory, "..", "..", ".."));
string dataRootPath = Path.Combine(projectRoot, dataRoot);
```

`AppContext.BaseDirectory` är `bin\Debug\net10.0`. Tre nivåer upp blir projektroten. `dataRoot` är `"data"` enligt appsettings.json rad 10. Målet är alltså mappen `data` i projektroten.

Jag packade upp jordgubben-meddelande.zip och kopierade in hela den tidsstämplade mappen:

```powershell
Copy-Item -Recurse "...\jordgubben-meddelande\20250826_210423714" ".\data\"
```

Mappen innehåller `secret.bin` och `password.b64`. Båda behövs, för rad 110 listar bara mappar där båda filerna finns.

### Steg 6: Dekryptera

```powershell
dotnet run
```

Sedan skrev jag `kurdiskaräven` vid prompten och tryckte Enter. Då öppnades den dolda menyn med en lista över krypterade mappar. Jag valde `1` och meddelandet skrevs ut.

Appen frågade aldrig efter något lösenord. Den läste det själv från `password.b64`. Jag avkodade filen för hand för att se vad som stod i den:

```powershell
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String((Get-Content .\data\20250826_210423714\password.b64).Trim()))
```

Resultat: `J0rdgubb3n!2025`

### En reflektion

Den dolda frasen var egentligen aldrig något riktigt hinder. README.md rad 54–59 beskriver hela filformatet och ger pseudokod för dekryptering. Jag hade kunnat skriva ett eget litet skript, läsa `password.b64` och dekryptera utan att ens starta applikationen. Det enda som verkligen skyddade meddelandet var lösenordet, och det låg i samma mapp som meddelandet.

## Meddelandet

> Grattis, ni har lyckats dekryptera meddelandet! 🎉 Det här visar att ni kan analysera kod, hitta dolda funktioner och förstå hur kryptering fungerar i praktiken. 💻🔐 Kom ihåg: Riktig säkerhet bygger aldrig på att gömma koden – utan på stark kryptering, korrekt nyckelhantering och god design.

## Motivering

Applikationen väljer rätt kryptografi men hanterar nyckeln fel: lösenordet sparas base64-kodat i samma mapp som chiffertexten (Program.cs rad 99), och frasen som låser upp dekrypteringen ligger i appsettings.json rad 11 och dessutom kvar i Git-historiken (commit `88ec8b9`). Det betyder att den som får tag på det krypterade meddelandet också får nyckeln, så AES-256-GCM skyddar ingenting i praktiken. Felet hör hemma i A04 Cryptographic Failures i OWASP Top 10:2025 eftersom den kategorin handlar om felaktig användning av kryptering, inte om svaga algoritmer, och hårdkodade hemligheter i kod och konfiguration är just ett sådant fel. Base64 är dessutom bara en kodning utan nyckel, så att gömma en hemlighet i den ger inget skydd alls mot någon som läser koden eller öppnar assemblyn i ILSpy. Det som hade stoppat mig är att ta bort rad 99 i Program.cs helt så att lösenordet aldrig skrivs till disk, låta `DecryptFlow` fråga efter det med den befintliga `ReadPassword` på rad 160, ta bort `SecretPhraseB64` i appsettings.json rad 11, och i stället lägga hemligheter i user-secrets under utveckling och i ett nyckelvalv som Azure Key Vault i produktion, inlästa via `IConfiguration`.

## Uppföljning: hur ska mottagaren dekryptera?

Efter inlämningen fick jag följdfrågan hur mottagaren ska kunna dekryptera om nyckeln inte får följa med meddelandet. Det problemet heter nyckeldistribution.

Kort svar: nyckeln får följa med, men bara om den är inpackad så att bara mottagaren kan öppna den. Felet i dagens lösning är inte att nyckeln reser tillsammans med meddelandet, utan att den reser i klartext.

Så här skulle jag bygga om det, med hybridkryptering:

1. Mottagaren skapar ett nyckelpar, till exempel RSA, och delar ut sin publika nyckel.
2. Avsändaren slumpar en AES-nyckel per meddelande med `RandomNumberGenerator.GetBytes(32)` i stället för att härleda den ur ett lösenord.
3. Meddelandet krypteras med AES-256-GCM precis som nu.
4. AES-nyckeln krypteras med mottagarens publika nyckel, RSA-OAEP.
5. Den inpackade nyckeln läggs som ett nytt fält i filhuvudet i `secret.bin`.

Hela filen kan då skickas öppet. Bara den som har den privata nyckeln kan packa upp AES-nyckeln, och den privata nyckeln lämnar aldrig mottagarens dator. Det är så både TLS och PGP fungerar. Anledningen till att man blandar två sorters kryptering är att RSA är långsamt och har en storleksgräns, medan AES är snabbt men kräver att båda parter redan har samma nyckel.

En detalj som stöder analysen: `secret.bin` har i dag ingen plats för en sådan nyckel. Filhuvudet som skrivs på rad 84–95 i Program.cs innehåller magic, version, längder och iterationsantal, men inget fält för en inpackad nyckel. Formatet är alltså byggt för rent symmetrisk kryptering.

Man kan också behålla lösenordslösningen. Då måste lösenordet skickas i en separat kanal och inte i samma zip. Salt och iterationsantal ligger redan i filen och är inte hemliga, så mottagaren kan räkna fram nyckeln själv med PBKDF2 så snart hen har lösenordet.
