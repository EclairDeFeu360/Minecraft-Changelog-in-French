![Ari active un distributeur qui tire une charge de vent vers le bas sur un lit de paille.](https://github.com/EclairDeFeu360/Minecraft-Changelog-in-French/blob/26.4-rc1/image.png)
## [Minecraft 26.4 Release Candidate 1](https://www.minecraft.net/en-us/article/minecraft-26-4-release-candidate-1)
- DP version 129.0 :
  - Les champs `uncertainty` et `power` du comportement de distributeur `minecraft:shoot_projectile`, qui règlent l'imprécision et la vitesse des projectiles, n'acceptent maintenant que des valeurs comprises entre 0 et 128
- [2 bugs fixés](https://mojira.dev/?project=MC&fix_version=26.4%20Release%20Candidate%201)
  - [MC-313660](<https://mojira.dev/MC-313660>) - Détruire un lit de paille joue l'événement sonore `block.straw_bed.break_leave` au lieu de `block.straw_bed.break`
  - [MC-313701](<https://mojira.dev/MC-313701>) - Le serveur ne répond plus puis finit par planter lorsque des distributeurs tirent des projectiles avec une puissance très élevée
