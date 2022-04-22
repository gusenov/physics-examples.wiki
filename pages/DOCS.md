Bullet Physics - библиотека для обнаружения столкновений (collision detection), 
динамики мягких (soft body) и твёрдых тел (rigid body). Применяется
в играх для real-time интерактивности, в фильмах для визуальных эффектов,
в робототехнике (robotics).




# Возможности

Дискретное и непрерывное обнаружение столкновений включая
ray и convex sweep test.

[Collision shapes](https://gamedev.stackexchange.com/a/62801) включают
concave и convex meshes и все базовые примитивы.

Maximal coordinate 6-degree of freedom rigid bodies (btRigidBody) 
connected by constraints (btTypedConstraint) 
as well as generalized coordinate multi-bodies (btMultiBody) 
connected by mobilizers using the articulated body algorithm.

Rigid body dynamics constraint solver.

Динамика легковых автомобилей (vehicle dynamics).

Контроллер персонажа.

[6DOF](https://en.wikipedia.org/wiki/Six_degrees_of_freedom) 
и cone twist constraint для рэгдоллов (ragdolls).

Soft Body dynamics для одежды, веревок.

Maya Dynamica plugin.

Blender integration.

Бинарный .bullet формат и импорт для [URDF](http://wiki.ros.org/urdf),
[Wavefront obj](https://en.wikipedia.org/wiki/Wavefront_.obj_file),
[Quake bsp](https://quakewiki.org/wiki/Quake_BSP_Format).




Главная задача физического движка выполнять collision detection,
выполнять столкновения (resolve collisions) и предоставлять обновленные
преобразования мировых координат (world transform) для всех объектов.
Имеются ввиду преобразования мировых координат для центра масс твердых тел
и преобразованные вершины (transformed vertices) для мягких тел.




# Software Design

Bullet спроектирован настраиваемым и модульным. Пользователь может:

- использовать только collision detection component;
- использовать rigid body dynamics component без soft body dynamics component;
- использовать малую часть библиотеки и расширять библиотеку;
- выбирать между single precision и double precision версиями библиотеки;
- использовать кастомный memory allocator;
- подключать собственный performance profiler или debug drawer.

![Главные компоненты](img/main-components.png)

Самые важные структуры данных и стадии вычислений в Bullet physics pipeline.
Этот пайплайн выполняется слева направо, начиная с применения гравитации 
и заканчивая position integration, обновляющей world transform.

![](img/data-structures-and-computation-stages.png)




# Rigid Body Physics Pipeline

Все вычисление физического пайплайна и структуры данных представлены в 
Bullet посредством dynamics world. Имплементация по умолчанию
```btDiscreteDynamicsWorld```. Bullet позволяет выбирать некоторые части
dynamics world явно:

- broadphase collision detection;
- narrowphase collision detection (dispatcher);
- constraint solver.




# Базовые типы данных

Базовые типы данных, управление памятью и контейнеры расположены в
*Bullet/src/LinearMath*.

```btScalar``` - floating point число. По умолчанию это typedef для float.
Если определить ```BT_USE_DOUBLE_PRECISION``` в *Bullet/src/LinearMath/btScalar.h*
то будет double.

```btVector3``` - 3D-позиции и вектора могут быть представлены с 
использованием ```btVector3```. ```btVector3``` имеет 3 скалярных компонента x, y, z.
Есть также четвертый w компонент для выравнивания и SIMD-совместимости.
Над ```btVector3``` могут выполняться операции сложения, вычитания и получения 
длины вектора. 

```btQuaternion``` и ```btMatrix3x3``` - 3D-ориентации и повороты могут
быть представлены используя ```btQuaternion``` или ```btMatrix3x3```.

```btTransform``` - комбинация позиции и ориентации. Может использоваться для
трансформации точек и векторов из одного координатного пространства в другое.
Масштабирование и сдвиги (shearing) запрещены.

Bullet использует правостороннюю систему координат:

![Right­‐handed coordinate system](img/right­‐handed-coordinate-system.png)

```btTransformUtil```, ```btAabbUtil``` - общие утилитарные функции для
трансформаций (transforms) и AABBs.




# Управление памятью, выравнивание, контейнеры

Иногда важно чтобы данные были выровнены по 16-byte, например при использовании
SIMD или DMA transfers на Cell SPU. Bullet предоставляет аллокаторы памяти
по умолчанию, которые управляют выравниванием и разработчики могут сделать
свои аллокаторы памяти. Все аллокации памяти в Bullet используют:

- ```btAlignedAlloc``` который позволяет задать размер и выравнивание.
- ```btAlignedFree``` освобождает память выделенную ```btAlignedAlloc```.

Для того чтобы перекрыть аллокаторы памяти по умолчанию можно выбирать из:

- ```btAlignedAllocSetCustom``` - используется когда ваш кастомный аллокатор не поддерживает выравнивание.
- ```btAlignedAllocSetCustomAligned``` - может быть использован для установки кастомного аллокатора выровненной памяти.

Для того чтобы убедиться что структура или класс будут автоматически выровнены
можно использовать макрос ```ATTRIBUTE_ALIGNED16(type) variablename``` - 
создает 16-byte aligned переменную.

Иногда нужен массив объектов. В Bullet в целях портативности и совместимости
для этого есть свой класс ```btAlignedObjectArray```. Он напоминает 
```std::vector```. Использует aligned allocator чтобы гарантировать
выравнивание. У него есть методы для сортировки массива используя quick sort 
или heap sort.

Чтобы настроить Microsoft Visual Studio Debugger на отображение 
```btAlignedObjectArray``` и ```btVector3``` нужно следовать инструкциям из файла
*Bullet/msvc/autoexp_ext.txt*.

![MSVC Debug Visualization](img/msvc-debug-visualization.png)




# Timing и Performance Profiling

Для обнаружения узких мест в производительности Bullet использует макросы
для иерархического замера производительности:

- ```btClock``` замер времени используя микросекундную точность.
- ```BT_PROFILE(section_name)``` отмечает начало profiling-секции.
- ```CProfileManager::dumpAll();``` дамп вывода иерархической производительности в консоль. Вызывайте это после stepping-а симуляции.
- ```CProfileIterator``` класс позволяющий итерировать по profiling-дереву.

Profiler не использует memory allocator, поэтому его можно отключить
при проверках на утечки памяти, или при release-сборке приложения.

Profiling feature может быть отключена определением ```#define BT_NO_PROFILE 1```
в *Bullet/src/LinearMath/btQuickProf.h*.




# Отладочная отрисовка

Визуальная отладка стуктур данных симуляции может быть полезной.
Это может помочь убедиться в том, что данные физической симуляции
соответствуют графическим данным. Также будут показаны проблемы масштабирования,
bad constraint frames и limits.

```btIDebugDraw``` это интерфейсный класс используемый для визуальной отладки.
Наследуйте свой класс и имплементируйте виртуальный метод ```drawLine``` и
другие методы. Присвойте кастомный debug drawer к dynamics world используя
метод setDebugDrawer. Далее можно рисовать специальные отладочные фичи 
установив режим для debug drawer:

```
dynamicsWorld->getDebugDrawer()->setDebugMode(debugMode);
```

Для отладочной отрисовки надо на каждом фрейме вызывать
```world-> debugDrawWorld();```. Эта фича поддерживается как 
```btCollisionWorld``` так и ```btDiscreteDynamicsWorld```.

Некоторые отладочные режимы:

- ```btIDebugDraw::DBG_DrawWireframe```
- ```btIDebugDraw::DBG_DrawAabb```
- ```btIDebugDraw::DBG_DrawConstraints```
- ```btIDebugDraw::DBG_DrawConstraintLimits```

По умолчанию все объекты визуализируются в заданном отладочном режиме.
Можно отключить debug drawing для определенных объектов:

```
int f = objects->getCollisionFlags();
ob->setCollisionFlags(f|btCollisionObject::CF_DISABLE_VISUALIZE_OBJECT);
```




# Collision Detection

Collision detection предоставляет алгоритмы ускоряющие структуры для
запросов ближайшей точки (distance and penetration), ray и convex sweep тесты.
Главные структуры данных:

- ```btCollisionObject``` объект у которого есть world transform и collision shape.
- ```btCollisionShape``` описывает collision shape у collision object, например box, sphere, convex hull или triangle mesh. Один collision shape может совместно использоваться множеством collision объектов.
- ```btGhostObject``` специальнынй btCollisionObject, полезный для fast localized collision queries.
- ```btCollisionWorld``` хранит все btCollisionObjects и предостовляет интерфейс для выполнения запросов.

Broadphase collision detection предоставляет ускоряющую структуры для быстрого
отсева пар объектов на основе axis aligned bounding box (AABB) overlap.
Доступны несколько broadphase acceleration structures:

- ```btDbvtBroadphase``` использует быструю dynamic bounding volume иерархию основанную на AABB tree.
- ```btAxisSweep3``` и ```bt32BitAxisSweep3``` имплементируют инкрементальный 3d sweep и prune.
- ```btSimpleBroadphase``` это brute force reference имплементация. Медленная но легкая для понимания и полезная для отладки и тестирования более продвинутой broadphase.

Broadphase добавляет и удаляет overlapping pairs из pair cache.
Overlapping pairs постоянны во времени и могут кэшировать информацию такую
как previous contact constraint forces которая может использоваться для
‘warmstarting’: использование предыдущего решения для 
converge faster towards constraint solving.

Collision dispatcher итерирует по парам, ищет подходящий collision algorithm
основываясь на типе вовлеченных объектов и выполняет collision algorithm
вычисляя точки касания (contact points).

```btPersistentManifold``` - это contact point cache для хранения точек
касания для заданной пары объектов.




## Collision Shapes

Bullet поддерживает большое множество различных collision shapes и можно также
добавлять свои. Для лучшей производительности и качества важно выбирать
collision shape соответственно назначению. Диаграмма для принятия решения:

![](img/collision-shapes.png)


## Convex-примитивы

Большинство примитивных фигур отцентрованы вокруг начала (origin) их local coordinate frame:

- ```btBoxShape``` : Box определяетсяс через half extents (half length - половина длины) его сторон.
- ```btSphereShape``` : Сфера определяется радиусом.
- ```btCapsuleShape``` : Капсула вокругу Y оси. Также ```btCapsuleShapeX/Z```.
- ```btCylinderShape``` : Цилиндр вокруг Y оси. Также ```btCylinderShapeX/Z```.
- ```btConeShape``` : Конус вокруг Y оси. Также ```btConeShapeX/Z```.
- ```btMultiSphereShape``` : Выпуклая оболочка (convex hull) из нескольких сфер, которые могут быть использованы для создания капсулы (путем передачи 2 сфер) или других convex-фигур.


## Compound Shapes

Множество convex shapes могут быть скомбинированы в composite или compound shape 
используя ```btCompoundShape```. Это concave shape сделанный из
convex sub parts, которые называются child shapes. Каждый child shape имеет
свой собственный local offset transform, относительно ```btCompoundShape```.
Хорошей идее является аппроксимация concave shapes используя коллекцию
convex hulls, и хранение их в ```btCompoundShape```. Можно настроить центр масс
используя утилитарный метод ```btCompoundShape::calculatePrincipalAxisTransform```.


## Convex Hull Shapes

Bullet поддерживает несколько способов представления convex triangle мешей.
Самый легкий способ это создать ```btConvexHullShape``` и передать в него
массив вершин. В некоторых случаях графический меш содержит слишком много
вершин чтобы использовать их напрямую в ```btConvexHullShape```. В этом случае
надо уменьшить количество вершин.




# Collision Filtering (selective collisions)

Bullet предоставляет три легких пути для того чтобы убедиться что только
определенные объекты сталкиваются друг с другом:

- masks;
- broadphase filter callbacks;
- nearcallbacks.

It is worth noting that mask-based collision selection happens a lot further up 
the toolchain than the callback do.

Вкратце, если масок достаточно для ваших целей - используйте их,
они лучше по производительности и проще в использовании.

Не стоит втискивать что-то в mask-based selection system что очевидно
не подходит только потому что производительность может быть чуть-чуть лучше.

## Фильтрация коллизий с использованием масок

Bullet поддерживает битовые маски для решения когда должны или не должны
сталкивать другие вещи или наоборот принимать столкновения:

```
int myGroup = 1;
int collideMask = 4;
world->addCollisionObject(object,myGroup,collideMask);
```

В течение broadphase collision detection overlapping pairs добавляются в
pair cache только если маска соответствует группе других объектов 
(```needsBroadphaseCollision```)

```
bool collides = (proxy0->m_collisionFilterGroup & proxy1->m_collisionFilterMask) != 0;
collides = collides && (proxy1->m_collisionFilterGroup & proxy0->m_collisionFilterMask);
```

Если типов объектов больше 32 бит доступных в масках, или некоторые коллизии
включены или выключены базируясь на других факторах, тогда есть несколько
путей для регистрации callback-ов имплементирующих кастомную логику и
для передачи только нужных вам коллизий.

## Фильтрация коллизий с использованием Broadphase Filter Callback

Один из эффективных способов это зарегистрировать broadphase filter callback.
Этот callback вызывается на раней стадии collision pipeline и предотвращает
генерацию collision pairs.

```cpp
struct YourOwnFilterCallback : public btOverlapFilterCallback
{
    // return true when pairs need collision
    virtual bool needBroadphaseCollision(btBroadphaseProxy* proxy0,btBroadphaseProxy* proxy1) const
    {
        bool collides = (proxy0->m_collisionFilterGroup & proxy1->m_collisionFilterMask) != 0;
        collides = collides && (proxy1->m_collisionFilterGroup & proxy0->m_collisionFilterMask);
        
        //add some additional logic here that modified 'collides'
        return collides;
    }
};
```

Создание объкта этого класса и регистрация callback-а:

```cpp
btOverlapFilterCallback * filterCallback = new YourOwnFilterCallback();
dynamicsWorld->getPairCache()->setOverlapFilterCallback(filterCallback);
```

## Фильтрация коллизий с использованием кастомного NearCallback

Другой callback может быть зарегистрирован на narrowphase, когда все
пары сгенерированы broadphase. ```btCollisionDispatcher::dispatchAllCollisionPairs```
вызывает narrowphase nearcallback для каждой пары которая проходит 
'btCollisionDispatcher::needsCollision' тест.

```cpp
void MyNearCallback(btBroadphasePair& collisionPair, btCollisionDispatcher& dispatcher, btDispatcherInfo& dispatchInfo) {
    // Do your collision logic here
    // Only dispatch the Bullet collision information if you want the physics to continue
    dispatcher.defaultNearCallback(collisionPair, dispatcher, dispatchInfo);
}

mDispatcher->setNearCallback(MyNearCallback);
```

## Наследование класса от btCollisionDispatcher

Другой мелкозернистый способ контроля collision dispatch, можно унаследовать
свой класс от btCollisionDispatcher и перекрыть один или несколько следующих
методов:

```cpp
virtual bool needsCollision(btCollisionObject* body0, btCollisionObject* body1);
virtual bool needsResponse(btCollisionObject* body0, btCollisionObject* body1);
virtual void dispatchAllCollisionPairs(btOverlappingPairCache* pairCache, const btDispatcherInfo& dispatchInfo, btDispatcher* dispatcher) ;
```




# Rigid Body Dynamics

Rigid body dynamics имплементирована поверх collision detection модуля.
Она добавляет forces, mass, inertia, velocity и constraints.

- ```btRigidBody``` используется для симуляции single 6-degree of freedom движущихся объектов. ```btRigidBody``` унаследован от ```btCollisionObject```, поэтому он наследует его world transform, friction и restitution и добавляет linear и angular velocity.
- ```btTypedConstraint``` - это базовый класс для rigid body constraints, включая 
  - ```btHingeConstraint```, 
  - ```btPoint2PointConstraint```, 
  - ```btConeTwistConstraint```, 
  - ```btSliderConstraint``` 
  - и ```btGeneric6DOFconstraint```.
- ```btDiscreteDynamicsWorld``` это UserCollisionAlgorithm btCollisionWorld, и контейнер для rigid bodies и constraints. Он предостовляет stepSimulation.
- ```btMultiBody``` - это альтернативное представление rigid body иерархии используя обобщенные (или урезанные) координаты, используя articulated body algorithm от Roy Featherstone. Иерархия дерева начинается с fixed или floating base и child bodies, также называемых links, соединенных с помощью joints
  - 1-DOF revolute joint (похожий на btHingeConstraint для btRigidBody), 
  - 1-DOF prismatic joint (похожий на btSliderConstraint).

```btMultiBody``` был введен в Bullet Physics SDK недавно, и все еще в процессе разработки.




## Static, Dynamic и Kinematic Rigid Bodies

Есть три различных типа объектов в Bullet:

- Dynamic (движущиеся) rigidbodies
  - positive mass
  - каждый фрейм симуляции dynamic-и будут обновлять свои world transform
- Static rigidbodies
  - zero mass
  - не могут двигаться, только сталкиваться (collide)
- Kinematic rigidbodies
  - zero mass
  - могут анимироваться пользователем, но это будет только однонаправленное взаимодействие: динамические объекты будут отталкиваться, но не будет восприниматься влияние от динамических объектов.
  
Все они нуждаются в добавлении в dynamics world.
Rigid body может быть назначен collision shape.
Эта форма может быть использована для вычисления distribution of mass также
называемого тензор инерции (inertia tensor).


## Center of mass World Transform

В Bullet world transform у rigid body всегда равен его центру масс
(and its basis also defines its local frame for inertia).
Local inertia tensor зависит от формы и класс btCollisionShape предоставляет
метод для расчета local inertia, для заданной массы.

Этот world transform должен быть rigid body transform, что означает, что
он не должен содержать масштабирования, сдвига и прочего. Если нужно 
масштабировать объект, то можно масштабировать collision shape. 
Другие трансформации такие как сдвиг (shear), могут быть применены (baked) к
вершинам triangle mesh, если необходимо.

Если collision shape не выровнен с center of mass transform, он может быть
сдвинут для соответствия. Для этого можно использовать btCompoundShape
и использовать child transform чтобы сдвинуть child collision shape.


## Что такое MotionState?

MotionStates это способ для Bullet сделать всю трудную работу за вас чтобы
world transform объектов были симулированы в рендеринг программы.
В большинстве ситуаций, game loop будет итерировать через все объекты
участвующие в симуляции перед каждым фреймом. Для каждого объекта, нужно
обновить позицию визуализируемого объекта получив ее от *physics body*.
Bullet использует то что называется MotionStates.

Преимущества:

- Вычисления связанные с движущимися телами выполняются только для тел, которые двинулись; нет смысла обновлять позиции визуализируемого объекта каждый фрейм, если он не двигался.
- Не нужно делать визуализацию в них. Можно по сети передать уведомлениее, что тело совершило движение.
- Интерполяция имеет значение в контексте чего-нибудь видмого на экране. Bullet управляет интерполяцией тела через MotionStates.
- Можно отслеживать сдвиг между графическим объектом и center of mass transform.


### Интерполяция

Bullet знает как интерполировать движение тела.
Имплементация интерполяции сделана через MotionStates.

Если спросить позицию тела через btCollisionObject::getWorldTransform или
через btRigidBody::getCenterOfMassTransform, то он вернет позицию, которая была
в конце last physics tick. Это полезно для многих вещей, но в рендеринге
нужна какая-то интерполяция. Bullet интерполирует трансформацию (transform) тела перед
передачей значения в setWorldTransform.

Если нужна non-interpolated позиция тела (которая будет позицией как если бы
она была вычислена на конце последнего physics tick) используйте 
btRigidBody::getWorldTransform() и запрашивайте у тела напрямую.


### So how do I use one?

MotionStates используются в двух местах в Bullet.

Первое, когда тело впервые создается. Bullet захватывает начальную позицию тела
из motionstate когда тело заходит в симуляцию.

Bullet вызывает getWorldTransform со ссылкой на переменную в которой вы хотите получить transform-информацию.

Bullet вызывает getWorldTransform на kinematic телах. 

После первого обновления, в течение симуляции Bullet вызывает motion state для тела чтобы двигать это тело вокруг.

Bullet вызывает setWorldTransform с transform-ом тела, для вас чтобы обновить ваш объект соответственно.

Чтобы имплементировать что-то одно, наследуйте btMotionState и перекройте (override) getWorldTransform и setWorldTransform.


### ```DefaultMotionState```

Хотя это рекомендуется, но необязательно наследовать свой собственный motionstate от интерфейса btMotionState.
Bullet предоставляет motionstate по умолчанию. Просто сконструируйте его с transform-ом по умолчанию:

```
btDefaultMotionState* ms = new btDefaultMotionState();
```


# Kinematic тела

Если вы планируете анимировать или двигать static объекты, то нужно отметить
их флагом kinematic. Также выключить sleeping/deactivation для них 
**во время анимации**. Это означает что Bullet dynamics world будет брать новый 
worldtransform из btMotionState каждый фрейм симуляции.

```cpp
body->setCollisionFlags( body->getCollisionFlags() | btCollisionObject::CF_KINEMATIC_OBJECT);
body->setActivationState(DISABLE_DEACTIVATION);
```

Если вы используете kinematic тела, то getWorldTransform вызывается на каждом 
шаге симуляции. Это означает, что kinematic body's motionstate должен иметь
механизм для push-а текущей позиции kinematic тела в motionstate.


# Simulation frames и interpolation frames

По умолчанию, Bullet physics simulation работает с внутренней фиксированной
частотой кадров (framerate) 60 Hertz (0.01666). Игра или приложение может 
иметь другой или даже переменный framerate. Чтобы отвязать (decouple)
framerate приложения от framerate симуляции, в stepSimulation встроен метод
автоматической интерполяции: когда delta time приложения меньше внутреннего
фиксированного timestep, Bullet интерполирует world transform и пошлет
interpolated worldtransform в btMotionState, без выполнения физической
симуляции. Если timestep приложения больше 60 hertz, более 1 шага симуляции
может быть выполнено в течение каждого вызова ‘stepSimulation’. Пользователь
может ограничить максимальное число шагов симуляций передав максимальное 
значение в качестве второго аргумента.

Когда создаются rigidbodies, они получают начальный worldtransform от btMotionState,
используя btMotionState::getWorldTransform. Когда запущена симуляция, с помощью
stepSimulation, новый worldtransform обновляется для активных rigidbodies используя
btMotionState::setWorldTransform.

Динамические rigidbodies имеют положительную массу, и их движение детерменируется симуляцией. 
Static и kinematic rigidbodies имеют нулевую массу. 
Static объекты никогда не должны передвигаться пользователем.
