---
title: "Roues Mecanum (omnidirectionnelles)"
---

# Roues Mecanum (omnidirectionnelles)

## Cinématique des roues Mecanum

Les roues Mecanum permettent au robot de se déplacer dans toutes les directions sans changer d'orientation (mouvements omnidirectionnels).

### Structure et Orientation

Chaque roue est recouverte de galets (rollers) inclinés à 45° par rapport à l'axe de la roue.

Pour que le robot se déplace correctement, les roues doivent être installées selon un motif précis en forme de **X** (lorsqu'on regarde le robot du dessus) :

- Les galets des deux roues gauches convergent vers le centre.
- Les galets des deux roues droites convergent vers le centre.

### Logique de déplacement

Le mouvement résultant dépend de la combinaison des vecteurs de force générés par chaque roue.

<table class="wp-block-table"><thead><tr><th>Mouvement</th><th>Arrière-G</th><th>Avant-G</th><th>Arrière-D</th><th>Avant-D</th></tr></thead><tbody><tr><td><strong>Avancer</strong></td><td>↑</td><td>↑</td><td>↑</td><td>↑</td></tr><tr><td><strong>Reculer</strong></td><td>↓</td><td>↓</td><td>↓</td><td>↓</td></tr><tr><td><strong>Translation Gauche</strong></td><td>↑</td><td>↓</td><td>↓</td><td>↑</td></tr><tr><td><strong>Translation Droite</strong></td><td>↓</td><td>↑</td><td>↑</td><td>↓</td></tr><tr><td><strong>Rotation Gauche</strong></td><td>↓</td><td>↓</td><td>↑</td><td>↑</td></tr><tr><td><strong>Rotation Droite</strong></td><td>↑</td><td>↑</td><td>↓</td><td>↓</td></tr></tbody></table>

### Implémentation du Pilotage

Pour simplifier le code, nous regroupons les 4 moteurs dans une fonction maître.

```
void setMoteurs(int s1, int s2, int s3, int s4) {\n  // s1=AR-G, s2=AV-G, s3=AR-D, s4=AV-D\n  piloterMoteur1(s1);\n  piloterMoteur2(s2);\n  piloterMoteur3(s3);\n  piloterMoteur4(s4);\n}
```

#### Exemples de mouvements complexes

Grâce à cette abstraction, les translations diagonales deviennent simples :

```
// Translation diagonale avant-gauche\nvoid avancerGauche() {\n  // Seules deux roues opposées tournent\n  setMoteurs(vitesse, 0, 0, vitesse);\n}\n\n// Translation latérale pure (Gauche)\nvoid translationGauche() {\n  setMoteurs(vitesse, -vitesse, -vitesse, vitesse);\n}
```

### Optimisation de la vitesse

Sur un robot Mecanum, les moteurs ont besoin d'un couple initial plus important pour vaincre la friction des galets à 45°.

- **Vitesse minimale** : Souvent autour de **80/255** (30%) pour garantir que le mouvement commence réellement.
- **Vitesse maximale** : Limitée par la stabilité mécanique et la puissance de la batterie.
