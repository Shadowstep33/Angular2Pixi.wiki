**I will be posting more examples and info as I write them up. Consider this document a living, breathing thing.**

Angular2Pixi (a2p) is a library for conveniently creating Pixi applications in Angular2. The ideal goal is that you can create Pixi scenes with markup and minimal coding. a2p provides a set of components and providers for including Pixi in your application and making scenes easily. Generally, the flow is as follows:

- Create renderer
- Add scene to renderer
- Add sprites to scene

And that's it! In (somewhat) of pseudo-code, the above would look like:

```
<renderer>
    <scene>
      <sprite></sprite>
    </scene>
</renderer>
```

and with some simple markup, you now have a Pixi application. That is obviously a bit simplistic, but you can reference the other pages of this wiki for how to correctly use (and extend) each component. 

I love Angular 2 and love Pixi and was sad to find out there wasn't a good integration between the two. This is a personal project from me and was created to facilitate the development of a game I am currently working on. a2p is being actively developed and all suggestions and discussion are welcome. If you're interested in contributing, feel free to contact me.

**Note: The next version will be 1.0.0. If you were using < v0.0.15, then you may need to refactor your code. I was attempting to do semantic versioning, but forgot that the last couple patches actually should have qualified as major versions :) Because a2p is so early in its lifecycle, I would like to wait for it to be stable before qualifying as v1**