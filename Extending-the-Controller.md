The Controller is a bare-bones component which makes all the magic happen, but is useless by itself. All the movement code is provided by MovementController, which derives from the Controller. There are several virtual methods provided that can be overridden and extended with ease, which should allow to implement any functionality needed.

There are also modules, which receive callbacks from the controller after each tick. They are good for visual things like animations, but should not be relied on for actions that need accurate data like weapon shooting.

``