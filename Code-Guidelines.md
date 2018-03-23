**General philosophy.**

The Catalyst engine is built from the ground up to be a modern, very high-performing 3D engine. Although it is true that nearly 99% of code does **not** lie in performance-critical sections, I am a firm believer in good defaults. If you, by default, write code that is lean and efficient, not only does it give the code base a consistent and uniform feel to it, it also makes it easier when it finally comes time to optimize performance-critical sections. Performance should always be a consideration in all aspects when making a game, and code is no exception.

Right now all guidelines are uncategorized and stacked on top of each other, but this may change as points are added.

**Either declare a class final or make the destructor virtual.**

When designing a class, the designer should know whether or not it is suitable to be used as a base class or not. If it is not meant to be used as a base class, that should be made explicit both to the reader and the compiler by declaring the class final. If, however, it can be used as a base class, the possibility that an object of a derived class might be deleted through a pointer to the base class must be considered, and then a virtual destructor is needed, otherwise nasty bugs may arise that leaks memory.

**Restrict pointers by default.**

Although not a standard part of C++, all major compilers has support for the "restrict" keyword which is a qualifier that can be applied to pointers to notify the compiler and the reader that within the scope that the pointer lives it does not alias with other pointers in the same scope of the same type. Most of the time, this is true, and qualifying the pointer with "restrict" enables some compiler optimizations. In the engine core, there is a compiler-agnostic "RESTRICT" define available, which should be used.

**Declare functions noexcept by default.**

The code in Catalyst Engine does not throw. That should be made clear to the compiler and the reader. If a third party library is known to throw, ensure that exceptions do not propagate out of calls into the library. Prefer using the "NOEXCEPT" define from the engine core instead of the standard "noexcept" keyword. Since this is a fairly new feature, support may not be there for all platforms the Catalyst Engine might eventually end up on, thus a define is needed.

**Const correctness.**

Const correctness is a good thing. Const correctness is your friend. Aside from giving the codebase a clean and uniform feel, it also tells other coders and future you a lot about the code and how it is meant to be used. If you find yourself in a position where you feel like you need to cast away const, that should be a strong indicator that you are doing something that you shouldn't do. On exception though...

**When returning an object by value, return it as non-const by default.**

When returning an object from a function by value, it is treated as an rvalue, making it eligible for moving. If it's marked const though, the compiler must generally reject it and instead copy the object, even if it is an rvalue. So, unless there's a compelling reason to do so, when returning by value, do not mark the returned object as const.

**Prefer the StaticArray<> class over C-style arrays**

The "StaticArray<>" class that implemented in the engine core is a "std::array<>"-like light wrapper around a C-style array. There should be basically no overhead to it, and keeps the code base consistent.

**If a function argument is integral and is expected to always be known at compile-time, make it a template argument.**

This will lead to longer compile-times and larger code size, but will yield faster runtime code and less instruction cache misses, which makes it worth it in the end.

**Prefer passing a pointer and a count to functions instead of passing one of the various array types.**

In the Catalyst Engine, there is both a DynamicArray and a StaticArray class defined. Along with that, there is the regular C-style array. C++ also has support for their own std::array and std::vector classes. Designing functions to take in a pointer and a count makes this function callable with any of the mentioned types, and yields great flexibility in how the caller allocates the memory for the array. If the values of a given container is known at compile-time, then a StaticArray/C-style array/std::array will be more efficient to allocate/deallocate since they are stack allocated, and can then without problems be sent to the function.