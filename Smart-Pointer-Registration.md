In the section on interface registration, I talked about how to register smart pointers to interface types. That was cool and all, but maybe you want to register smart pointers to concrete types with all the same overloads. You can do exactly that, using the same `RegisterShared` and `RegisterUnique` methods by omitting the `TService` parameter.

# Simple Registrations

The simplest is to just let cdif figure out how to create the object and it's dependencies. Returning to the `Square` example from the interface registration section, the code looks like this:

```cpp
// type declarations here

int main() {
    auto container = cdif::Container();

    container.Register<double>([] (const cdif::Container &) { return 44; });
    container.RegisterShared<Square, double>();
    container.RegisterUnique<Square, double>();

    std::shared_ptr<Square> sharedSquare = container.Resolve<std::shared_ptr<Square>>();
    std::unique_ptr<Square> uniqueSquare = container.Resolve<std::unique_ptr<Square>>();

    return 0;
}
```

The above will use the return value (44) from the `double` registration as the single constructor parameter when creating the smart pointers to `Square`. The registrations of `Square` will use `std::make_shared` and `std::make_unique` to create a `std::shared_ptr<Square>` and `std::unique_ptr<Square>` respectively.

# Defining Custom Dependency Resolvers

This is exactly the same as before, simply omit the `TService` type argument and you can specify any amount of custom resolvers to tell cdif how to build the arguments to your class.

```cpp
int main() {
    auto container = cdif::Container();

    container.RegisterShared<Square, double>([] (const cdif::Container &) { return 3; });
    container.RegisterUnique<Square, double>([] (const cdif::Container &) { return 4; });

    std::shared_ptr<Square> sharedSquare = container.Resolve<std::shared_ptr<Square>>();
    std::unique_ptr<Square> uniqueSquare = container.Resolve<std::unique_ptr<Square>>();

    return 0;
}
```

# Defining Custom Type Resolver

If you need to specify how to create the smart pointer to your type, including the dependencies, you can also specify this using the overloads just like before:

```cpp
int main() {
    auto container = cdif::Container();

    container.RegisterShared<Square>([] (const cdif::Container &) { return std::make_shared<Square>(3); });
    container.RegisterUnique<Square>([] (const cdif::Container &) { return std::make_unique<Square>(4); });

    std::shared_ptr<Square> sharedSquare = container.Resolve<std::shared_ptr<Square>>();
    std::unique_ptr<Square> uniqueSquare = container.Resolve<std::unique_ptr<Square>>();

    return 0;
}
```