//Seguendo le convenzioni dei programmatori uso // per i commenti mentre senza slash trovate gli esempi di "tag" che si trovano nelle pagine e che il parser deve riconoscere e "posizionare" nella mappa. 
 In grassetto ho scritto cosa troverà (deve trovare)il parser. 
Poi nel commento dove, secondo me, lo deve mettere nella mappa e con quali caratteristiche (ed eventuali sviluppi) 

//I "titoli" danno la struttura della mappa

**=NomePagina=**

//Nomedella pagina. E' compreso tra "="

//Deve essere il nodo principale collegato via link con https://it.wikiversity.org/wiki/Nome_Pagina

//un eventuale tooltip potrebbe riportare il testo fino al primo titolo di capitolo (introduttivo, sempre presente se la pagina è ben formattata, oppure una thumbnail della pagina)

**==Titolo Capitolo==** 

//titoli dei capitoli. E' compreso tra "==" Devono essere i nodi figli, sarebbe bello se fossero linkati ai loro capitoli 

//Ce ne saranno molti i loro link saranno https://it.wikiversity.org/wiki/Titolo_Pagina#Titolo_Capitolo

//Un eventuale tooltip potrebbe riportare il testo 

**===Titolo Paragrafo===**

//titoli dei paragrafi. E' compreso tra "===" Devono essere i nodi nipoti, sarebbe bello se fossero linkati ai loro capitoli 

//Ce ne saranno molti i loro link saranno https://it.wikiversity.org/wiki/Titolo_Pagina#Titolo_Paragrafo

//Un eventuale tooltip potrebbe riportare il testo 

Vi sono anche i sottoparagrafi con quattro ==== e credo anche con cinque =====

**`[[Wikilink|Testo]]`**

//Sono link interni alle piattaforme, rimandano alle pagine di wikiversità, wikipedia, wikisource, etc etc, Vikidia è esclusa non essendo un progetto wikimedia

//Devono essere clikkabili e in wikimindmap hanno la funzionecompaiono due freccie verdi rincorrentesi, clikkandoci sopra generano una nuova mappa nella quale il Wikilink diventa il nodo capostipite (funzione non indispensabile)

//Sono figli dei capitoli o dei paragrafi in cui sono presenti, possono comparire più volte sulla mappa, il link assoluto è https://it.wikipedia.org/wiki/Wikilink oppure https://it.wikiversity.org/wiki/Wikilink, non so come wikimindmap attuale ricostruisca il link corretto

//un eventuale tooltip potrebbe riportare il testo fino al primo titolo di capitolo (introduttivo, sempre presente se la pagina è ben formattata, oppure una thumbnail della pagina)

**[http://linkesterno NomeClikkabile]**
**[https://linkesterno NomeClikkabile]]**
//Link a pagine esterne sia http che https (il parser di wikimindmap adesso non riconosce gli https), mi pare che potrebbero presentarsi dei link anche senza parentesi quadre

//segue....
[[File:NumeriConfrontoQuadretti 02.png|350px|thumb|sinistra|Retta numeri naturali]]
{{vk|Link|Testo}}
{{YouTube|autore=lezionidimate|minuto =|secondo =|accesso  =|id = Rz1dncFdW9k|titolo = L'insieme dei numeri Naturali (N)|data =}}
<ref name="NumeroPiuGrande">Si parla tanto di me, La gara di matematica, citata anche in: Io sono il numero 1</ref>

        $catStart     = '{';
	$catEnd 	  = '}';
	$chapStart    = '==';
	$chapEnd	  = '==';
	$subChapStart = '===';
	$subChapEnd   = '===';
	$linkStart 	  = '[[';
	$linkEnd 	  = ']]';
	$wwwLinkStart = '[http:';
	$wwwLinkEnd   = ']';
	$vkLinkStart = '{{vk|';
	$vkLinkMiddle = '|';
	$vkLinkEnd = '}}';
	$commonsLinkStart = '[[File:';
	$commonsLinkMiddle = '|';
	$commonsLinkEnd = ']]';
        $ytLinkStart = '{{YouTube|';
	$ytLinkID = '|id =';
	$ytLinkTitolo = '|titolo =';
	$ytLinkData = '|data =';
	$ytLinkEnd = '}}';	
        $noteLinkStart = '<ref>https:';
	$noteLinkEnd = '</ref>';