# CEngine System

The **CEngine** class serves as the core system of the game engine, managing the fundamental functionality of the engine, including initialization, the game loop, and disposal. This class implements the **CEComponent** and **HasLogger** interfaces, controlling the engine's main lifecycle: initializing, looping, and shutting down.

CEngine operates using a component-based architecture, allowing different subsystems to be dynamically added, removed, and interact with each other. The system organizes various game functionalities as separate components managed by the **CEComponentSystem**.

## Main Components

- **CEngine**: The core engine class that initializes systems, manages the game loop, and handles resources.
- **CEngineLogger**: Its the logger of the engine itself it can be used on anon classes it handles the exception or errors of the engine throws them by default.
- **CEWindow**: Manages the game window, allowing configuration of properties like window size, title, and other parameters.
- **CEMouseCallback** and **CEKeyCallback**: Input system for capturing mouse and keyboard events.
- **CEResourceManager**: Manages game resources such as shaders, textures, and other assets.
- **CESceneSystem**: Handles scene management, processing, and updating scenes as required.
- **CEConsole**: The engine’s console that allows command-line interaction with the engine during runtime.
- **CGShader**: Manages shaders for graphics rendering, including default, batch, and debug shaders.

## Lifecycle

The engine operates through three main phases:

1. **Initialization (init)**: Components and systems are initialized in sequence, and necessary resources are loaded. For instance, the game window is created, and shaders are set up.

2. **Loop (loop)**: The engine enters its main loop, continuously updating components, processing the current scene, handling inputs, and rendering the game. The engine runs as long as the `shouldExit` flag is `false`.

3. **Disposal (dispose)**: When the engine shuts down, all components are released in sequence, ensuring a clean exit.

## Component System

The engine relies on a component-based structure, making it modular and easily extendable. There are two main component systems:

- **MAIN_SYSTEM**: Manages the core components of the engine. All key engine functionalities are processed through this system.
- **PUBLIC_SYSTEM**: Manages public components. External systems and modules can add their components here to integrate with the engine.

## Shader Management

Shader management is a key part of CEngine. Using the **CGShader** component, the engine handles three main shaders for graphics processing:

- **DEFAULT_SHADER**: The default shader for standard rendering.
- **BATCH_SHADER**: A shader used for batch processing.
- **DEBUG_SHADER**: A shader designed for debugging purposes.

The shaders are loaded and managed via the engine’s **RESOURCE_MANAGER** using **ShaderResource**, which reads shader files from the engine's resources.

## Engine Operation

- **CEWindow**: Handles window creation with configurations such as visibility and resize settings.
- **CEKeyCallback** and **CEMouseCallback**: Capture input events for real-time interaction with the engine.
- **CEResourceManager**: Manages resource loading, ensuring shaders, textures, and other assets are available during runtime.
- **CESceneSystem**: Updates and renders the current game scene on each frame of the loop.
- **CEConsole**: Provides a command-line interface to interact with the engine during development.

The component-based design allows the engine to be highly modular and extendable. New systems or components can be added dynamically, integrating seamlessly with existing functionality.
