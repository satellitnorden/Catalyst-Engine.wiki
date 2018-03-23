**General philosophy**

The Catalyst engine is built from the ground up to be a modern, very high-performing 3D engine. Although it is true that nearly 99% of code does **not** lie in performance-critical sections, I am a firm believer in good defaults. If you, by default, write code that is lean and efficient, not only does it give the code base a consistent and uniform feel, it makes it easier when it finally comes time to optimize performance-critical sections.

Right now all guidelines are uncategorized and stacked on top of each other, but this may change as points are added.

**Either declare a class final or make the destructor virtual**

When designing a class, the designer should know whether or not it is suitable to be used as a base class or not. If it is not meant to be used as a base class, that should be made explicit both to the reader and the compiler by declaring the class final. If, however, it can be used as a base class, the possibility that an object of a derived class might be deleted through a pointer to the base class must be considered, and then a virtual destructor is needed.

**Restrict pointers by default**

Although not a standard part of C++, all major compilers has support for the "restrict" keyword which is a qualifier that can be applied to pointers to tell the compiler and the reader that within the scope of the pointer it does not alias with other pointers in the same scope of the same type. Most of the time, this is true, and qualifying the pointer with "restrict" enables some compiler optimizations, so by default, declare every pointer restrict unless it does alias with other pointers in the same scope.

**Declare functions noexcept by default**

The code in Catalyst Engine does not throw. That should be made clear to the compiler and the reader. If a third party library is known to throw, ensure that exceptions do not propagate out of calls into the library.

**Const correctness**

Const correctness is a rad thing. Apply it EVERYWHERE. No really, if something can be marked const, it should be marked const. There's no penalty but just adds correctness to the code and makes the code more explicit in it's intentions. One exception though...

**When returning an object by value, return it as non-const by default**

When returning an object from a function by value, it is treated as an rvalue, making it eligible for moving. If it's marked const though, the compiler must generally reject it and instead copy the object, even if it's an rvalue. So, unless there's a compelling reason, when returning by value, don't mark the returned object as const.

**Prefer the StaticArray<> class over C-style arrays**

The "StaticArray<>" class that implemented in the engine core is a "std::array<>"-like light wrapper around a C-style array. There should be basically no overhead to it, and keeps the code base consistent.

***Prefer const (reference)/non-const (reference) Get() pairs instead of Get()/Set() pairs***

Consider that you want to modify the X component of the position of an entity. If all that exists is one Get()/Set() pair, of which the Get() returns a const-reference, from a client perspective you need to;

1. Get the position of the object.
2. Modify the X component on this local copy of the position.
3. Set the position again, triggering a write to both the X, Y and Z components, even though the Y and Z components hasn't changed!

This can be done in line instead if you have a get function that returns a non-const reference.

**If a function argument is integral and is expected to always be known at compile-time, make it a template argument.**

This will lead to longer compile-times and larger code size, but will yield faster runtime code and less instruction cache misses, which makes it worth it in the end.

**Prefer passing a pointer and a count to functions instead of passing one of the various array types.**

In the Catalyst Engine, there is both a DynamicArray and a StaticArray class defined. Along with that, there is the regular C-style array. C++ also has support for their own std::array and std::vector classes. Designing functions to take in a pointer and a count makes this function callable with any of the mentioned types, and yields great flexibility in how the caller allocates the memory for the array. If the values of a given container is known at compile-time, then a StaticArray/C-style array/std::array will be more efficient to allocate/deallocate since they are stack allocated, and can then without problems be sent to the function.