This article explains how the underlying system works, with an overview of each Class' role.

## Meet the Classes

The core system (the system that handles bullets) is comprised of 5 different types of classes. These are:

- Bullet
- BulletKit
- BulletPool
- BulletInterface
- BulletEnvironment

### Bullet

Bullets are internal structs that hold onto data unique to each bullet.

Each Bullet has a corresponding BulletKit and BulletPool that interact with each other.  The base Bullet struct and its Kits and Pools are all abstract classes that do not have implementation. Instead, different types of Bullets exist to give implementation.

### BulletKit

BulletKits are a Resource that store data of the common properties of Bullets in a BulletPool. For example, the user can set the spritesheet the bullets should render with. These properties can be set by the user by creating a new BulletKit Resource in Godot.

### BulletPool

BulletPools are an internal class that act as a home for Bullet objects and give Bullets functionality. It is the responsibility of the BulletPool to process movement, collision, and other behaviour of its Bullets.

The behaviour of BulletPools can be modified with its corresponding BulletKit.

 ### BulletInterface

BulletInterface is an exposed class for interfacing between the Godot environment and the internal STGodot classes. 

BulletInterface should be instantiated as a global singleton. In the default system it is under the name "Bullets".

BulletInterface gives the user most of the common functions such as spawning a bullet and checking collision.

### BulletEnvironment

BulletEnvironment is a GDScript class that acts as a home for BulletPools. Given a list of BulletKits with additional parameters of pool size and z-index, it instantiates the corresponding BulletPools. 

The BulletEnvironment Node will automatically register and deregister itself with the BulletInterface on SceneTree entry and exit. 

Only one BulletEnvironment should exist at any time. When structuring your game, make sure you do not have any scenarios where an imported scene has its own BulletEnvironment.

