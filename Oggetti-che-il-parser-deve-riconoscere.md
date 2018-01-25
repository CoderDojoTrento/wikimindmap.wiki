//Seguendo le convenzioni dei programmatori uso // per i commenti mentre senza slash trovate gli esempi di "tag" che si trovano nelle pagine e che il parser deve riconoscere e "posizionare" nella mappa.  

//I "titoli" danno la struttura della mappa

//Titolo, nome, della pagina. Non visibile nemmeno con edit è compreso tra "="

//Deve essere il nodo principale il link è https://it.wikiversity.org/wiki/Titolo_Pagina 

** =Titolo Pagina= **

//titoli dei capitoli. E' compreso tra "==" Devono essere i nodi figli, sarebbe bello se fossero linkati ai loro capitoli 

//Ce ne saranno molti i loro link saranno https://it.wikiversity.org/wiki/Titolo_Pagina#Titolo_Capitolo

**==Titolo Capitolo==** 

//titoli dei paragrafi. E' compreso tra "===" Devono essere i nodi nipoti, sarebbe bello se fossero linkati ai loro capitoli 

//Ce ne saranno molti i loro link saranno https://it.wikiversity.org/wiki/Titolo_Pagina#Titolo_Paragrafo

**===Titolo Paragrafo===**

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