[Link_to_PDF](https://cdn.intra.42.fr/pdf/pdf/831/MusicRoom.fr.pdf)

Tabledesmatières
IPréambule
2
I.1L'expériencemusicale
...........................2
I.2L'aventureDeezer
.............................2
IIObjectifs
3
IIIConsignesgénérales
4
III.1Consignesliéesàl'architecturelogicielle
.................4
III.2Consignesliéesàl'expériencemobile
...................4
IVPartieobligatoire
5
IV.1Utilisateur
.................................5
IV.2Services
...................................6
IV.2.1MusicTrackVote
...........................6
IV.2.2MusicControlDelegation
......................7
IV.2.3MusicPlaylistEditor
.........................7
IV.3Serveur
...................................8
IV.4API
.....................................8
IV.5Applicationmobile
............................8
IV.6Sécurisation
................................9
IV.7Montéeencharge
.............................9
IV.8Agilité,qualitéetintégrationcontinue
..................9
VPartiebonus
10
V.1Supportdumulti-plateforme
.......................10
V.2Ré˛exionautourdel'IoT
.........................10
V.3O˙reGratuitevs.O˙rePayante
.....................10
V.4O˜ineMode
................................11
VIRenduetpeer-évaluation
12
VI.1Rendu
...................................12
VI.2Évaluation
.................................12
1

ChapitreI
Préambule
I.1L'expériencemusicale
Lademusiquesestuneexpériencepersonnellequechacunvitàsa
manière:

Ens'entourantdemusiqueauquotidien,

Enpro˝tantdelamusiquelorsdemomentspartagésavecsesamis,

Enutilisantlamusiquepours'isolerouseconcentrer,

Ennejurantqueparlelive,lesconcertsoulesfestivals.
I.2L'aventureDeezer
Deezer
estunesociétéFrançaisecrééeen2007àpartird'unepassionpourlamusique
etd'uneproblématiquedufondateurpourpartagercettemusiqueavecsesamis.C'est
àpartirdesconstatsprécédentsquelasociétéorienteaujourd'huiseso˙resetlesfonc-
tionnalitésdesonproduitpours'addresserauplusgrandnombre.Enquelqueschi˙res,
Deezer
en2016c'estplusde:

100millionsdeplaylists,

40millionsdetitres,

6millionsd'utilisateurspayants,

700serveurs,

180pays,

2.5peta-octetsdedonnée.
Deezer
aégalementunetrèsforteactivitéBusiness(B2B)autraversdecontrats
internationauxavecdenombreuxopérateursetpartenairestelsque
Sonos
,
Orange
,
Vodafone
,
Bose
,
Bang&Olufsen
,
Apple
,
Google
.Chacundecesaccordsestspéci-
˝queetpermetdegarantirlacroissancedunombred'utilisateursquipeuventpro˝terdu
produit.L'APIetlesSDK
Deezer
sontdesmécanismesclésquipermettentderéaliser
lesintégrationsaveccespartenaires.
2

ChapitreII
Objectifs
L'objectifdeceprojetestd'aborderl'ensembledesconceptsnécessairesàlacréation
d'uneapplicationmobile,connectéeetcollaborativeenprenantencomptelescontraintes
d'unproduitréel.
Vousallezdevoirpenseràl'architectureclient/serveurdevotresolution,fairedes
choixpourlestockagedevosdonnées,dé˝niruneAPIquivaservirdecanaldecom-
municationentrevotreserveuretvosclients,anticiperlesproblématiquesdemontéeen
chargeetdesécurisation,etapprendreàtravailleravecdestechnotierce
enintégrantdesSDKexternes.
Lessujetssontnombreux,ilestdoncconseillédeserépartirlestâchesauseindevotre
équipeprojet.
Lesservicessuivantsvontdevoirêtreimplémentés:

MusicTrackVote
-Générationlived'enchainementdemusiquesparvote,

MusicControlDelegation
-Délégationducontrôledel'écoute.

MusicPlaylistEditor
-Éditiondeplaylistsàplusieursentempsréel,
Pours'inscrireàceprojet,validerle
FirstInternship
estobligatoire.Toutefois,
selonlapartiequivousintéresse,nousvousrecommandonsdevalideraussicesprojets:

Partiemobile
-
ft_hangout
et/ou
SwiftyCompanion

PartieBackend
-
Hypertube
et/ou
FriendswithBenefits
3

ChapitreIII
Consignesgénérales
III.1Consignesliéesàl'architecturelogicielle
Iln'yapasdecontraintesurlastratégieoulelangageàutiliserpourleback-end:
c'estàvousdemesurerlesavantagesdesdi˙érentestechnologiesdisponiblesetd'identi-
˝erlessolutionsquivoussemblentavantageusesparrapportauxattentesduprojet.Il
faudrapouvoirdéfendreceschoix.
Vousnedevezpascommitterdelibrairiequevousn'avezpasécriteparvousmême
dansvotrerepository.Lesdépendancesdevotreprojetdoiventpouvoirêtretéléchargées
automatiquementàpartird'unclonedevotrerepositoryàl'aidedeMake˝leoudemé-
canismessimilaires.
III.2Consignesliéesàl'expériencemobile
L'applicationmobiledoitêtreimplémentéeauchoixpour
Android
et/oupour
iOS
.
Vouspouveztrèsbiendéveloppervotreapplicationennatif(AndroidSDK,UIKit,Xa-
marin)oualorsutiliserunframeworkhybride(ReactNative,Ionic...).
L'utilisateurdoitpouvoirréalisertouteslesactionsdepuisl'applicationmobile.
4

ChapitreIV
Partieobligatoire
IV.1Utilisateur
Quandl'utilisateurlancel'applicationpourlapremièrefois,ildoitsecréeruncompte
depuisl'application.Ildoitavoirlechoixentrecréeruncompteavecmail/passwordou
avecuncomptesocial(
Facebook
ou
Google
).
Unefoisquel'utilisateuracréésoncomptesurvotreplateforme,l'applicationdoitlui
permettred'attachersoncompte
Deezer
etégalementaumoinsunautrecomptesocial
additionnel(
Facebook
ou
Google
)
Danssoncompte,l'utilisateurdoitpouvoirindiqueretmainteniràjour:

sesinformationspubliques,

sesinformationsrestreintesàsesamis,

sesinformationsprivées,

sespréférencesmusicales.
Sil'utilisateurcréesoncompteavecmail/password,l'application
doitimposerlavalidationdumailetproposeràl'utilisateurde
réinitialisersonmotdepasseencasdeperteducelui-ci.
5

MusicRoomMusique,CollaborationetMobilitéavecDeezer
IV.2Services
Depuisl'applicationl'utilisateurdoitavoiraccèsàaumoins2des3fonctionnalitéssui-
vantes,ie.
MusicTrackVote
,
MusicPlaylistEditor
et
MusicControlDelegation
.
IV.2.1MusicTrackVote
Générationlived'enchainementdemusiquesparvote.
Despersonnessontréuniesdansunlieuavecdelamusique(soirée,évènement...).
Votreservicedoitpermettreàchacundesuggéreroudevoterpourunedesprochaines
tracksquiseraintégréedanslaplaylistactuelle.Siunetrackreçoitbeaucoupdevote,
ellepeutremonterdanslalistepourêtrejouéeplustôt.
Unegestiondelavisibilité(Public/Privé)doitêtreintégréeauservice:

Pardéfaut,votreévènementestpublique.

Touslesutilisateurspeuventtrouvervotreévenementetvoter,sivotreévènement
estpublique.

Seulslesutilisateursinvitéspeuventtrouverl'évènementetvoter,sivotreévène-
mentestprivé.
Unegestiondesdroitsdoitêtreintégréeauservice:

Pardéfaut,toutlemondepeutvoter.

Seuleslespersonnesinvitéespourrontvoter,silesbonsdroitssontmis.

Seuleslespersonneslocaliséesàunendroitparticulierdurantunetranchehoraire
spéci˝que(parexempleentre16het18h)pourrontvoter,silesbonsdroitssont
mis.
Attentionàporterunsoinparticulieràlagestiondes
problématiquesdeconcurrence:parexemplesiplusieurspersonnes
votentpourdifférentestracksoupourlamêmetrackauseind'une
playlist.
6

MusicRoomMusique,CollaborationetMobilitéavecDeezer
IV.2.2MusicControlDelegation
Délégationducontrôledel'écoute.
Unegestiondesdroitsdoitêtreintégréeauservice.Elledoitêtrespéci˝queàchaque
appareilquel'utilisateurattacheàsoncompte.L'utilisateurpeutdéciderdedéléguerle
contrôleàunouàplusieursamis.
IV.2.3MusicPlaylistEditor
Éditiondeplaylistsàplusieursentempsréel.
Collaboreravecvosamisouavecdespersonnespartageantunmêmecentred'intérêt
musicalsurlacompositiondeplaylistsentempsréel.Lesutilisateursontainsiàlapos-
sibilitédecréerdesradiosoriginales.
Unegestiondelavisibilité(Public/Privé)doitêtreintégréeauservice:

Pardéfaut,uneplaylistestpublique.

Touslesutilisateurspeuventlatrouveretlaconsulter,silaplaylistestréférencée
commepublic.

Seulslesutilisateursinvitéspeuventtrouveretconsulterlaplaylist,silaplaylist
estréférencéecommeprivée.
Unegestiondesdroitsdoitêtreintégréeauservice:

Pardéfaut,toutlemondepeutéditerlaplaylist.

Seulslesutilisateursinvitéspeuventéditerlaplaylist,silesbonsdroitssontmis.
Attentionàporterunsoinparticulieràlagestiondes
problématiquesdeconcurrence:parexemplesiplusieurspersonnes
déplacentdifférentestracksoulamêmetrackauseind'uneplaylist.
7

MusicRoomMusique,CollaborationetMobilitéavecDeezer
IV.3Serveur
Touteslesdonnéesduservicedoiventêtrestockéescôtéback-end.Leback-endestle
référentiel,c'estluiquipossèdeetreprésentevérité.Vousavezlapossibilité
d'utiliserlatechnologieetlesframeworksquevoussouhaitez(php,nodejs,golang,˝re-
base,etc.).
IV.4API
L'APIvaêtrelepointd'accèspourtouteslesapplicationsàvotreback-end.Des
développeursvonts'appuyersurvotreAPIpourl'intégrerdansdiverscontextes,lado-
cumentationdecetteAPIestdoncprimordialeetlespremiersdéveloppeursàl'utiliser,
c'estvous.Cettedocumentationderéférencedel'APIdoitprésenterlesméthodes,inputs
etoutputs.Ellepeutêtreauto-générée,parexempleavec
Swagger
.
NousvousconseillonsderéaliseruneAPIquis'appuiesurlesprincipes
REST
mais
d'autresprincipesexistent(denouvellestendancesémergentchaquejour).Vousdevez
danstouslescaspouvoirjusti˝ervotrechoixetexpliquersescaractéristiques.
Nousvousconseillonsdevousappuyersur
JSON
commeformatd'échangeavecl'API
maisd'autresformatsexistent.Vousdevezdanstouslescaspouvoirjusti˝ervotrechoix
etexpliquersescaractéristiques.
IV.5Applicationmobile
Lesapplicationsnedoiventêtrequedessduback-endetl'adressedu
back-enddoitpouvoirêtrecon˝guréeauniveaudel'applicationàdes˝nsdetests.
Lesupportdel'authenti˝cationviaunservicesocial(
Facebook
ou
Google
)doitêtre
intégrédansl'applicationmobile.Desressourcessontdisponiblessur:
developers.facebook.com
et
developers.google.com
.
UnSDK
Deezer
doitêtreintégrédansl'applicationmobile.Lesversions
Android
et
iOS
duSDK
Deezer
s'appuientsurl'API
Deezer
etintègrentleplayeraudioadapté
àlaplateforme.Ilssontdisponiblessur:
developers.deezer.com
En
modenon-authenti˝é
,l'APIetleSDK
Deezer
permettentd'accédersansli-
mitationauxmetadataducatalogue,artistes,albumsetpistesmusicales.En
modeau-
thenti˝é
,ilspermettentdemanipulerlesdonnées,playlistsetpréférencesdel'utilisateur
connecté.
8

