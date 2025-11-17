ayo (test)


# General Syntax

syntax


# Control Flow

control flow


# Uniform Variables

Uniform variables are defined by the parser, similar to that in a shader program. They take form of `v.blablabla` or `variable.blablabla`.

`v.emitter_bla` is unique to every emitter, and `v.particle_bla` is unique to every particle.

Cooler BBS had added a lot more variables about the state of the partices system, including emitter and particle attributes.

```psudo C++
void uniforms() {
    // here are all the variables we have:
    variable.particle_init_x
    variable.particle_init_y
    variable.particle_init_z
    variable.particle_index
    variable.particle_age
    variable.particle_lifetime
    variable.particle_random_1
    variable.particle_random_2
    variable.particle_random_3
    variable.particle_random_4
    variable.particle_x // GLOBAL position
    variable.particle_y // parametric position takes in local position!!!
    variable.particle_z
    variable.particle_displacement
    variable.particle_vx
    variable.particle_vy
    variable.particle_vz
    variable.particle_velocity // current velocity
    variable.particle_offset // initial velocity
    variable.particle_collisions // number of collisions the particle has made

    variable.emitter_age
    variable.emitter_lifetime
    variable.emitter_random_1
    variable.emitter_random_2
    variable.emitter_random_3
    variable.emitter_random_4
    variable.emitter_user_1 // user data, can be animated in real time
    variable.emitter_user_2
    variable.emitter_user_3
    variable.emitter_user_4
    variable.emitter_user_5
    variable.emitter_user_6
    variable.emitter_x // global position
    variable.emitter_y
    variable.emitter_z
    variable.emitter_displacement // distance from world origin
    variable.emitter_rx
    variable.emitter_ry
    variable.emitter_rz
    variable.emitter_pcount // number of particles
}
```