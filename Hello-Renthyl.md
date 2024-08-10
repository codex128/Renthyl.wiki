By default, JMonkeyEngine has uses a simple forward renderer, and while it can usually get by, it is not satisfactory for high-quality rendering because it is often too slow. Renthyl introduces FrameGraphs, which give users the chance to customize the rendering pipeline to best meet their application's needs with a practical modular interface.

The whole FrameGraph system is massive and quite complicated. If you have any questions or problems, don't hesitate to ask on the [JMonkeyEngine Forum](https://hub.jmonkeyengine.org/).

## What exactly is a FrameGraph?

A FrameGraph is a customizable rendering pipeline consisting of a series of modular passes. Passes have the ability to share resources (such as rendering results) with each other through the FrameGraph's special resource manager. The resource manager attempts to minimize the creation of expensive resources (such as textures) by reallocating them whenever the schedule allows.

## Creating and Using a FrameGraph

The first step for any application using Renthyl is to initialize Renthyl.

```java
Renthyl.initialize(application);
```

The next step to using a FrameGraph to render your application is to create one. You can either load one from a `.fg` binary file, or create one yourself from scratch. For this tutorial, we will use a factory class to quickly create one for us.

```java
FrameGraph fg = FrameGraphFactory.deferred(assetManager);
```

Now that the FrameGraph has been created, it must be added to a ViewPort it will render.

```java
viewPort.setPipeline(fg);
```

And that's it! That ViewPort's rendering will now totally be handled by the FrameGraph.

## Customizing a FrameGraph

Some FrameGraphs have special settings you can set to change how the FrameGraph renders the scene. The FrameGraph we picked out for this tutorial (deferred), has three such settings integrated. The base method for configuring a setting is `setSetting`.

```java
fg.setSetting("TileInfo", new TiledRenderGrid());
```

The method registers the object (TiledRenderGrid) under "TileInfo" in a map. FrameGraph internals will use the object found at the "TileInfo" key in certain rendering processes. In this case, the "TileInfo" setting controls how tiles are partitioned on the screen for a tiled lighting technique.

A common helper method for configuring a setting is `enableFeature`, which, due to how the FrameGraph works, stores 0 for true and -1 for false. This is commonly used for enabling or disabling whole chunks of passes.

```java
fg.enableFeature("UseLightTextures", true);
```

In this case, the `enableFeature` method is used to enable storing of lighting information in textures.