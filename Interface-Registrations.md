Concrete classes can be registered to interfaces they implement in two different ways (or both if you need it). You can register a class to a `std::shared_ptr<Interface>` using the `RegisterShared` method, or register it to a `std::unique_ptr<Interface>` using the `RegisterUnique` method. Both methods expose the same signatures through which you can tell cdif how to construct your object. It is important to note that these two methods will return a *new* instance of your object for each request (call to `cdif::Container.Resolve` or a resolution of an object which depends on your interface).

# Simple Registrations

The simplest case is to call `RegisterShared` or `RegisterUnique` using only template parameters. The template parameters describe the interface being registered (`TService`), the concrete class that implements the interface (`TImpl`), and the argument types to the constructor you want cdif to use when constructing the class (`TDeps`). The signature of these methods is as shown below:

```cpp
template <typename TService, typename TImpl, typename ... TDeps>
void RegisterShared(const std::string & name = "");

template <typename TService, typename TImpl, typename ... TDeps>
void RegisterUnique(const std::string & name = "");
```

These would be used in the following way:

```cpp
#include <memory>

#include <cdif/cdif.h>

class Shape {
    public:
        virtual int GetArea() = 0;
};

class Square : public Shape {
    private:
        double m_sideLength;
    public:
        Square(double sideLength) : m_sideLength(sideLength) {};

        int GetArea() {
            return m_sideLength * m_sideLength;
        }
};

int main() {
    auto container = cdif::Container();

    container.RegisterType<double>([] () { return 5; });

    container.RegisterShared<Shape, Square, double>();
    container.RegisterUnique<Shape, Square, double>();

    std::shared_ptr<Shape> sharedShape = container.Resolve<std::shared_ptr<Shape>>();
    std::unique_ptr<Shape> uniqueShape = container.Resolve<std::unique_ptr<Shape>>();
    return 0;
}
```

In the above example, `Square` is a concrete class that implements the `Shape` interface (abstract class). The constructor that we want to use to construct a `Square` takes a single `double` parameter. Therefore, when we registered `Square` as a `Shape` we specified the interface to bind the concrete class to, the concrete class, and the type parameter to the constructor. Note that we could have just as easily registered the default constructor using `container.RegisterShared<Shape, Square>()`, but what fun is a square with no side length?

In this example we also used the `context.RegisterType` function to register a lambda returning a `double`. See the section on registering concrete classes for more detail on this. For now, suffice it to say that the call to `RegisterType` in this instance will tell cdif how to create a `double` when it comes time to create an instance of the `Square` class. This brings up a good point: cdif has to know how to create a type of any object that is used as a constructor parameter when creating any other object. In this instance, we had to tell cdif how to create a double so that it could create the `Square` class as a smart pointer to `Shape`.

Note that in the example we called the `container.Resolve` function with type parameters that we never registered (namely `std::shared_ptr<Shape>` and `std::unique_ptr<Shape>`. That's because when we called `RegisterShared` and `RegisterUnique` each assumed the return type would be `std::shared_ptr<T>` and `std::unique_ptr<T>` respectively. These functions are really just wrapper functions which take some of the syntactic sugar out of registering smart pointers, but you'll still have to explicitly list the types when requesting one.

As a final note to this section, it is extremely important that you specify the exact types as the constructor accepts (or something implicitly convertible) for each of the arguments passed as `TDeps`. These are the types that cdif is going to ask itself for when resolving your registered types.

# Specifying Custom Dependency Resolvers

In the last section, cdif made assumptions about how you wanted the dependencies of your `Square` to be resolved. Namely, it called `container.Resolve<T>()` for each `T` you specified in the `TDeps` parameter pack. This may not always be what you want, or even what you expect. For this reason, there is an overload to each of the `RegisterShared` and `RegisterUnique` functions which allows you to specify function for resolving each of the parameters:

```cpp
template <typename TService, typename TImpl, typename ... TDeps>
void RegisterShared(const std::function<TDeps (const cdif::Container &)> & ... depResolvers, const std::string & name = "");

template <typename TService, typename TImpl, typename ... TDeps>
void RegisterUnique(const std::function<TDeps (const cdif::Container &)> & ... depResolvers, const std::string & name = "");
```

The only difference with these signatures is that you have to specify a dependency resolver function for each dependency of your `TImpl`. So we could have rewritten the example from the last section like so:

```cpp
// class definitions here

int main() {
    auto container = cdif::Container();

    container.RegisterShared<Shape, Square, double>([] (const cdif::Container &) { return 5; });
    container.RegisterUnique<Shape, Square, double>([] (const cdif::Container &) { return 8; });

    auto sharedShape = container.Resolve<std::shared_ptr<Shape>>();
    auto uniqueShape = container.Resolve<std::unique_ptr<Shape>>();

    return 0;
}
```

In this example there is no need to register the function for returning a `double` because we have explicitly told cdif how to create an instance of `double` when creating each of the smart pointers. Note that the functions passed into the registration methods can differ, and will not have any affect on any other registered type, they are only used when constructing the specified registered types.

All of the dependency resolution functions specified in the parameter list accept a single argument (`const cdif::Container &`). This will always be a reference to the same container from which `Resolve` was called at the top level. This allows you to use the container's resolution functionality to aid in resolving your objects.

# Specify Custom Interface Resolvers

In the above two examples, cdif makes an assumption about how to make an instance of your concrete class and cast it to a smart pointer to the interface. Namely, cdif will use `std::make_shared` and `std::make_unique` to make smart pointers to your concrete type and then use `static_cast` to cast to the appropriate smart pointer to your interface. If you need to change the way cdif casts your smart pointer, see the section on advanced registrations. If you need to change the way cdif constructs your smart pointer, there are overloads to the `RegisterShared` and `RegisterUnique` methods that allow this:

```cpp
template <typename TService, typename TImpl>
void RegisterShared(const std::function<std::shared_ptr<TImpl> (const cdif::Container &)> & resolver, const std::string name = "");

template <typename TService, typename TImpl>
void RegisterUnique(const std::function<std::unique_ptr<TImpl> (const cdif::Container &)> & resolver, const std::string name = "");
```

Both of these accept a function which returns a smart pointer to your concrete class and accept a `const cdif::Container &` as a single parameter. These functions allow you to fully specify how your object will be created when it is requested. An example is shown below:

```cpp
// class definitions here

int main() {
    auto container = cdif::Container();

    container.RegisterType<double>([] (const cdif::Container &) { return 33; });

    container.RegisterShared<Shape, Square>([] (const cdiff::Container &) { return std::make_shared<Square>(ctx.Resolve<double>()); });
    container.RegisterUnique<Shape, Square>([] (const cdiff::Container &) { return std::make_unique<Square>(ctx.Resolve<double>()); });

    auto sharedShape = container.Resolve<std::shared_ptr<Shape>>();
    auto uniqueShape = container.Resolve<std::unique_ptr<Shape>>();

    return 0;
}
```

Admittedly this example is the exact same behavior as the first example, but it shows that you can explicitly define how to create your object.