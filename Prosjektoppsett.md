Her finner man diverse småting som er litt knotete å få til ved oppretting av prosjekt. 

##Dele innstillinger mellom Prosjekter - SharedAssemblyInfo.cs 
For å slippe å duplisere masse informasjon som er felles for alle _Project_ i en _Solution_ så er det nyttig å ha det i en felles fil. 

###Slik gjør du det:
1. Høyreklikk på Solution
2. Add > New Item > SharedAssemblyInfo.cs
3. På hvert underprosjekt
 * Merk filen `SharedAssemblyInfo.cs`
 * Hold inne _alt_-tasten
 * Dra filen inn i Properties på aktuelt prosjekt
 * `Legg inn [assembly: AssemblyVersion("1.0.0.0")]` og `[assembly: AssemblyFileVersion("1.0.0.0")]` og fjern fra `AssemblyInfo.cs`
 
Guiden finnes på [blogs.msdn.com](http://blogs.msdn.com/b/jjameson/archive/2009/04/03/shared-assembly-info-in-visual-studio-projects.aspx)

##Signering med StrongNameKey
1. Høyreklikk på prosjektet som skal signeres
2. Properties (ALT + Enter) > Signing
3. Huk av for _Sign the assembly_
4. Generer en .pfx-fil, for eksempel `MyPrivateKey.pfx`
5. Vi ønsker å gjøre slik at alle underprosjekter bruker den samme så....
6. Flytt .pfx-filen til rotmappen for Solution og fjern gammel referanse på prosjektet du valgte for signering
7. Høyreklikk på Solution og velg Add > Existing Item > `MyPrivateKey.pfx` 
8. På hvert underprosjekt:
 * Hold inne _alt_-tasten
 * Dra filen inn i prosjektet som skal signeres
9. Signering må legges til på nytt, så gå inn i Signing i prosjektets innstillinger (ALT + Enter)
10. Velg filen du la til referanse til
11. Får du feilmelding på ugyldig sti, så er vanligvis ikke det så farlig. Det er bare slik Visual Studio oppfører seg. Lukk innstillinger og åpne på nytt. Hvis filen fortsatt er referert så gikk alt fint. Da kan du fjerne referansen som du lagde i forrige punkt. Om det ikke fungerte så:
 * Unload project
 * Edit project file
 * Sett korrekt sti
 * Reload project
 