# M-Golf

M-Golf is a fun browser based golf game made with Rapier Physics Three.js and modeling done in Blender. This project was inspired by [gwyf](https://gwyf.golf/) and other classic golf games.
<a href="https://woodtankgames.itch.io/m-golf"><img width="1401" height="753" alt="Screenshot 2026-10-05 at 6 28 14 PM" src="/public/assets/imgs/m-golf-level.png" /></a>

### Install & Run

This is a Vite project, below are the commands to run after cloning this repo.

```
npm install
```

```
npm run dev
```

## Resources

**Rendering:** 

- [Three.js Documentaion](https://threejs.org/docs/)
- ["The Book of Shaders" by Patricio Gonzalez Vivo and Jen Lowe](https://thebookofshaders.com/)
- ["Shader Patterns" by Bruno Simon Three.js Journey](https://threejs-journey.com/lessons/shader-patterns#pattern-4)

**Physics:**

- [Rapier Rigid Bodies](https://rapier.rs/docs/user_guides/javascript/rigid_bodies)
- [Rapier Colliders](https://rapier.rs/docs/user_guides/javascript/colliders)
- [Rapier Trimesh Collider](https://rapier.rs/docs/user_guides/javascript/colliders/#triangle-mesh)
- [Advanced Collision Detection](https://rapier.rs/docs/user_guides/javascript/advanced_collision_detection_js)

**Blender:**

- [Hole Creation](https://youtu.be/-0wyTP_Doxw?si=Gdw05NWRlOW6wagB)
  - "Blender Secrets, Youtube Channel. Video "Easy Holes with Beveled Vertices | Blender Secrets"

- [Loop-de-Loop](https://www.youtube.com/watch?v=oYDJ-lChOX8)
  - "Not So Greedy Games, Youtube Channel. Blender - How To make a Loop in 10 minutes!" 
  1. Gabriel who runs the channel has some really other cool videos, I say he's worth subscribing to.

The Golf Level Design done in blender uses these Types: Planes, Cylinders, Nurbs Path (don't export nurbs path/curve!) Modifiers being used are: Array, Curve, Solidify and, That's it!

## Contributing
- Create an issue before submitting the associated PR.
- *NOTE* Feature branch, Issue and PR names should be similarly named or ideally identical.
- Run `npx prettier --write path/to/changed` on TypeScript, GLSL and, markup code.

- **Build, Preview and Zip**:
  - Build and zip: from project root `npm run build` >> `cd dist && zip -r ../m-golf.zip . && cd ..`
  - Preview Build: from project root `npx vite preview`
  - CRITICAL: when building up the project, in dist/build folder make sure relative paths are used in the head of index.html e.g. (./assets and not /assets) this is important for submissions to sites like [itch.io](https://itch.io).

