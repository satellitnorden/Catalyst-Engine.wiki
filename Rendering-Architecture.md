# Rendering Architecture

The idea of the rendering architecture is to abstract away from the API-specific details and be able to communicate from game code to the rendering system in an API-agnostic manner. To do this, I have implemented a 3-layered approach, with each layer serving a different purpose.

**The API layer**

This is the layer where all the API specific things lives. This is basically a layer that does not care about the outside world - Nothing more than the minimal engine core code enters in here. This is basically a collection of utility functions/classes that makes it easier and more convenient to communicate with the API.

**The translation layer**

This is the layer that takes the incoming API-agnostic instructions and structures and translates them into something that the target API can understand. It is free to make the most of the API-specific features that exist and implement the rendering system in an as optimized manner as possible.

**The engine layer**

This is the layer that all game code communicates with. This is the layer that takes incoming instructions and structures and redirects them to the relevant translation layer based on the target API. Code outside of this layer should never have to care about what underlying API is used. This is also the layer that is responsible for doing non-target API-specific things, such as calculating the view matrix every frame.