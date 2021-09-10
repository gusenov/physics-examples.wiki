

| Rigid body | Mass | Can be moved   | body->setCollisionFlags                      | body->setActivationState   |
| ---------- | ---- | -------------- | -------------------------------------------- | -------------------------- |
| Dynamic    | > 0  | by the Bullet  |                                              |                            |
| Static     | = 0  | just collide   |                                              |                            |
| Kinematic  | = 0  | by the user    | ```btCollisionObject::CF_KINEMATIC_OBJECT``` | ```DISABLE_DEACTIVATION``` |

Bullet dynamics world каждый фрейм симуляции обновляет мировые координаты динамическим твердым телам.

Статические твердые тела не могут двигаться, с ними можно только столкнуться.

Кинематические твердые тела могут анимироваться пользователем.
Для этого надо отметить их флагом как кинематические.
**Во время анимации** надо выключать им sleeping/deactivation.
Кинематические твердые тела толкают динамические, но сами не толкаются динамическими.
Bullet dynamics world каждый фрейм симуляции с помощью getWorldTransform берет новые мировые координаты из btMotionState.
Стандартный MotionState - btDefaultMotionState.
Свой собственный MotionState можно унаследовать от интерфейса btMotionState.
MotionState для кинематического твердого тела **должен иметь механизм для отправки текущей позиции тела в MotionState**.

Все тела добавляются в Bullet dynamics world.

