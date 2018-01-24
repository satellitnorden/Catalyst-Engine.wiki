**General philosophy**

The Catalyst engine is built from the ground up to be a modern, very high-performing 3D engine. Although it is true that nearly 99% of code does **not** lie in performance-critical sections, I am a firm believer in good defaults. If you, by default, write code that is lean and efficient, not only does it give the code base a consistent and uniform feel, it makes it easier when it finally comes time to optimize performance-critical sections.

Right now all guidelines are uncategorized and stacked on top of each other, but this may change as points are added.

**Either declare a class final or make the destructor virtual**

When designing a class, the designer should know whether or not it is suitable to be used as a base class or not. If it is not meant to be used as a base class, that should be made explicit both to the reader and the compiler by declaring the class final. If, however, it can be used as a base class, the possibility that an object of a derived class might be deleted through a pointer to the base class must be considered, and then a virtual destructor is needed.

**Restrict pointers by default**

Although not a standard part of C++, all major compilers has support for the "restrict" keyword which is a qualifier that can be applied to pointers to tell the compiler and the reader that within the scope of the pointer it does not alias with other pointers in the same scope of the same type. Most of the time, this is true, and qualifying the pointer with "restrict" enables some compiler optimizations, so by default, declare every pointer restrict unless it does alias with other pointers in the same scope.

**Declare functions noexcept by default**

The code in Catalyst Engine does not throw. That should be made clear to the compiler and the reader. If a third party library is known to throw, ensure that exceptions do not propagate out of calls into the library.