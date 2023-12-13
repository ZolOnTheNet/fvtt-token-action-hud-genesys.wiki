# Français
Bienvenue le wiki de fvtt-token-action-hud-genesys

le Hud pour le jeu génésys de **Mezryss** (et maintenant **Assembling-Kings**) le projet : [site Github de genesys](https://github.com/Mezryss/FVTT-Genesys "Genesys")

Actuellement, vous avez la possibilité d'utiliser le HUD sur personnages, les minions, les rivals, et les nemesys. Il suffit de cliquer sur un token.

La traduction est en cours, certain mot seront en français, tant que je ne pas tout reporter

Vous avez : 
* la partie utilisation
* la partie developpement

utilisation : il suffit d'installer le token acton hud core et le projet (regarder dans release)
en sélectionnant un token représentant un personnage (minion, rival et nemesys) vous obtenez un menu en haut à gauche, n'hésitez pas à la modifier (avec la clé, vous pouvez définir les grands entrée). Les entrées actuelles sont Personnage, inventaire, utilitaire

#### Personnage
a les attributs et les compétences. Les deux ouvrent le dialogue de jet de dés, c'est une imitation du formulaire du système (il n'y pas le statistique de réussite par exemple). Pour les attributs, à la différence du système, vous pouvez la possibilité de choisir de croiser deux attributs 
vous pouvez changer à tout moment l'un ou l'autre des attributs ou de la compétence, cela recalcule les dés à lancer.
vous obtenez le résultat du jet à l'identique de celui du jeu (format skill)

### Inventaire
vous avez une répartition entre les différents types d'inventaire : les armes, les armures, équipement, consommables, conteneurs
seul les armes sont opérationnelles, elle lance le jet avec la compétence et l'attribut par défaut de la compétence, et retourne le résultat sous le format du jeu (format attaque)

vous pouvez aussi utiliser les macro à travers l'appel de l'"api" que jai mis en place

### game.api.rollSimple
usage : game.api.rollSimple(  { Actor : "-", skill : '-', attrib:'-', attrib2:"-", A:0, P:0, B:0, I:-1, C:0, S:0, a:0, s:0, t: 0, h:0, f:0, d:0} )
vous n'êtes pas obligé de tout donner, la fonction fait le complément. J'ai repris les codes du programme, càd leur nom anglais.
Code  : A : Ability, P: Proficiency, B: Boost, I : Difficulty, C : Challenge, S : Setback, a : advantage, s : succes, t: thriump, h: threat, f: failures, d: Despair
COde taduit : A: aptitude, P: maitrise, B; Fortune, I : Difficulté, C: Défi, S: infortune, a: avantage, s: succes, t: triomphe, h: menace, f: echec, d:désastre

ex : game.api.rollSimple({A:2,P:1,I:3})

### game.api.rollCmp
usage : game.api.rollCmp( ActorName, SkillName) 

ex : game.api.rollCmp(_token.actor.name,"Athlétisme")


# English
Welcome to the fvtt-token-action-hud-genesys wiki!

translation will be made later.

Select a charactere's token, you have a new menu at the top left of the foundry sceen. actualy, 3 entries : charactere, inventory, utilies
for caractere entry menu, you have attributes (attribut x attribut, the same attribut is taken first) and skill. The both open a dialogue (imitation of the original dialogue)
for the inventory menu, you have weapons
