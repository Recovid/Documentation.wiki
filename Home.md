# Historique 
* 20 mars : première identifications de volontaires et contacts avec d'autres projets DIY
* 21 mars : premier contact avec le CHU de grenoble et identification expert technique médical
* 22 mars : confirmation du besoin et début de spécification 
* 23 mars : démarrage du design de la solution et récupération d'un ventilateur manuel (merci CHU de Grenoble)
* 24 mars : avancement spécifications, avancement design en cours, 

# Preambule
Recovid est un collectif de citoyens rassemblant des acteurs de différents milieux économiques et académiques Auvergne Rhône Alpes dans le but de fédérer des compétences multidisciplinaires autour de la fabrication d’une assistance respiratoire contrôlée non conventionnelle. 

* Cette action a pour but de rendre possible la fabrication locale d’une assistance respiratoire non conventionnelle dans le cas où il puisse y avoir une pénurie d’équipements.

Les premières actions de ce collectif ont été d’échanger avec des professionnels de santé (réanimateur, médecin, pneumologue) afin de vérifier les besoins, de recueillir des informations pour bien poser le problème et enfin de mobiliser des ressources pour apporter une solution technique.

Nous travaillons à structurer les informations recueillies pour permettre une meilleur collaboration entre contributeurs. Les solutions techniques seront évaluées par le CHU de Grenoble (médecin réanimateur spécialiste de l'assistance respiratoire) sur un banc de test hospitalier afin de vérifier le bon fonctionnement. 

**L’objectif est de produire un petit nombre de prototypes fonctionnels d’ici 1 semaine.**

Cette initiative a démarré le 20 mars 2020 et à recueilli de nombreux signes d’intérêts. Les résultats de ce travail feront l’objet d’une diffusion libre afin que les ateliers industriels ou associatifs (fablab, makerspace, etc.) puissent répliquer localement l’équipement. Nous remercions toutes les personnes solidaires et particulièrement les soignants qui nous font confiance dans ce contexte de crise sanitaire.

Nous rappelons que la priorité absolue est de vous protéger en respectant le confinement. Nous travaillerons en évitant au maximum les rapprochements physiques.

# Motivation : situation sanitaire
L'évolution de l’épidémie de Coronavirus (CoVid-19) est inquiétante. 

L’exemple du grand Est fait craindre des situations tragiques où l’absence de moyen immédiat amène les personnels soignants à faire des choix difficiles dont la justification n'est pas uniquement l'éthique médicale habituelle mais la pénurie de matériel et/ou de soignants. 

L’état met en oeuvre d’importants moyens pour éviter ces situations de pénurie. Nous n’avons pas vocation à se substituer à ces actions d’envergure mais au contraire de les soutenir. Sur un petit panel d’une dizaine de personnels soignants interrogés proche des services des services hospitaliers de Médecine Intensive-Réanimation et d'Anesthésie-Réanimation, une large majorité pense que le risque de manque de respirateur est sérieux. 

Alors dans un contexte très dégradé, **l’usage d’une assistance respiratoire non conventionnelle pourrait devenir une option dégradée permettant le passage des phases très aigues, voire limiter la morbi-mortalité.**

# Ambition
Développer et diffuser une solution technique d’assistance respiratoire réplicable dans des ateliers privés/publics. **Notre objectif est de réaliser au moins un prototype fonctionnel d’ici la fin de la semaine du 23 mars 2020.**

# Mind map
![test](/images/mind_map1.png)
[[/image/mind_map1.png]]
![1er partie](/images/mind_map1.png)
![2ème partie](/images/mind_map2.png)

# Le cahier des charges (WIP)
Dans le cas du Corona-virus, l’assistance doit répondre à une situation particulière permettant la ventilation de patients atteints de la forme la plus sévère de l'insuffisance respiratoire aigüe à savoir le syndrome de détresse respiratoire aigü (SDRA). 

Ce syndrome a pour caractéristique une atteinte pulmonaire bilatérale dont la gravité est définie par la définition de Berlin. Elle se caractérise par une altération de la compliance pulmonaire le plus souvent en lien avec un oedème alvéolo-capillaire lié à une atteinte de la membrane mais aussi une réaction inflammatoire.


* Medical 
   * Ventilation mécanique controlée (le patient ne contrôle plus sa respiration, la machine génère la ventilation dans son entièreté), il s’agit d’un asservissement du flux d’air en inspiration et expiration en respectant des contraintes stricts (pression/volume d’air, fréquence de la respiration, pause respiratoire, pression expiratoire positive, seuil plateau)
   * Le volume courant d’air qui doit être insufflé est de 6 ml/kg de poids théorique déterminé par la taille et le sexe. (Le poids réel n'est en aucan cas à considérer)
   * La pression de crête à 50 cmH20 - 60 cmH20 (peut passer à 70 ou 80) 
* Mécanique 
   * Circuit d’air controlé : l’air en entrée du système est ambiant, par contre l’air en sortie doit être filtré au moyen d'un filtre antibactérien, antiviral de type HEPA.
   * une PEP (pression d’expiration positive) doit être réglable entre 5 et 15 cmH2O), il s’agit de maintenir une faible pression dans les voies aériennes lors de l'exipration favorisant les échanges gazeux.
   * une fréquence respiratoire doit être réglable entre 12 et 35 cycles/min 
   * un rapport inspiration/expiration de 1:2
   * une pause inspiratoire et expriatoire sont nécessaires afin de permettre le suivi du patient et de s'assurer de l'efficacité, l'innocuité de la ventilation invasive.

* Interface Utilisateur 
   * les paramètres que la praticien doit pouvoir régler :
      * le taux de FiO2
      * le volume courant (Vt) 
      * La débit inspiratoire exprimé en L./min
      * le PEP (pression expiratoire positive), pression qui reste dans le système de 0 à 50 mbar
      * la fréquence respiratoire (FR/min)
      * déclencher une pause inspiratoire (durée définie par une pression continue du praticien), débit réduit à 0,
      * déclancher une pause expiratoire (durée définie par une pression continue pression continue du praticien) 
      * visualisation des valeurs spécifiques à instant de la courbe
      
   * les paramètres que la praticien doit pouvoir visualiser en temps réel sous forme graphique :
      * le volume d'air 0 à 600 mL,
      * Le débit 0 à 60 L/min
      * La presssion Paw -20 à 100 mbar 

   * les alarmes en fonction de la pression d'insufflation :
      * dépassement d'un seuil d'insufflation maximum (ex : le flux d'air est obstrué)
      * passage sous le seuil d'insufflation minimum (ex : le flux d'air est laissé à l'air libre, patient débranché)
   * alarme liée au niveau de batterie de l'appareil


* Réplicabilité 

# Notre proposition (Work in progress)
![2 level fixed pressure regulator](/images/cjlloljjpboomneh.png)
material: aquarium tube 4mm internal / 6mm external
Section not enough enough I would have to double the diameter
2 or 4 non-return valve:
https://www.botanic.com/produit/366004/clapet-anti-retour-pour-pompe-a-air.html
pipe 4/6mm :
https://www.botanic.com/produit/365979/tuyau-pour-pompe-a-air-4-6mm-silicone-2-5m.html
possibility of using diffusers in a volume of water to filter the exhaled air:
https://www.botanic.com/produit/365998/diffuseur-aquarium-ceramique-50mm.html
ISSUE:
* the rectangular volumes prevent the water used for pressure control from leaving the system I still don't know how to make them.
* the system is not adjustable in pressure ... except to put several PEP control system in parallel with small valves: not terrible

# Autres projets
* [A paper from MIT](https://web.mit.edu/2.75/projects/DMD_2010_Al_Husseini.pdf), it is the starting point for our implementation.
* An alternative, more complex, [bag squeezing design](https://techcrunch.com/2020/03/19/open-source-project-spins-up-3d-printed-ventilator-validation-prototype-in-just-one-week/)
* [3D printable respirator developped in Nantes, France](https://github.com/covid-response-projects)
* [Low-cost, open source ventilator with Arduino](https://blog.arduino.cc/2020/03/17/designing-a-low-cost-open-source-ventilator-with-arduino/)
* [7 open hardware projects working to solve COVID-19](https://opensource.com/article/20/3/open-hardware-covid19)

# Documentation utiles
* [User manuals of various ventilators](https://fr.ifixit.com/Device/Ventilator?fbclid=IwAR2QkkLaEYnkGO83MzNBpAX4AoMacKGG9ShRHLeXB89XToLnUCslMgtQvB8)

