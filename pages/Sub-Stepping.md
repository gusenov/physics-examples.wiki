# [What is substep? : Houdini](https://www.reddit.com/r/Houdini/comments/9j016f/what_is_substep/)

Substeps в контексте любой симуляции используется для корректировки/разбивки (refine) симуляции,
когда FPS слишком крупный/большой (coarse).

Когда симуляция работает с кинематографической частотой кадров (film frame rates),
1/24 секунда может быть не достаточно малым тактом (timestep) чтобы симуляция
работала точно (это приведет к oversmoothing fluid или частицы могут пропускать коллизии).
Поэтому нужно подразделять (subdivide) шаги симуляции чтобы избежать этих проблем.
Это называется substepping.

Есть также возможность делать substep внутри симуляции.
Такие вещи как grain solver принудительно используют дополнительные шаги
на каждом кадре (per frame) потому что так работает position based dynamics.
Но эти подшаги быстрее чем работа всей симуляции на более высоком substep level.

Substepping нужно избегать потому что это увеличивает стоимость симуляции.




# [Physics Sub-Stepping in Unreal Engine](https://docs.unrealengine.com/en-US/physics-sub-stepping-in-unreal-engine/)

Используя physics Sub-stepping можно сделать physics simulations более точными (accurate) и стабильными,
однако это будет стоить расходов по производительности.

- Max Substep Delta Time - Максимальное время в секундах, которое sub-step может занимать. Если full step занимает .05 секунд, Max Substep Delta Time установлено .025, то full step будет разбит на 2 sub-steps. Если full step занял существенное количество времени, например 2 полных секунды, то step будет равномерно разбит основываясь на значении Max Substeps, а не на 80 ```(2.0/0.025=80)``` sub-steps. Max Physics Delta Time задает лимит как много physics step может занимать.
- Max Substeps - Максимальное число sub-steps на которые можно разбить full step.

Variable frame rate хорош для hardware scalability, но создает проблемы для physics engine, который лучше всего работает со small fixed time steps.
Sub-stepping берет total frame time и делит на sub-steps.
Потом physics simulation тикает несколько раз за кадр.
Число sub-steps зависит от того насколько маленьким установлено max sub-step delta time.
Меньшее max sub-step time больше стабилизирует симуляцию, но увеличивает CPU расходы.

Sub-stepping скрыт от пользователя, что означает что некоторые вызовы physics engine интерполирует.




# [virtual int btDynamicsWorld::stepSimulation(btScalar timeStep, int maxSubSteps = 1, btScalar fixedTimeStep = btScalar(1.)/btScalar(60.))](https://pybullet.org/Bullet/BulletFull/classbtDynamicsWorld.html#a5ab26a0d6e8b2b21fbde2ed8f8dd6294)

```stepSimulation``` продвигает симуляции на ```'timeStep'``` секунд.

По умолчанию Bullet подразделяет timestep на constant substeps of each 'fixedTimeStep'.
Для того чтобы держать симуляцию real-time, максимальное число substeps может фиксироваться (clamped) по ```'maxSubSteps'```.
Можно отключить subdividing the timestep/substepping передав maxSubSteps=0 вторым аргументом в stepSimulation,
но тогда timeStep надо держать константным.




# [Stepping The World](https://web.archive.org/web/20180828121553/https://bulletphysics.org/mediawiki-1.5.8/index.php/Stepping_the_World)

# [bulletphysics - What does "step" mean in stepSimulation and what do its parameters mean in Bullet Physics?](https://stackoverflow.com/questions/12778229/what-does-step-mean-in-stepsimulation-and-what-do-its-parameters-mean-in-bulle)

# [bulletphysics - stepSimulation parameters in Bullet Physics](https://stackoverflow.com/questions/22825391/stepsimulation-parameters-in-bullet-physics)

# Википедия

- [Частота](https://ru.wikipedia.org/wiki/%D0%A7%D0%B0%D1%81%D1%82%D0%BE%D1%82%D0%B0)
- [Герц (единица измерения)](https://ru.wikipedia.org/wiki/%D0%93%D0%B5%D1%80%D1%86_(%D0%B5%D0%B4%D0%B8%D0%BD%D0%B8%D1%86%D0%B0_%D0%B8%D0%B7%D0%BC%D0%B5%D1%80%D0%B5%D0%BD%D0%B8%D1%8F))
- [Период](https://ru.wikipedia.org/wiki/%D0%9F%D0%B5%D1%80%D0%B8%D0%BE%D0%B4)
   - **[Период колебаний](https://ru.wikipedia.org/wiki/%D0%9F%D0%B5%D1%80%D0%B8%D0%BE%D0%B4_%D0%BA%D0%BE%D0%BB%D0%B5%D0%B1%D0%B0%D0%BD%D0%B8%D0%B9) — время между двумя последовательными прохождениями тела через одно и то же положение в одном и том же направлении, величина, обратная частоте.**
