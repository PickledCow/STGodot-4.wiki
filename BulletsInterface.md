Show up please.
## Description
Huh?
## Properties
|Type|Name|Default Value|
|-|-|-|
|[int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [NO_CHANGE](#int-NO_CHANGE) |`-16777216`|
## Methods
|Return Type|Name|
|-|-|
|[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)|collect_and_magnet(item_kit: [BasicItemKit](https://github.com/PickledCow/STGodot-4/wiki/BasicItemKit), target_node: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), position: [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html), collection_radius: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), magnet_radius: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))|
|[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)|collide_and_graze(bullet_kit: [BasicBulletKit](https://github.com/PickledCow/STGodot-4/wiki/BasicBulletKit), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), hitbox_radius: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), graze_radius: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))|
|[PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html)|create_item(item_kit: [BasicItemKit](https://github.com/PickledCow/STGodot-4/wiki/BasicItemKit), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), speed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), angle: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), spin: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), item_data: 
[PackedFloat64Array](https://docs.godotengine.org/en/stable/classes/class_packedfloat64array.html))|
|[PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html)|create_particle(particle_kit: [BasicParticleKit](https://github.com/PickledCow/STGodot-4/wiki/BasicParticleKit), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), drift: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), rotation: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), size: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), color: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html))|
|[PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html)|create_shot_a1(bullet_kit: [BasicBulletKit](https://github.com/PickledCow/STGodot-4/wiki/BasicBulletKit), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), speed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), angle: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), bullet_data: [PackedFloat64Array](https://docs.godotengine.org/en/stable/classes/class_packedfloat64array.html), fade: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))|
|[PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html)|create_shot_a2(bullet_kit: [BasicBulletKit](https://github.com/PickledCow/STGodot-4/wiki/BasicBulletKit), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), speed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), angle: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), accel: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), max_speed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html), bullet_data: [PackedFloat64Array](https://docs.godotengine.org/en/stable/classes/class_packedfloat64array.html), fade: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|get_bullets_environment()|
|[float](https://docs.godotengine.org/en/stable/classes/class_float.html)|get_damage(id: [PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html))|
|[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)|get_is_auto_collected(item_id: [PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html))|
|[Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)|get_position(id: [PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html))|
|[int](https://docs.godotengine.org/en/stable/classes/class_int.html)|get_total_active_bullets()|
|void|magnet_all(item_kit: [BasicItemKit](https://github.com/PickledCow/STGodot-4/wiki/BasicItemKit), target_node: [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html))|
|void|mount(bullets_environment: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html))|
|void|set_damage(id: [PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html), damage: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))|
|void|set_position(id: [PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html), position: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html))|
|void|unmount(_unnamed_arg0: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html))|
## Property Descriptions
### [`int`](https://docs.godotengine.org/en/stable/classes/class_int.html) `NO_CHANGE`
Value for bullet transform functions to tell the BulletsInterface to not modify this parameter.
## Method Descriptions
### [`Array`](https://docs.godotengine.org/en/stable/classes/class_array.html) `collect_and_magnet`
- arst
- farts

Marks items that are touched or grazed as collected or magneted.
### [`Array`](https://docs.godotengine.org/en/stable/classes/class_array.html) `collide_and_graze`
### [`PackedInt64Array`](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html) `create_item`
### [`PackedInt64Array`](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html) `create_particle`
### [`PackedInt64Array`](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html) `create_shot_a1`
### [`PackedInt64Array`](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html) `create_shot_a2`
### [`Node`](https://docs.godotengine.org/en/stable/classes/class_node.html) `get_bullets_environment`
### [`float`](https://docs.godotengine.org/en/stable/classes/class_float.html) `get_damage`
### [`bool`](https://docs.godotengine.org/en/stable/classes/class_bool.html) `get_is_auto_collected`
### [`Vector2`](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `get_position`
### [`int`](https://docs.godotengine.org/en/stable/classes/class_int.html) `get_total_active_bullets`
### void `magnet_all`
### void `mount`
### void `set_damage`
### void `set_position`
### void `unmount`