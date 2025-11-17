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
// here are all the variables we have:
void uniforms() {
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
    variable.emitter_vx // velocity in world space
    variable.emitter_vy // found by using the current location and subtracting the previous location
    variable.emitter_vz
    variable.emitter_velocity
}
```


# Parallel Processing

Parallel processing can be enabled in the particle settings with a toggle. After toggling, reload the particle.

In parallel mode, parallel ghfghfhjgfhghjjgjkhkhjjpbib


# Technical Differences

The vanilla BBS snowstorm uses the forward Euler integrator for particle motion in dynamic mode. In Cooler BBS, it is changed to be using the whole-step Verlet method to provide more stability over the position integration step. This means that the specific behavior of particles might be different from vanilla. There is currently no plan to make this an optional feature.