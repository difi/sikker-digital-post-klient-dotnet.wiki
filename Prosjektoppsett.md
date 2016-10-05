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