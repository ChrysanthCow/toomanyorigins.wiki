Power Type. An active power that adds fuel to any furnace type block or lights up unlit campfires.

Type ID: `toomanyorigins:light_up_block`

**Fields:**

`cooldown`, int: The number of ticks the player has to wait between uses of this power.

`burn_time`, int: The amount of burn time added to furnaces when using this ability.

`particle`, string: ID of the particle type to use.

`particle_count`, int: The amount of particles to spawn when using this ability.

`sound`, string, optional: When defined, this is the ID of the sound event that will be played when the power is used.

`hud_render`, [Hud Render](https://origins.readthedocs.io/en/latest/data_types/hud_render/): Specifies how and if a cooldown bar is rendered.

`key`, [Key](https://origins.readthedocs.io/en/latest/data_types/key/), default = "primary": Which active key this power should respond to.