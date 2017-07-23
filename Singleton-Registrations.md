All other registrations result in resolving a new object every time one is requested. This works most of the time, but occasionally you'll have an object that needs to be shared throughout the whole system (hopefully this wasn't you're design problem, but I'm not hating either way :). cdif offers a `RegisterInstance` function to allow you to register an object which will return a `std::shared_ptr` to the same object instance every time one is requested. The signatures look like below:

```cpp
template<typename TService>
void RegisterInstance(const std::shared_ptr<TService> & instance, const std::string & name);

template <typename TService, typename ... TArgs>
void RegisterInstance(TArgs ... args, const std::string & name = "");
```

The first signature accepts a `shared_ptr` to the actual instance you would like returned, and the latter will create the `shared_ptr` using `std::make_shared` providing the arguments from `TArgs`. In either case, the object provided will not be destroyed until the container is destroyed. If using the second signature, you will have to provide all the arguments required by the constructor of `TService`. Below is an example using the `Square` class from the section on interface registration:

```cpp
int main() {
    auto container = cdif::Container();

    container.RegisterInstance<Square, double>(5);

    auto square1 = container.Resolve<std::shared_ptr<Square>>();
    auto square2 = container.Resolve<std::shared_ptr<Square>>();

    assert(square1.get() == square2.get());
    return 0;
}
```