Power Type. An active power that allows the player to launch themselves in the opposite direction they are facing with an added explosion.

Type ID: `toomanyorigins:rocket_jump`

**Fields:**

`cooldown`, int: *The number of ticks the player has to wait between uses of this power.*

`damage_source`, [Damage Source](https://origins.readthedocs.io/en/latest/data_types/damage_source/#damage-source): *The damage source to be used. Controls e.g. the death message, invulnerabilities (e.g. towards fire), or whether armor is taken into account.*

`damage_amount`, float, default = 3.0: *The amount of damage dealt to the player upon using this ability.*

`speed`, double, default = 1.0: *A multiplicand to speed applied in each direction.*

`should_use_charged`, boolean, default = false: *Whether the Charged status effect should affect this ability.*

`hud_render`, [Hud Render](https://origins.readthedocs.io/en/latest/data_types/hud_render/): *Specifies how and if a cooldown bar is rendered.*

`key`, [Key](https://origins.readthedocs.io/en/latest/data_types/key/), default = "primary": *Which active key this power should respond to.*