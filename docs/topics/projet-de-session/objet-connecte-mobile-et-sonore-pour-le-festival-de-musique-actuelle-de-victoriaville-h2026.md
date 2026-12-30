---
title: "Objet connecté mobile et sonore pour le Festival de Musique Actuelle de Victoriaville H2026"
---

# Objet connecté mobile et sonore pour le Festival de Musique Actuelle de Victoriaville H2026

# Instructions de montage

1. Enlever la pellicule des 2 côtés du châssis ![](../../assets/2021/12/PXL_20260419_212131229-300x169.jpg)
2. Visser la grille au châssis avec vis et écrou - prenez la vis qui est tout juste assez longue.  Attention la grille a un dessus et un dessous ![](../../assets/2021/12/PXL_20260419_213620862-scaled-e1776650035451-300x169.jpg) ![](../../assets/2021/12/PXL_20260419_213604608-300x169.jpg)
3. Les moteurs ont une extrusion cylindrique (jaune) qui entre du un trou du le châssis pour l'alignement ![](../../assets/2021/12/PXL_20260419_214015116-300x169.jpg) ![](../../assets/2021/12/PXL_20260419_214030804-300x169.jpg)
4. Utiliser 2 longues vis avec un écrou qui barre (lock nut) pour attacher chacun des 4 moteurs ![](../../assets/2021/12/PXL_20260419_215208838-scaled-e1776650410321-300x169.jpg) ![](../../assets/2021/12/PXL_20260419_215233566-scaled-e1776650445555-300x169.jpg)
5. Vous avez besoin de 2 contrôleurs L298N pour votre robot.  Fixez-les à un adapteur pour grille en utilisant des 2 vis M2 ou M3 (plus petits trous: M2 - première rangée dans le classeur en plastique) ![](../../assets/2021/12/PXL_20260419_220534483-300x169.jpg)
6. Enlevez les *jumpers * sur les broches ENA et ENB des L298N
7. Visser le support à Arduino avec des vis M3 ![](../../assets/2021/12/PXL_20260419_220935738-300x169.jpg)
8. Détacher prudemment l'Arduino d'un membre de l'équipe de la plaquette de maquettage - il faut que l'Arduino reste à peu près parallèle à la plaquette en le retirant pour éviter de crochir les broches.  Demandez à votre prof en cas de doute.
9. Poser l'Arduino sur le support en s'assurant d'avoir la bonne orientation.  Truc: il y a un *ground* de chaque côté qui sont à des positions différentes et sont facile à identifier avec les carrés blancs sur l'Arduino
10. Attacher la source d'alimentation 9V (piles Li-ion 16850 et USB-C) à son adaptateur pour la grille.  Utiliser les vis M3 les plus longues dans le classeur avec un écrou vissé jusqu'à la tête parce que ces vis sont un peu trop longues. ![](../../assets/2021/12/PXL_20260419_222551190-300x169.jpg)
11. Placer les composantes sur la grille comme montré.  Le côté avec l'Arduino est considéré l'avant du robot. Assurez-vous que la prise USB de la source d'alimentation soit sur l'avant et que le port USB d'Arduino soit accessible sur le côté. Ne posez pas les piles tout de suite ![](../../assets/2021/12/PXL_20260419_222903698-300x169.jpg) ![](../../assets/2021/12/PXL_20260419_222913080-300x169.jpg) ![](../../assets/2021/12/PXL_20260419_222919153-300x169.jpg)
12. Branchez les fils pour l'alimentation en premier (Rouge: 9V - Noir: Mise à la terre/Ground).  La paire de fil de plus gros calibre sert à relier les 2 L298N, et l'autre pour alimenter l'Arduino à travers le VIN. N'oubliez pas de brancher tous les *grounds* ensemble.
13. Branchez un câble USB-C dans la source d'alimentation:  une DEL devrait s'allumer sur chacun des composants.
14. Brancher les moteurs aux contrôleurs L298N (moteurs à droite au contrôleur à droite, moteurs à gauche au contrôleur à gauche).  Fil noir au terminal de gauche, rouge au terminal de droite (voir les photos plus haut)
15. Branchez pour terminer les fils entre l'Arduino et les contrôleurs (3 fils par moteur).  Le schéma suivant montrent ces branchements ![](../../assets/2021/12/RobotMecanumNano_schema-1.png)
16. Écrivez un programme test en utilisant l'article sur l'utilisation des L298N pour vérifier que chaque moteur peut être commandé.  ATTENTION ne jamais commander les moteurs si la source 9V n'est pas disponible (Piles en place ou USB-C branché)
17. Insérez les piles - les extrémités positives et négatives sont indiquées sur les piles et sur le support. Débrancher le USB-C est assurez-vous que les DEL des composants sont tous allumés.
18. Vérifier que votre programme de test fonctionne correctement sur piles.
19. Assembler les roues omnidirectionnelles (Mecanum) à l'aide des essieux jaunes à retenir en place avec une vis au centre de la roue. ![](../../assets/2021/12/PXL_20260419_223836009-300x169.jpg)
20. Mettre les roues en place - il y a 2 types de roues (orientations différentes).  Vue de haut, les rouleaux doivent former un X. ![](../../assets/2021/12/PXL_20260419_224623786-300x169.jpg)
21. Poser le robot sur un support et effectuer les tests de contrôle de moteur. **Toujours garder le robot sur son support quand il est sur une table.** ![](../../assets/2021/12/PXL_20260419_224735768-300x169.jpg) ![](../../assets/2021/12/PXL_20260419_224814470-300x169.jpg)
22. Utiliser la languette pour couper l'alimentation par pile lorsque vous rangez le robot. Insérez-la du côté négatif, une pile à la fois. ![](../../assets/2021/12/PXL_20260420_031057910-300x169.jpg)
