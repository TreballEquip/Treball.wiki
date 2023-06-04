# Logo SVG
Logo senzill realitzat mitjançant codi SVG que quan passem el mouse per sobre té una animació de rotació.

# Implementació del Joc
El videojoc es basa en una vista de perfil 2D. L'objectiu del jugador és fer que un coet ascendeixi evitant diferents obstacles i perills. La mecànica principal del joc és recollir combustible per mantenir el coet en vol, el que permet al jugador continuar avançant a través del joc.

* Joc infinit
* Power-Ups
* Power-Downs
* Consum continu de combustible
* Obstacles a esquivar
* Mobilitat en l'eix horitzontal
* Disparar projectil

## Power-Ups
Cada 16 segons es genera un power-up aleatori

![image](https://github.com/TreballEquip/Treball/assets/125288094/38308383-3e18-42b4-b35d-c403ca9ecfc1)

### BoxAmmo
Caixa de munició que quan col·lisiona amb el coet recupera 1 de munició.

![image](https://github.com/TreballEquip/Treball/assets/125288094/2a0adc86-eae9-48de-b266-c5c6bdaac1da)

### Shield
Escut que torna invencible al coet durant 15 segons. Canvia l'aspecte del coet.

![image](https://github.com/TreballEquip/Treball/assets/125288094/bf2b718f-4b66-41ec-a70a-0e26ecffb6f2)

### FuelBarrel
Barril de combustible que suma un 10% de combustible al coet

![image](https://github.com/TreballEquip/Treball/assets/125288094/7a42e0f1-e6f8-47a3-8f90-ab4e008e043f)

## Power-Downs
Cada [1, 15 segons] es gènera un power-down.

![image](https://github.com/TreballEquip/Treball/assets/125288094/420d0c89-237b-4c3d-b683-a5eadbb86ae4)

### FuelDownBarrel
Augmenta el consum del coet durant 10 segons.

![image](https://github.com/TreballEquip/Treball/assets/125288094/9460899b-84d3-413c-bd83-de0338e5d01b)




