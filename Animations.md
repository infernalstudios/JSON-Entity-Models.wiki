Animation names in JEMs are important. If your animation names do not match the expected names, your animations will not run. This page will describe the general animations that are included for all mobs as well as specific animations for every mob that has extra animations beyond these shared ones.

Format on this page:<br>
* `animationName`, length of animation in ticks (20 ticks per second) or "loop" if a looping animation - Description of when animation plays

# All Mob Animations

* `death` - Animates the mob dying (replaces the Vanilla falling over animation)
* `hurt` - Animates when the mob takes damage
* `idle` - Animates while the mob is standing still
* `walk` - Animates while the mob is moving on land
* `swim` - Animates while the mob is moving on water

# Zombie Animations

* `aggressive` - Animates when the Zombie is aggressive towards an enemy (Vanilla raises the arms)
* `aggressive_hurt` - Animates when the Zombie is aggressive and hurt; doesn't control any of the bones that `aggressive` does so that they can play at the same time; essentially the `hurt` animation minus any bones that `aggressive` controls
* `aggressive_idle` - Animates when the Zombie is aggressive and idle; same as `idle` minus the bones that `aggressive` controls
* `aggressive_walk` - Animates when the Zombie is aggressive and walking; same as `walk` minus the bones that `aggressive` controls

# Skeleton Animations

* `aggressive_melee` - Animates when the Skeleton is not holding a bow and is aggressive
* `aggressive_bow` - Animates when the Skeleton _is_ holding a bow and is aggressive
* `aim` - Animates when the Skeleton is drawing back the bow
* `aggressive_hurt` - Animates when the Skeleton is aggressive or aiming and hurt; same as `hurt` minus the bones any of the `aggressive` or `aim` animations control
* `aggressive_idle` - Animates when the Skeleton is aggressive or aiming and idle; same as `idle` minus the bones any of the `aggressive` or `aim` animations control
* `aggressive_walk` - Animates when the Skeleton is aggressive or aiming and walking; same as `walk` minus the bones any of the `aggressive` or `aim` animations control

# Spider Animations

* `walk_neutral` - Animates when the Spider is walking and neutral towards players (e.g. during the day)
* `walk_hostile` - Animates when the Spider is walking and hostile towards players (e.g. during the night)

# Creeper Animations

* `swell` - Animates when the Creeper is swelling up to explode

# Iron Golem Animations

* `attack` - Animates when the Iron Golem attacks an entity
* `attack_hurt` - Animates when the Iron Golem is attacking and hurt; same as `hurt` minus the bones `attack` controls
* `attack_idle` - Animates when the Iron Golem is attacking and idle; same as `idle` minus the bones `attack` controls
* `attack_walk` - Animates when the Iron Golem is attacking and walking; same as `walk` minus the bones `attack` controls