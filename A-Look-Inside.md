# DuckEngine Wiki | A Look Inside

## Start Sequence

- Game.eventEmitter.emit(EVENTS.GAME.LOAD_BEGIN)
- Game.eventEmitter.emit(EVENTS.GAME.DRAW_SPLASH)
- Await Game.drawSplashScreen()
- Loop Game.stack.scenes asynchronously
  - Await Scene.preload()
  - Scene.create()
  - Game.eventEmitter.emit(EVENTS.GAME.LOAD_SCENE)
- Set isRendering to true
- Set isLoaded to true
- Game.eventEmitter.emit(EVENTS.GAME.LOAD_FINISH)
- If Game.config.onResumeRendering
  - Game.config.onResumeRendering('gameStart')
- Start loop

## Game Loop

- Game.clearFrame()
- Delta and Smooth Delta Time calculations
- If isRendering
  - Loop through visible scenes
    - Scene.currentCamera.begin()
    - Scene.__tick()
    - Scene.update()
    - Depthsort Scene.displayList
      - If renerableObject.visible
        - renderableObject._draw()
    - Scene.currentCamera.end()
- Set Game.oldTime to Game.now