MusicRoomMusique,CollaborationetMobilitéavecDeezer
IV.6Sécurisation
Unutilisateurauthenti˝ésurvotresolutiondoitavoiraccèsàsesdonnéesmaispas
auxdonnéesdesautresutilisateurs.Vousdevezprévoirlescomportementsmalicieux
(brutforcedevotreAPI,voldesession,etc.)maisonnes'attendpasquevotreAPIsoit
impénétrable:

vousdevezintégrerdesmécanismespourprotégervosutilisateurs,

vousdevezidenti˝erd'autresrisquesetpouvoirexpliquerlesprotectionsadaptées.
Deslogsdoiventêtregénéréesauniveauduback-endpourtouteactionsréaliséespar
lesapplicationsmobiles.Lesapplicationsmobilesdoiventpouvoirêtreidenti˝éesparle
serveur:

Plateforme(Android,iOS,etc.),

Device(iPhone6G,iPadAir,SamsungEdge,etc.),

ApplicationVersion.
IV.7Montéeencharge
Vousdevezêtreenmesured'évaluerlachargequepeutsupportervotreAPIetvotre
back-end,c'estàdirejusti˝eretmesurerlenombred'utilisateursquipeuventutilisersi-
multanémentvos3services.VouspouvezparexempleutiliserAB(ApacheBenchmark),
Gatling,Siege,Tsung,JMeter.
N'oubliezpasdepréciserlescaractéristiquesserveurs(CPU,RAM,CloudouPremise,
etc.).Ons'attendàcequelenombred'utilisateursmaximumsrestentcohérentavecle
choixdelaplateformeie.quelquesdizainespourunRaspberryetquelquesmillierspour
unserveurd'entréedegamme.
IV.8Agilité,qualitéetintégrationcontinue
Lescouchesetfonctionnalitésàimplémenterdanslecadredeceprojetsontnom-
breusesetnécessitentdetravaillerenéquipe.Nousvousconseillonsdevousorganiser
pourtravaillerenmodeagile,desavoirremettreencausevoschoixetprioritéetde
mettreenplacedestestsunitairesspéci˝quesàchaquecouche.
9

