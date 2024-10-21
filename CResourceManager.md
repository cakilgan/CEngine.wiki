Resource managment in CEngine is managed by CEResourceManager.

There is a core Resource<T> class that ancestor of FileResource,LoggerResource,DirectoryResource etc.

The Resource class is a generic representation of any resource in your game. It handles metadata for each resource and provides methods to manipulate metadata, such as adding or retrieving data.

Key Methods:
- saveMetaData() - Abstract method to save resource metadata.
- loadMetaData() - Abstract method to load resource metadata.
- addBooleanData(String name, boolean data) - Adds a boolean metadata field.
- getStringData(String name) - Retrieves string metadata by name.

A Resource class must have a ResourceID. And a ResourceID can be anything it can be a path like FileResource, it can be FontFile like FontResource.

You can create your own resources and use perfectly in engine.

All Resource Type That Exists In CEngine;

- LoggerResource (inherits FileResource)
- SchemaResource (inherits FileResource)
- ShaderResource (inherits FileResource)
- TextureFileResource (inherits FileResource)

- DirectoryResource
- FontResource
- ShaderProgramResource
- SpriteResource
- SpriteSheetResource
- TextureResource

# CResourceManager Class
Overview
The CResourceManager class is part of a resource management system designed to handle various types of resources in a game or graphics application. It provides a centralized way to add, retrieve, and manage resources such as textures, shaders, sprites, and directories.

## Structure
The class utilizes a HashMap to store resources, identified by unique string codes. Each resource is an instance of a generic Resource class that can handle different types of data. The class supports adding and retrieving resources of various types, ensuring efficient access and management.

## Fields
HashMap<String, Resource<?, ?, ?>> RESOURCES: A hash map that stores resources with a unique string code as the key.
## Constructor
public CResourceManager(): Initializes the RESOURCES hash map when an instance of CResourceManager is created.
## Key Methods
### Resource Management
#### Add Resources

public void addResource(String code, Resource<?, ?, ?> resource): Adds a resource to the RESOURCES map using a unique code.

public void addResource(Resource<?, ?, ?> resource): Adds a resource directly to the RESOURCES map without specifying a code.

#### Retrieve Resources

public Resource<?, ?, ?> getResource(String code): Retrieves a resource based on its unique code.

public FileResource getFileResource(String code): Retrieves a FileResource associated with the given code.

public DirectoryResource getDirectoryResource(String code): Retrieves a DirectoryResource associated with the given code.

public TextureResource getTextureResource(String code): Retrieves a TextureResource associated with the given code.

public ShaderProgramResource getShaderProgramResource(String code): Retrieves a ShaderProgramResource associated with the given code.

public SchemaResource getSchemaResource(String code): Retrieves a SchemaResource associated with the given code.

public SpriteResource getSpriteResource(String code): Retrieves a SpriteResource associated with the given code.

public SpriteSheetResource getSpriteSheetResource(String code): Retrieves a SpriteSheetResource associated with the given code.

## Texture and Sprite Management
### Get Context
public C2DTexture getTexture(String code): Returns the actual texture object from a TextureResource.

public C2DSprite getSprite(String code): Returns the actual sprite object from a SpriteResource.

public C2DSpriteSheet getSpriteSheet(String code): Returns the actual sprite sheet object from a SpriteSheetResource.

### Resource IDs
The resources are managed using a ResourceID system that ensures each resource has a unique identifier.

## Usage Example

To utilize the CResourceManager, you can create an instance and add resources like this:

```java
CResourceManager resourceManager = new CResourceManager();
resourceManager.addResource("texture1", new TextureResource("path/to/texture.png"));
C2DTexture texture = resourceManager.getTexture("texture1");
```
## Conclusion
The CResourceManager class is essential for efficiently managing and retrieving resources within a game or graphical application. It abstracts the complexities of resource handling, allowing developers to focus on game logic and rendering.
