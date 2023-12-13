# Français
Bienvenue le wiki de fvtt-token-action-hud-genesys

le Hud pour le jeu génésys de **Mezryss** (et maintenant **Assembling-Kings**) le projet : [site Github de genesys](https://github.com/Mezryss/FVTT-Genesys "Genesys")

Actuellement, vous avez la possibilité d'utiliser le HUD sur personnages, les minions, les rivals, et les nemesys. Il suffit de cliquer sur un token.

La traduction est en cours, certain mot seront en français, tant que je ne pas tout reporter

Vous avez : 
* la partie utilisation
* la partie developpement

utilisation : il suffit d'installer le token acton hud core et le projet (regarder dans release)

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