ChapitreV
Partiebonus
Lesbonusquel'onvoussuggèreicicorrespondentàdesproblématiquesréelleset
businessàprendreencomptedelecasd'applicationsmobiles.
V.1Supportdumulti-plateforme
UnefoisquevousavezunserveuretuneAPIfonctionnellevousavezlapossibilitéde
rendredisponiblevosservicesautraversdedi˙érentesplatformes.Voussupportezdéjà
maintenantnormalementuneplateformemobile(AndroidouiOS)danslecadredece
bonusvouspouvezrendreégalementdisponiblevotreservicesurlewebenmode
ponsivpours'adapteràtouteslestaillesd'écran.
Enfonctiondevoschoixtechnologiques,lesupportduwebpeutnécessiterderé-écrire
plusaumoinscomplètementvotrecodeclient.
V.2Ré˛exionautourdel'IoT
Vouspouvezintégrerunmécanismecommedes
beacons
survotreevent.Parexemple
quanddespersonnesarriventàproximiterd'unévènementpublicenregistrésurvotre
service,ilsreçoiventautomatiquementdesinformationssurl'événement,lesaccès,types
demusique,etc.
V.3O˙reGratuitevs.O˙rePayante
Lessolutionswebetlesapplicationsmobilesproposéesdenosjourspermettenttrès
souventàl'utilisateurdechoisirentreuneo˙regratuitedequalitémaislimitéeetuneou
plusieurso˙respayantespluscomplètes.C'estlecasenparticulierduproduit
Deezer
quiauneo˙re
Freemium
,uneo˙re
Premium
etuneo˙re
Elite
.
L'objectifdecebonusestd'intégrercetypedelogiquedansvotreapplication.Ils'agira
alorsdepermettreàvosutilisateursdepouvoirbasculerentre2o˙resquevousaurez
dé˝niesaupréalable.Certainesfonctionnalitésdevotreapplication(parexemple
Music
PlaylistEditor
)devrontalorsn'êtreaccessiblesqu'auxutilisateursayantsouscrità
votreo˙repayante.
10

