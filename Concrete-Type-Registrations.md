Sometimes you need to register a type that doesn't implement any interfaces, either because the class is written by someone else or just don't need an interface. In either case, you have a class that depends on the concrete class, and you'd like to be able to resolve it using cdif. You're in luck! Registration of concrete classes is the simplest form of creating registrations.

# Simple Type Registrations

If you have a class you need to register and it either has no constructor parameters, or you can easily register all the constructor's parameters with cdif, it's extremely easy to register it with cdif. Nearly all registrations begin with a call to the `cdif::Container::bind` template method. `bind` takes one or more template type parameters, the first is type of the class you wish to register followed by each constructor parameter for the registered type. This allows you to specify which constructor to call (by explicitly naming the type arguments the constructor takes). If you wish to call the default constructor, all you need to do is provide the name of the registered type to `bind` and you're done. Let's take a look at an example:

```cpp
#include "cdif.h"

#include <string>

class A
{
private:
    std::string m_var;
public:
    A(const std::string& var)
        : m_var(var) {}
};

int main() {
    // Create the IoC container
    auto container = cdif::Container();

    // Register std::string using the default constructor
    container.bind<std::string>().build();
    // Register A using the constructor taking a std::string
    container.bind<A, std::string>().build();

    A a = container.resolve<A>();

    return 0;
}
```
We start this example by creating an instance of the container by calling its default constructor. Then we tell the container we would like to create `std::string` instances by calling its default constructor (this is noted by only providing the type `std::string` to the `bind` call. This means that when cdif needs to create a `std::string` it will simply call the default constructor. This registration is needed later when creating an instance of type `A` because we are going to tell cdif to create instance of `A` using the constructor that takes one constructor parameter of type `std::string`. The next line tells cdif to create instance of `A` using the constructor that takes a single parameter of type `std::string`.

The next to last line of `main` uses cdif to create an instance of type `A`. It does so using the previous two registrations. It knows it needs to create instances of `A` using the constructor that takes a `std::string` as a type parameters, and it know that to create a `std::string` it just needs to call the default constructor. That's just what it does when you make the call to `cdif::Container::resolve`!

You may have noticed that the registrations both end with a call to `build()`, this call is needed to finalize the registrations. As you will see in other sections of this wiki, there are several ways to customize registrations before they are finalized by the call to `build()`. If you forget to call `build()` cdif will ignore that registration entirely, so it is very important that you do so.