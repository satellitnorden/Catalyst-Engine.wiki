**General philosophy**

The Catalyst engine is built from the ground up to be a modern, very high-performing 3D engine. Although it is true that nearly 99% of code does **not** lie in performance-critical sections, I am a firm believer in good defaults. If you, by default, write code that is lean and efficient, not only does it give the code base a consistent and uniform feel, it makes it easier when it finally comes time to optimize performance-critical sections.

Right now all guidelines are uncategorized and stacked on top of each other, but this may change as points are added.

**Either declare a class final or make the destructor virtual**

When designing a class, the designer should know whether or not it is suitable to be used as a base class or not. If it is not meant to be used as a base class, that should be made explicit both to the reader and the compiler by declaring the class final. If, however, it can be used as a base class, the possibility that an object of a derived class might be deleted through a pointer to the base class must be considered, and then a virtual destructor is needed.