MusicRoomMusique,CollaborationetMobilitéavecDeezer
V.4O˜ineMode
L'objectifdecebonusestdemettreenplaceunmécanismepermettantàl'utilisateur
depro˝terdel'applicationdansdesmomentsoùiln'apasderéseau,commeparexemple
danslestransports-onparlealorsdede.Danscecas,laqualitéde
l'expérienceetlespossibilitéso˙ertesparlesservicespeuventêtredi˙érentes.
Danslecasd'uneutilisationo˜inedel'application,unesynchronisationestàprévoir.
Attentionauxproblèmesquiviennentaveclesmécanismesdesynchronisation:

Gestiondescon˛itsetdesconcurrences,

Gestiondesdonnéesobsolètescôtéapplicationmobile.
Lesupportdumodeofflineestintéressanten2016carla
connectivitén'estpasoptimalepartout,maiscelàpeutchanger
avecl'évolutiondescouverturesmobilesetdesoffreshaut-débit.
11

ChapitreVI
Renduetpeer-évaluation
VI.1Rendu
Rendez-votretravailsurvotredépotGITcommed'habitude:seulletravailprésent
survotredépotseraévaluéensoutenance.
VI.2Évaluation
Laqualitédelaré˛exionmenéeetl'originalitédel'expérienceproposéedoiventêtre
considéréespositivement.
12
