Sometimes you need to register a type that doesn't implement any interfaces, either because the class is written by someone else or just don't need an interface. In either case, you have a class that depends on the concrete class, and you'd like to be able to resolve it using cdif. You're in luck! There are several methods for registering concrete classes to be resolved later.

# Simple Type Registrations

If you have a class you need to register and it either has no constructor parameters, or you can easily register all the constructor's parameters with cdif, it's extremely easy to register it with cdif. You can use the `RegisterType` method and specify the type parameters for the constructor with no additional arguments, it looks like this:

```cpp
template <typename TService, typename ... TDeps>
void RegisterType(const std::string & name = "");
```

`TService` is the type you'd like to register, and `TDeps` spell out each of the types of parameters to the constructor you'd like cdif to call when constructing `TService`. Using the `Square` and `Shape` example from the Interfaces section, the code would like this:

```cpp
// type declarations here

int main() {
    auto container = cdif::Container();

    container.Register<double>([] (const cdif::Container &) { return 22; });
    container.RegisterType<Square, double>();

    auto square = container.Resolve<Square>();

    return 0;
}
```

In this example, cdif will call the `Square` constructor which accepts a single argument of type `double`. It will get the parameter to pass by calling `container.Resolve<double>()` which is why we first registered a function which returns a `double` (more about this in the next section). If you wanted to call the default constructor for your type, you can omit the second type parameter to `RegisterType` all-together: `container.Register<Square>()`.

# Custom Dependency Resolution Functions

Just like the interface registration methods expose a method for telling cdif how to create your object's dependencies, `RegisterType` exposes a similar method shown below. By default, all dependencies are created by calling `container.Resolve<TDep>()`.

```cpp
template <typename TService, typename ... TDeps>
void RegisterType(const std::function<TDeps (const cdif::Container &)> & ... dependencyResolvers, const std::string & name = "");
```

This simplifies the last example by removing one of the registrations:

```cpp
// type definitions here

int main() {
    auto container = cdif::Container();

    container.Register<Square, double>([] (const cdif::Container &) { return 33; });

    auto square = container.Resolve<Square>();

    return 0;
}
```

Now, any time a call is made to `container.Resolve<Square>()`, cdif will return an instance by calling `Square(33)`. As was exposed in the first example, you can also register types using the `Register` method directly, see the page about advanced registrations for more information on this.